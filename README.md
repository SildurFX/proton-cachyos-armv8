# proton-cachyos-armv8

[Proton-CachyOS](https://github.com/CachyOS/proton-cachyos)'s arm64 build, twice: for arm64 CPUs **without
LSE atomics** (ARMv8.0: Cortex-A53/A57/A72/A73, e.g. Snapdragon 662 / SM6115), and for ARMv8.1 and later, so
that every other arm64 CPU gets the same patches.

CachyOS builds its arm64 Proton with `-march=armv8.2-a -mtune=cortex-x3`, so on ARMv8.0 CPUs its Wine, DXVK and
FEX components fault on the first atomic instruction, or run only through slow kernel emulation. These builds
are CachyOS's own arm64 build (its `release.yml`: `configure.sh --target-arch=arm64 --without-nvidia-libs`,
`make redist`) with the arm64 targets at `-march=armv8-a` or `-march=armv8.1-a` (C) and
`-Ctarget-cpu=generic`, `+v8.1a` for ARMv8.1 (Rust), and FEX tuned for a generic CPU with the CRC32 it
needs, plus the patches below. Everything else is CachyOS's: DXVK-Sarek
(`PROTON_DXVK_SAREK=1`), umu and umu-protonfixes, so it also runs games without the Steam client
(`UMU_ID`), as umu-run does.

## Patches

`patches/<folder>/*.patch` go into that folder of CachyOS's checkout (a submodule) as commits, in name
order, before the build; `patches/proton/` goes into the checkout itself. One that no longer applies stops
the build.
Each is committed with its own date as the commit date, so a patched component's commit depends only on
CachyOS's pin and its folder here, and is the same in every build: FEX keys its disk cache on it
(`FEX/0010`), DXVK its shader caches on its version (`git describe`). Until revision 8 each build made new
commits, so from revision 5 (`dxvk/0001`) DXVK discarded its shader caches after every update.

- `extras/dxvk-sarek/0001`: DXVK-Sarek's DXGI makes swap chains for vkd3d-proton. Sarek's DXGI took only
  devices offering Wine's `IWineDXGISwapChainFactory`, which vkd3d-proton dropped in 2.8 for DXVK 2.x's
  `IDXGIVkSwapChainFactory`, so with Sarek on (the Adreno 610/613, whose missing multiViewport rules out
  upstream DXVK) every D3D12 game failed creating its swap chain with `DXGI_ERROR_UNSUPPORTED`. D3D10/11
  swap chains take the same path as before.
- `extras/dxvk-sarek/0002`: typeless RGBA8 and RGB10A2 textures get only their UNORM (and sRGB) view formats,
  so Turnip keeps them UBWC-compressed on the Adreno 6xx, whose UBWC cannot be read through UINT, SINT or
  SNORM views (Hollow Knight on the A610: 51.3 -> 47.4 ms GPU per frame). A view outside that list before
  the texture's first use rebuilds it with the whole family; a later one logs a warning, and
  `DXVK_CONFIG="d3d11.narrowTypelessFormats = False"` turns it off for a game.
- `dxvk/0001`: the same narrowing in upstream DXVK (3.1.1), on by default on the Adreno 6xx only
  (`d3d11.narrowTypelessFormats = Auto`; `True`/`False` per game). The A650 (SM8250) runs upstream DXVK and
  drops UBWC for DXVK's whole RGBA8 family as the A610 does; Turnip keeps it on the A740 and later. A view
  in another format of the family, before or after the texture's first use, moves it to storage that takes
  the whole family, contents included (DXVK's `ensureImageCompatibility`), so no view reads wrong. Sarek's
  `0001` is not needed here: upstream DXVK makes swap chains for vkd3d-proton already.
- `dxvk/0002`, `dxvk/0003`: DXVK reads its shader cache's lookup table and each shader's metadata through a
  4 KiB buffer instead of a seek and a read per field: Ori and the Will of the Wisps made nearly two million
  reads on its graphics thread at a warm start, which went from 56.2 to 46.4 s (Armada). `0003` checks each
  record against the file's size when the table is read and, when a cached shader fails to load, keeps the
  table other threads may still be using and ignores it while writing a new cache, where DXVK cleared it;
  `0002`'s stricter reader brings those cases out, and Armada carries the two together. From Armada
  (`.../dxvk/0001`, `0002`).
- `FEX/0001`: FEX's disk cache copies only the guest code it decoded when it stores a block. It copied the
  block's whole span, which with Multiblock can take in pages the decoder never read, unmapped or no-access
  ones included; the copy faulted with FEX's code invalidation lock held, and the game crashed or hung (FEX
  issue #6141, item 2: Overwatch; West of Loathing under Valve's FEX tool; Diablo II: Resurrected's black
  screen in Armada). This Proton runs FEX with both on (`FEX_DISKCACHE=1`, `FEX_Config.json`'s Multiblock).
  Bytes outside the decoded ranges are never compared, so blocks cached before stay valid. From Armada
  (`packages/armada-proton/patches/FEX/0002`); DroidDeck's `tools/fex/patches/0039` is the same change. Not
  in FEX main as of 2026-12-16 (9e48af43).
- `FEX/0002`: ARM64EC code called from x64 code whose RSP was 8 bytes off 16-byte alignment reads its stack
  arguments from the right slot. FEX left x4, where entry thunks read them from, on the return address, so
  every stack argument was one slot early. Protected games' direct system calls are made that way (FEX issue
  #6015): Immortals Fenyx Rising froze at its calibration screen (Armada), STAR WARS Squadrons ran into its
  own unpatched code (DroidDeck). From Armada (`.../FEX/0003`); DroidDeck's `0049` is the same fix. Not in
  FEX main as of 2026-12-16.
- `FEX/0003`: FEX's 9e159d335, as is (the FEX-2612.1 backport of 0188aff2b, PR #6229): the processor count
  FEX gives Wine (`SYSTEM_CPU_INFORMATION.MaximumProcessors`, which `GetSystemInfo` returns) is CPUID leaf
  1's count, without the one FEX-2611 added, so it matches `SystemBasicInformation` and the affinity mask:
  Dyson Sphere Program overflowed its stack (FEX issue #6228), Divinity: Original Sin Enhanced Edition
  crashed at start (Armada). It replaces Armada's patch (`.../FEX/0005`), which kept Wine's own count instead;
  FEX's CPUID count is the number of processor keys wineboot wrote, so the two differ only if the topology
  changed after that (`WINE_CPU_TOPOLOGY`, which RetroForge does not set). Once CachyOS's FEX has it this
  stops applying: drop it.
- `FEX/0004`: FEX's 74270a77e (FEX issue #6216), as is: in a 32-bit game, a thread suspended inside one of
  FEX's memory notifications no longer keeps FEX's thread creation mutex and hangs the process (a 32-bit
  Unity game playing video froze in 5 of 12 runs). In FEX main, not in FEX-2612.1. Armada found that it alone
  can hang the process's exit (6 of 6 in its test): the exiting thread holds that mutex while it suspends
  the others, and one waiting for the mutex in a notification takes the suspend only once it has it.
  `0013`-`0015` fix that.
- `FEX/0005`: when FEX is refused an instruction fetch, it asks Windows about the exact byte before raising
  the fault, and if the memory is executable tracks it and runs the code: not every mapping or protection
  change reaches FEX's notifications, so its executable ranges could miss code. Diablo II: Resurrected hung
  at launch, Call of Duty: Black Ops III failed to start (with `wine/0005`, `0006`) (Armada). An instruction
  that runs onto an inaccessible page now faults at the first byte it cannot read, even when the zero read
  in its place makes it invalid: that is DroidDeck's `tools/fex/patches/0050` (Helldivers 2, whose
  protection unlocks the page a fault names, stayed on its loading screen), which does not apply on top of
  this one and is not carried. From Armada (`.../FEX/0001`), which replaces DroidDeck-Proton's FEX `0003` and
  `0006`. Neither this nor `0006`-`0017` is in FEX main as of 2026-12-16.
- `FEX/0006`: DIV and IDIV by zero raise the divide error, as on x86; arm64's divide returns 0. Enigma
  Protector divides by zero on purpose and quits when no exception follows: Breath of Fire IV closed right
  after Game Start (Armada). `FEX_RAISEDIVIDEERRORS=0` turns it off. From Armada (`.../FEX/0004`), after the
  reference patch in FEX issue #6097.
- `FEX/0007`-`0011`: Java games. HotSpot rewrites compiled code while other threads may run it. A jump to
  itself, HotSpot's guard while it patches, leaves the block, so the spinning thread sees the rewrite
  (`0007`: Slay the Spire hung on Steam's launch screen). Code pages are write-protected before they are
  decoded (`0008`) and before a cached block's code is hashed (`0009`), so a write racing the decode
  invalidates the block instead of leaving one built from half-patched bytes in use (Slay the Spire crashed
  in compiled code), and an exit is not linked to a block invalidated in between (`0011`). Armada: Slay the
  Spire reached its menu in 10 of 10 launches, against 5 of 8. `0010` keys FEX's disk cache on FEX's
  commit: the cache replays blocks without compiling them again, so code cached by a FEX without these
  fixes (or `0006`'s check) would keep their bugs. FEX prunes a game's cache of other commits when the
  game starts; with build.sh's commit dates (above) that happens when CachyOS's FEX or `patches/FEX/`
  change, not at every release, and the ARMv8.0 and ARMv8.1 builds share the cache. build.sh stops if
  Proton's Makefile no longer passes FEX that commit. From Armada (`.../FEX/0006`-`0010`).
- `FEX/0012`-`0015`: `0012` adds a notification for writes a process makes to its own memory, which
  `wine/0015` calls: before the write it drops the code translated from the target pages and makes them
  writable (Gunfire Reborn). In 32-bit processes `0013` locks the JIT context around that notification's
  mutexes, as `0004` does for the others; `0014` leaves the context locked for notifications run during
  block compilation; `0015` lets a notification waiting for the thread creation mutex take a due suspend,
  so the exiting thread holding it no longer waits for that thread forever (Armada: 6 of 6 processes hung at
  exit with `0004` alone, none of 60 with these). From Armada (`.../FEX/0011`, `0013`-`0015`).
- `FEX/0016`: a read of zero bytes no longer invalidates code; with a null buffer FEX took it for a flush of
  the whole process. Dungeons & Dragons Online makes thousands while loading its world: 10-20 s to enter
  it, 3-5 s with the patch (Armada, after K11MCH1's diagnosis). From Armada (`.../FEX/0023`).
- `FEX/0017`: a retired code buffer's block-link pages are freed again; FEX-2511's allocator change leaked
  them at every code buffer replacement, and the DDO updater grew to about 9 GB of RAM and swap instead of
  1.7 GB (Armada). From Armada (`.../FEX/0024`).
- `FEX/0018`: in a 64-bit (ARM64EC) process, the exiting thread suspends the others with FEX's thread
  creation mutex released. It held the mutex while suspending them, and Wine's `NtSuspendThread` waits for
  the thread to stop; a thread in a memory notification stops only once the notification returns, and one
  waiting there for the mutex never did, so both waited for ever. The Paradox Launcher's installer
  (`msiexec`, Cities: Skylines' first launch) hung at its exit in 2 of 2 runs, and with this patch finished
  in 1 of 1 (Pocket Max, 2026-12-19). The same deadlock as `0004` in 32-bit processes, which `0015` fixes
  inside the notification; here the exit path takes the list of threads under the mutex and suspends them
  after releasing it, and passes again until none is left. Ours; not in FEX main as of 2026-12-19.
- `FEX/0019`: in a 32-bit process, a fault in the first page of a thread's stack reservation (never committed:
  the guest's stack is exhausted) ends the process with `STATUS_STACK_OVERFLOW`, as Windows does when it
  cannot deliver an exception. FEX raised it to the guest, which pushed it on the same stack, faulted again,
  and recursed until the host stack overflowed too; Wine then ends only the thread, and FEX's `FEX:DiskCache`
  thread kept the process alive with nothing left to run. Stealth Inc 2's launcher (`settings.exe`,
  wxPython 2.9) overflows its stack that way at its exit (its handler continues the non-continuable
  `STATUS_SXS_EARLY_DEACTIVATION` that wxPython's activation context, left active, causes; Windows raises it
  too), and its launch never ended. With the patch the process ends at once (Pocket Max, 2026-12-19). Ours;
  not in FEX main as of 2026-12-19.
- `proton/0001`: Proton's `FEX_Config.json` turns on FEX's `StrictInProcessSplitLocks`. arm64 has no atomic
  that crosses a 16-byte boundary, so an x86 one that does is emulated as two halves, which tear when threads
  race on it; with this on, the kernel's unaligned-atomic emulation does only those under one lock. Mafia:
  Definitive Edition froze at start when a critical section's counter tore (Armada). A game's own FEX config
  can still turn it off. From Armada (`.../proton/0009`, commit 41a7dbda). It needs the kernel side:
  RetroForge's kernel patch 0020 with Armada's fixes to its strict mode (a mutex instead of a semaphore, page
  faults resolved outside the lock, the first half undone when the second cannot be stored), made separately
  in os-build. Without them strict mode serialises on a semaphore and is slow (Armada: four threads making
  80,000 split increments, 489-490 ms on the semaphore, 57-59 ms with the fixes).
- `vkd3d-proton/0001`: vkd3d-proton copies 192-byte descriptors, and stays on descriptor sets when a driver
  reports a descriptor size it has no copy routine for. RetroForge's Turnip gives the Adreno 650 8-bit storage
  (DXVK 3 needs it), which takes three descriptors per storage buffer there: 192 bytes. vkd3d-proton's copy
  routines stopped at 128, so its descriptor heaps got no CPU mapping and the first null descriptor was
  written through a NULL pointer: Megabonk with `-force-d3d12` on the RP5 crashed at every start, right after
  creating its device. With the patch it keeps descriptor buffers and draws its first screen. Not in
  vkd3d-proton master as of 2026-12-04; Valve's Proton (ARM64) ships its own vkd3d-proton and still crashes.
- `vkd3d-proton/0002`: Unreal Engine 5's Nanite culling shader (`NodeAndClusterCull`) gets the fair
  scheduling hint, on top of the game's own profile. Its persistent workgroups wait on work other workgroups
  queue, and Turnip gives them forward progress only with the hint: the Adreno 830 hung at the first Nanite
  scene of Jusant and RoboCop: Rogue City (Armada). From Armada (`.../vkd3d-proton/0002`).
- `vkd3d-proton/0003`: on Turnip, device creation and `D3D12_FEATURE_FEATURE_LEVELS` accept feature levels up
  to 12_2, while every cap is still reported as the device has it, so a game that checks a level at start
  and caps before use takes its fallbacks. A few missing caps held the level down (sparse 2D images on the
  Adreno 740 and older: 11_1; ROVs on the 830: 12_0; mesh shaders and ray tracing: 12_2): Hades II found no
  D3D12 adapter, Final Fantasy VII Rebirth stopped at its 12_2 check (Armada). `VKD3D_FEATURE_LEVEL` still
  sets a level with its caps; `PROTON_AUTO_FEATURE_LEVEL=0` turns this off. From Armada
  (`.../vkd3d-proton/0001`).
- `vkd3d-proton/0004`, `0005`: reserved (tiled) resources on a device without sparse residency, which is Turnip
  on the Adreno 6xx: the kernel driver needs the SMMU's PRR for unbound pages, and on the SM8250 the hypervisor
  resets the SoC when that register is even read (Pocket Max, 2026-12-19). `CreateReservedResource` failed, and
  Assassin's Creed Mirage, which needs feature level 12_0 (forced per game, which also reports tiled resources
  tier 2), named the buffer it never got and crashed. `0004` backs reserved textures with whole memory, as
  vkd3d-proton already does for formats without sparse support (Mirage's come to about 160 MB). `0005` keeps
  reserved buffers sparse: created with sparse binding only, bound entirely to 1 MiB of scratch memory, and
  unmapped tiles bound back to it, so only mapped tiles take memory (Mirage reserves 2.7 GB of buffers; whole,
  they ran the 7.5 GB device out of memory). Reads from unmapped tiles return what was last written to the
  scratch, as tier 1 allows. Mirage then reached its menus at the lowest settings; at its high defaults it
  still ran out of memory. Ours.
- `wine/0001`: Wine's mount manager takes `PropertiesChanged` only from UDisks2's objects. Its match named
  no sender, so every property change on the system bus (systemd, NetworkManager, UPower, ...) made it call
  udisks2's `GetManagedObjects` again. Megabonk under Valve's Proton (same match) on the KONKR Pocket FIT
  Elite: 334 calls a minute, udisksd at 5.2% of a core; 59 a minute (1.0%) once RetroForge's powerd
  stopped polling systemd every 3 s, the rest from NetworkManager scans and fan telemetry. With the patch
  only udisks2's own changes reach it. Not in WineHQ master or Valve's Wine as of 2026-11-27.
- `wine/0002`: `GetNativeSystemInfo` in an x86-64 process on arm64 reports an AMD64 machine, as Windows does
  (WineHQ c5a96a0b, MR !10210, by Brendan Shanks, as is; in wine-11.4, not in CachyOS's or Valve's Wine 11).
  EA's Steam launcher then injects its overlay through kernel32's native `LoadLibraryW`, which `0013`
  redirects: the two go together.
- `wine/0003`: the x86-64 half of ARM64EC exception dispatch hands `Wow64PrepareForException` the exception
  record at the offset it now has; `KiUserExceptionDispatcher`'s context grew from 0x4d0 to 0x670 bytes
  (a721639db8) and the hook got a pointer into the context. Diablo II: Resurrected's loader stopped at a
  breakpoint (Armada, with `FEX/0005`). WineHQ master grew the context too (fc0d79cf5b) but still passes
  the old offset; no merge request yet. From Armada (`.../wine/0002`).
- `wine/0004`: ARM64EC's `NtGetContextThread` fails a NULL context with `STATUS_ACCESS_VIOLATION`, as Windows
  does, instead of faulting in ntdll: Crash Bandicoot N. Sane Trilogy calls `GetThreadContext` that way
  seven seconds after its title screen and died. By 66sam (DroidDeck-Proton PR 24), via Armada
  (`.../wine/0003`).
- `wine/0005`, `wine/0006`: a hybrid DLL mapped again as an image gets the ARM64EC dispatch pointers of the
  loaded copy at that address, read past guard pages (`0006`). Call of Duty: Black Ops III's Arxan maps
  gdi32.dll a second time and calls through the copy, whose pointers were 0: it jumped to address 0 about
  20 s after start (Armada, with `FEX/0005`). `0005` by McDonaldsVibecoder (DroidDeck-Proton PR 34), `0006`
  Armada's; via Armada (`.../wine/0004`, `0005`).
- `wine/0007`: dinput's `GetDeviceState` gets a hybrid patchable thunk on ARM64EC, so an x86-64 hook written
  over it does not overwrite ARM64EC code: RE Engine games with REFramework (Monster Hunter Rise, Resident
  Evil 2) crashed. From Valve's Proton issue 10167, via Armada (`.../wine/0006`).
- `wine/0008`: Valve's msi hack that reports Windows Server 2003 to some games' Visual C++ redist installers,
  so they install Microsoft's UCRT, is kept to 32-bit packages on arm64. The x64 redist put its x64
  ucrtbase.dll into system32 over the ARM64X one Wine's arm64 programs load, and Halo: The Master Chief
  Collection and Age of Empires: Definitive Edition exited at launch after their first-run install; x64 games
  use Wine's UCRT instead. From Armada (`.../wine/0010`).
- `wine/0009`-`0011`: Ubisoft Connect's overlay in Immortals Fenyx Rising. `0010` gives winevulkan's loader
  functions hybrid patchable thunks: the overlay wrote an x86-64 jump over the ARM64EC
  `vkEnumeratePhysicalDevices` and the game stopped on an illegal instruction. `0011` starts an ARM64EC
  thread 0x30 below its stack base, as x86-64 starts 0x28 below: the overlay's loader, run on the game's
  redirected first thread, stores into its caller's home space above it. `0009` reverts Valve's HACK that
  allocates 64-bit thread stacks higher (afecae015, marked to be reconsidered; the game it was for,
  CodeWeavers bug 21305, is not known): it maps memory above the stack, so that store went unnoticed, and
  Armada tested `0010` and `0011` without it. From Armada (`.../wine/0020`-`0022`).
- `wine/0012`: ARM64EC's call checker follows x86-64 jumps (`jmp rel8`, `rel32`, `*disp32(%rip)`) to EC
  code, so a function an ARM64EC Detours hooked over its fast-forward sequence is not run through the
  emulator twice (about 420 instead of 30 ns a call). Cyberpunk 2077 with Vela's OptiScaler, which hooks
  winevulkan that way once `0010` makes it patchable, faulted in `vkGetPhysicalDeviceQueueFamilyProperties`.
  Needs `0010`. From Armada (`.../wine/0024`).
- `wine/0013`: in an x86-64 process, each named native export of a hybrid module jumps to the EC export of
  the same name, since native code never runs there: EA's Steam launcher started Star Wars Jedi: Fallen
  Order's overlay thread at kernel32's native `LoadLibraryW`, read from the DLL file, once `0002` reports an
  AMD64 machine, and the game crashed. About 4 MB of patched pages per x64 process;
  `PROTON_NO_EXPORT_REDIRECT=1` turns it off. From Armada (`.../wine/0025`).
- `wine/0014`: a `syscall` instruction in x86-64 code no longer overwrites the two slots above rsp, and
  returns with rcx and r11 as the instruction leaves them: Denuvo in Beyond Good & Evil 20th Anniversary
  Edition makes inline system calls and jumped to 0 about 10 s after start. From Armada (`.../wine/0026`).
- `wine/0015`: `NtWriteVirtualMemory` on the current process tells FEX before and after the write
  (`FEX/0012`), which makes the code pages it write-protected writable for it and drops their translations.
  Wine writes from the server with `process_vm_writev`, which failed on such pages, and Gunfire Reborn's
  protector, which hooks ntdll that way, closed the game at start. From Armada (`.../wine/0027`).
- `wine/0016`: the ARM64EC process breakpoint's handler steps over its `brk` through the context's Rip (0xf8
  in the AMD64-layout context ARM64EC handlers get) instead of 0x108, which there is in the FP save area.
  With a debug port set at start the breakpoint was raised again forever: Metal Gear Solid V: Ground Zeroes,
  which debugs a copy of itself, never left its splash screen. WineHQ 80e1217aa0, MR !11894, by Jacek Caban,
  as is (in wine-11.18, not in CachyOS's or Valve's Wine 11); it replaces DroidDeck-Proton's copy of the
  same fix (`patches/wine-hotfixes/pending/ntdll-arm64ec-process-breakpoint-rip.patch`, xXJSONDeruloXx).
- `wine/0017`: in x86 processes (x86-64 and 32-bit), wineserver writes what `process_vm_writev` refuses
  through the target thread's `/proc/<pid>/task/<tid>/mem`, and where that fails, again with the thread
  attached with ptrace: a kernel with `CONFIG_PROC_MEM_FORCE_PTRACE` (mainline's default, RetroForge's)
  lets `/proc` ignore page protection only for the thread's tracer. FEX keeps the pages it translated code
  from read-only, and Wine 11's wineserver writes another process's memory with `process_vm_writev`, which
  fails with `EFAULT` on such a page: Ubisoft Connect (Assassin's Creed Mirage) stopped with "Error at
  hooking API NtProtectVirtualMemory". With the same steps in a wineserver preload it got past the error
  to its sign-in page on RetroForge. `0015` covers a process writing to itself, before the write; this
  covers what reaches the server still protected, writes into other processes above all. kernelbase's
  `WriteProcessMemory` then sends the target's FEX a flush of the range (the cross-process work list), so
  code translated from the old bytes is dropped. Wine 10 wrote all of these through ptrace and
  `/proc/<pid>/mem`, stopping a thread for every write; this stops one only for a write the kernel
  refused, and in native arm64 processes nothing changes. As in Wine 10, a direct `NtWriteVirtualMemory`
  to a page that is read-only for Windows succeeds in those processes, where Windows returns
  `STATUS_PARTIAL_COPY` (`WriteProcessMemory` itself refuses such pages first). After DroidDeck PR 1163
  (maxjivi05), which does the `/proc/<pid>/mem` write from a preload in wineserver. Not in WineHQ master
  or Valve's Wine (`experimental_11.0`) as of 2026-12-17.
- `wine/0018`: the 32-bit code of a WoW64 thread has its own alert (what `RtlWaitOnAddress` sleeps on, so SRW
  locks and condition variables too). FEX waits for its own locks with the same call in the middle of 32-bit
  code, and used up a wake-up meant for that code, which then slept forever: Batman: Arkham Asylum froze with
  DXVK's worker thread asleep on a free lock (Pocket Max, 2026-12-29). In a test that keeps FEX translating,
  30 of 2,000 wake-ups were lost without it and none of 463,000 with it. Not in WineHQ as of 2026-12-29.

The patches from Armada (armada-os/armada main 5480ee9d, `packages/armada-proton/patches/`) and DroidDeck
(Droid-Deck/DroidDeck, DroidDeck-Proton) keep their authors and dates; Armada's files without an author
line are virtudude's, dated by the Armada commit that added them. Armada and DroidDeck both work with AI
coding agents (each has an `AGENTS.md`), so their own patches may be AI-assisted: they are carried here, not
sent upstream (FEX takes no AI-written code).

## Releases

CI (`.github/workflows/sync.yml`, daily) builds Proton-CachyOS's newest `cachyos-<version>-<date>-slr`
release on GitHub's arm64 runners and publishes it with `proton-<tag>-armv8.tar.zst` (ARMv8.0) and
`proton-<tag>-armv8.1.tar.zst` (ARMv8.1), each with its `.sha256` and `.sha512`, as `<tag>-armv8`, or
`<tag>-armv8-r<n>` from the recipe's revision 2 on (`revision`, `scripts/release-tag.sh`). Raising
`revision` after a change to `patches/` or `scripts/build.sh` releases the newest tag again; installers that
take the newest release by Proton version and then date pick it up.

A release is published only when both builds succeed and every native arm64 binary of the ARMv8.0 build
passes `scripts/scan-lse.py`: no LSE/RCpc instruction outside the compiler's runtime-checked outline-atomics
helpers. Exceptions go in `scan-allow.txt`. When CachyOS changes the Makefile lines the build edits,
`scripts/build.sh` stops and the workflow opens an issue, rather than building for the wrong CPUs.

## Install

```sh
mkdir -p ~/.steam/root/compatibilitytools.d
tar -C ~/.steam/root/compatibilitytools.d --zstd -xf proton-<tag>-armv8.1.tar.zst
```

Take `armv8.1` where `/proc/cpuinfo` lists `atomics`, else `armv8`. Restart Steam and pick
"Proton-CachyOS … (ARMv8.1)" (or "… (ARMv8.0)") per game or as the default.

## Build locally

`scripts/build.sh <tag> <workdir> [armv8|armv8.1]` (one target per workdir) on an arm64 Linux host with
docker (or `CONTAINER_ENGINE=podman`), git, make, curl, zstd, python3 and llvm-objdump.

Proton's speech synthesis (piper) needs onnxruntime 1.14.1, which piper-phonemize downloaded from
`microsoft/onnxruntime` on GitHub until that repository went away (2026-11). `build.sh` now takes the same
build from Microsoft's NuGet package (`Microsoft.ML.OnnxRuntime`, SHA-256 checked) and puts it where
piper-phonemize looks before downloading.

## Credits

Proton-CachyOS is © CachyOS and Valve, and Proton's component authors, under their own licenses. The ARMv8.0
approach and `scripts/scan-lse.py` come from
[sunshineinabox/proton-armv8](https://github.com/sunshineinabox/proton-armv8), after
[Azkali/proton-arm64-a57](https://github.com/Azkali/proton-arm64-a57). Built for
[RetroForge](https://github.com/retroforge-linux).
