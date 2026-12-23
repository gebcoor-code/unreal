ZX Spectrum emulator (https://gebcoor-code.github.io/unreal/) based on UnrealSpeccy 0.39.0


## Machines

| Model | Notes |
|---|---|
| Turbo 2+ (7.10) | 1024K, BIOS 1.07.13, CP/M, XT keyboard |
| Turbo 2+ xBIOS 1.36 | vTR-DOS, ROM disk |
| ATM Turbo 1 (4.50) | 512K, BIOS 1.04.1R |
| ZX Evo BaseConf | 4096K, Turbo 2+ compatible; EVO Reset Service, CMOS, SD card, NEMO IDE |
| SAM Coupé | 512K + 1 MB external, ROM 3.0, Z80B 6 MHz: modes 1–4 (up to 512×192, 16 of 128 colors), line interrupts, memory contention; SAA1099, SAMVox, printer port DAC; SAM mouse, SAMBUS clock; two WD1772 floppy drives (MGT, SAD, DSK, also gzip / ZIP packed; SAMDOS boots from disk, autorun); SAMDOS files in File Commander; SAM keyboard (keypad = F0–F9) |
| Sprinter Sp2000 | 4096K, BIOS 3.06 (Sprinter Team; setup, startup sound, ROM disk with RECOVERY): text 80×32, graphics 320×256×256 and 640×256×16, 3.5 / 21 MHz; accelerator (block fills and copies), raster effects; IDE (2 channels), FDD (PC floppies 720K: .img), CMOS; AT keyboard, MS serial mouse, Sega pads; AY, Covox and Covox Blaster (stereo, 16-bit); boots Estex DSS 1.71 from hdd/dss.zip (start menu: FM, Flex Navigator, command prompt); Spectrum mode (C:\ZX\SPECTRUM.EXE, TR-DOS 7.03, TRD and SCL) |
| ZX Evo TS-Conf | 4096K, TS-BIOS; ZX / 16c / 256c / text modes up to 360×288, tiles and sprites (TSU), DMA, VDAC; VDAC2 (FT812); 3.5 / 7 / 14 MHz; SPG; Wild Commander on SD card |
| ZX Spectrum Next | 2048K (1792K for programs), Z80N at 3.5 / 7 / 14 / 28 MHz: ULA (Timex, ULANext, ULA+), LoRes, Layer 2 (256×192, 320×256, 640×256), 128 sprites (collision, 100 a line), tilemap 40×32 / 80×32, 9-bit palettes, blending, copper (changes in middle of a line too), zxnDMA, line and CTC interrupts; AY, DACs; DivMMC (esxDOS) and SD card: NextZXOS and SymbOS boot from sd/next.zip; Multiface and DivMMC NMI buttons; NEX and DOT files also start on their own |
| Pentagon 128 / 512 / 1024 | TR-DOS 5.04TM, port #EFF7; RAM in Options / System or ram=; ZX ULAX (see below); DivMMC, Gotek (see below) |
| ZX Spectrum 48K | Sinclair 48K ROM with a Beta 128; no port #7FFD; ULA timings of 48K (224 T × 312 lines, PRESET.SPECTRUM_48 in unreal.ini; memory contention of #4000–#7FFF); tape autostart types LOAD ""; 128K snapshots start ZX Spectrum 128K; DivMMC, Gotek |
| ZX Spectrum 128K | Sinclair ROMs (128 / 48) with a Beta 128 (TR-DOS 5.04TM); ULA timings of 128K (228 T × 311 lines, PRESET.SPECTRUM_128 in unreal.ini; memory contention of 128K ULA; the +3 has PRESET.SPECTRUM_PLUS3); DivMMC, Gotek |
| ZX Spectrum +2 | grey +2: Sinclair +2 ROMs with a Beta 128, 128K ULA timings; DivMMC, Gotek |
| Scorpion ZS 256 | ROM 2.95; DivMMC, Gotek |
| Scorpion ZS 256 ProfROM | ProfROM 4.44su (LW / PL): Shadow Service Monitor; turbo (True clock); DivMMC, Gotek |
| Scorpion ZS 256 GMX | GMX board: 2048K, 640×200 with hardware scroll, turbo, 512K flash of LW/PLM (GMX Loader 2.00, Shadow Service Monitor 6.44), runs OSZ |
| Profi 1024 | BIOS 2.2, CP/M from a .PRO disk |
| KAY 1024 | |
| Spectrum +3 | +3DOS, µPD765; ZX ULAX; DivMMC |
| ZX Spectrum +2A | +3 ROM 4.1, memory and timings of +3 (no Gotek); ZX ULAX; DivMMC |
| Quorum 1024 | |
| TaSiS v5.40, iS-DOS Chic v5.01 | xBIOS 1.36XT, boot from an HDD image |
| NedoOS (BaseConf) | boot from an SD card image |
| OSZ (Scorpion GMX) | multitasking OS of izzx: SD card image (sd/osz.zip) + OS.TRD |
| Custom ROM | a whole ROM of your own, or a 128 / 48 / TR-DOS / Service set, on any of machines |

## Features

- Media: TRD (640K, and up to 1 MB: 128 cylinders, 256 TR-DOS tracks, as esxDOS takes them), SCL, FDI, UDI, TD0, ISD, PRO, DSK, IPF, Hobeta disks; raw PC floppies (IMG 720K / 360K, Sprinter); SAM Coupé MGT and SAD; TAP, TZX, CSW tapes; SNA, Z80 snapshots; SPG programs (TS-Conf); NEX and DOT programs (Spectrum Next); RZX input recordings; HDD images (ATM, NEMO, SMUC, Profi, DivIDE interfaces) and SD cards (Z-Controller, DivMMC); USB stick images (Gotek); DUX colorizations (ZX ULAX). Everything can also be loaded from a ZIP.
- Sound: AY/YM, TurboSound, SAA1099, General Sound, Soundrive / Covox, beeper, tape sound; ZXBUS sound cards ZX-MultiSound (OPL3) and ZXM-MoonSound (OPL4) through ymfm. MIDI out (Options / Sound): ShamaZX (#A0CF / #A1CF) and serial line of AY port A (31250 baud; bit time is taken from player), Auto takes both; built-in synth (GM families, drums, pitch bend, controllers; goes into volume, mute and visualizer) or first Web MIDI port of the computer; test chord, own volume. A sound indicator over screen: channel levels (AY, General Sound, Sprinter's Covox L / R, 16 MIDI channels), spectrum, oscilloscope, spectrogram, goniometer.
- Poke Finder (Tools): like ArtMoney. Search (exact or unknown value; = <> >= > <= <; Int 8 / 16 / 32; range; address multiple), Filter (exact value, Changed, Same, More, Less, More by, Less by) until few addresses are left, double-click to put an address into a table (name, address, type, value, poke value, Freeze), edit a value to write it, save the table as a .POK, load a .POK into the table (banks 8 and 0-7). File Commander, View: scr / zxs / gif / png open as pictures, ZX Scr shows any file as a Spectrum screen.
- Video Recorder (Tools): picture and sound of every emulated frame to a video file (MP4 H.264 + AAC, or Opus when browser has no AAC encoder; WebM VP9 / VP8 + Opus; browser encoders, WebCodecs) or to a ZIP of frames (PNG or BMP, sound as WAV). Area: whole picture, paper or a rectangle (drag over picture; its outline is moved and resized with mouse on screen, moving works while recording too); 1-6 pixels per ZX pixel; every frame or every 2nd-5th; number of frames set at start (0: until Stop); frames to ZIP: all frames or only differing ones (a frame equal to the one saved before gets no file); video and sound quality; sound on or off (off by default). Frames are taken as emulator makes them, so pause, max speed and a slow computer do not change length or sync.
- ZX3D: 3D accelerator board of Sergey Potapov (ep4spectrum, branch zx3d) on every machine but SAM Coupé and ZX Spectrum Next: Options / Video / 3D switches it on or off at once (no restart; board is reset when it comes on and with machine). Ports #6F (command, status) and #67 (data): rotation and perspective of vertices, lines, filled triangles, picture 256x128 read through port or copied to screen by its DMA (BLIT), triangles read from memory (LIST). Images (Options / Video / ZX3D): Core (IDENT version 2), Maze (WMEM, WALLS: textured walls and sprites, version 4), City (WMEM, CITY, HIDE: houses, streets, version 16; the two do not fit in one board). BEAM colors: board writes attributes of 8x1 strips between lines of screen from the interrupt (colors of city and triangles, dim and mixed colors of BEAM command); off: BEAM is ignored. Speed: Real (board is busy as long as it would be, 8 board cycles of 28 MHz to a Z80 cycle) or Ideal (never busy). On ATM and ZX Evo BaseConf port #6F is also a register of ATM IDE: it is the machine's in DOS-ports mode (CP/M, BIOS, TR-DOS) and the board's while a program runs, so ZX3D and HDD work together. ATM3D (3D: ATM3D, ATM Turbo and ZX Evo BaseConf only): the same board in ATM terms: ports #D3 (command, status) and #D7 (data), no conflict with IDE; Core, Maze and City all at once (IDENT version 31 = 22 + extensions: CAPS #1E, LIST2 #10 triangles with own colors, VIEW #11 picture up to 200 rows, BGMEM #12 / BGDRAW #13 background layer, CLIP #14 clipping of triangles at the camera and the edge of the screen, CAMERA #15, PLACEW #16, ZBUF #17 z-buffer, OBJLIST #18 list of objects with culling and sorting, OBJCFG #19 far limit, TEXMEM #1A / TEXDEF #1B / TEXSHADE #1F textures: entry with bit 6 of flags is 17 bytes, v29: MODMEM #20 / TBLSRC #21 / MAPCFG #22 / MAPDRAW #23 map on the board, FOG #24, SPRITE #25, ZN in CLIP, raster time by the dots, BLIT bit 0 of 6th byte: into the page that is not shown, v30: world of chunks WORLDCFG #2A / WORLDDRAW #2B, memory of models 1 MB and of textures 256 KB MODMEM24 #26 / TEXMEM24 #27 / TEXDEF24 #28, TEXRAMP #29, brightness of vertices (bit 5 of flags), OBJLIST24 #2C, BBLIST #2D, TRACE #2E, LOCATE #2F, v31: memory of textures 1 MB, 1024 textures, TEXDEF31 #30); CITY is command #1D and its memory #1C (WALLS is #0D, WMEM #0C); BLIT puts the picture in the middle of video mode on (640x200: dot 2x1, 320x200x16: dot 1:1), colors of dots as drawn (triangles: bits 7-5 of SHADE, city: its colors, otherwise white; BEAM only sets dim city). Demos for CP/M (atm3d.trd, separate archive, sources in atm3d/: CUBE, MAZE, CITY, 640 and 320; MAZE and CITY are tests of ZX3D by its author, changed for ATM3D). Options / Video / 3D has ? with help
- ZX ULAX: colorization board of its authors on Pentagon, ZX Spectrum 48K / 128K / +2 and Spectrum +2A / +3: a .dux (colors of one program) is applied to program in memory; a snapshot or RZX with its .dux (one ZIP, or snap= and dux= in a link) starts colored at once, a tape or disk with its .dux is switched on by hand once program has loaded. ULAX at top of screen while a dux is loaded: white on, gray off, a click / tap or Ctrl+Alt+U switches it; a long press on it (white or gray) is Apply .dux again. A snapshot saved with a dux is a ZIP with the .sna and its .dux, and with board's state (.ulx) when Options / Save .ulx is on; an RZX seek keeps colors of frame. Picture build: built as in emulator of ULAX authors, by beam: pixels that beam has passed go through colors as they are at that moment (cycle of each write to screen, OUT #FE, switch of screens), as eye sees them (Options / Video / Picture build: ULAX Beam, older Auto, Lines, Frame). Tools / DUX Builder records routines of running program that draw; moving objects are listed while recording (Show, Color; Auto colors what it can tell is one object, a shared blitter or a room is left to Pick / Paint), or an object is picked by a click on screen (live preview, saved as a .dux file); a loaded dux is shown in parts that can be switched off, held off to see what they color, edited, its colors changed at once and flashed where they work, linked to recorded routines; Paint colors single pixels (pixel, fill object, erase); ? in window is its help. DUX Builder (Tools): Auto, Pick, Paint, and Manual (graphics seen as a sheet of memory or a magnified piece of the picture, painted by hand).
- DivMMC and Gotek on Pentagon, ZX Spectrum 48K / 128K / +2 and Scorpion ZS 256 (also ProfROM) (Options / Disk); DivMMC also on +2A and +3:
    - DivMMC with a firmware of your choice (rom/divmmc.json: a list of {name, file, id, info}; a file of rom/ or its ZIP with the ROM; or an 8K file of your own, kept in the browser; or none) and a card of its own (MMC) next to Z-Controller's: two cards at once. esxDOS boots from card (sd/esxdos.zip: its SYS and BIN; mmc= in a link): dot commands, its TR-DOS (.vdisk), its NMI menu (Ctrl+F11). While it is on, #3Dxx is esxDOS's: a TR-DOS disk asks to switch it off;
    - Gotek with FlashFloppy 3.42 in drive A: or B: (gotek=b:stick.img): its USB stick is an image (FAT16 / FAT32), a Gotek with no display: slots are images of its root (no folders), sorted as 3.42 or 3.44m1 do it, IMAGE_A.CFG keeps the one chosen; Direct Access (cylinders 254–255, while an image is mounted) for drivers that read and write stick through drive; leaving it mounts slot selected; a bad image stops it until a button (◀ ● ▶);
    - DivMMC and Gotek also work on a Custom ROM whose machine is Pentagon. A link: fdd=fast|accurate sets floppy emulation (Accurate FDD emulation) for this visit only; without it the visitor's setting is used (REST API builder: "fdd mode")
    - The DivMMC and Gotek blocks (Options / Disk) change nothing until the button: "Apply and restart" (DivMMC: on / off, firmware) and "Apply" (Gotek: drive, FlashFloppy version). A machine chosen in Options / Model starts with both off. divmmc=name in a link: its firmware for this visit
    - SD card timing for both cards: Ideal, Realistic (random, sdseed= repeats it), Slow (the worst case of specification).
- Two debuggers: UnrealSpeccy debugger (ported without changing its logic, its modal loops run under Asyncify) and deBUGa, modelled on Xpeccy debugger; both know Z80N commands of Next. deBUGa also shows devices of every machine (memory and video ports, µPD765, sound cards, IDE, SD, DivMMC, Gotek, CMOS), steps General Sound Z80 (CPU: GS), and for ZX ULAX: PPU opcode of each instruction in listing, a ULAX tab (opcodes and pixels of Z80 addresses, palette, tables, dux text; editable), PPU step and a stop at a PPU opcode.
- File Commander: two panels over TR-DOS, CP/M, iS-DOS and FAT disks (FAT12 PC floppies too), HDD and SD images (MMC card and Gotek's USB stick too), a RAM disk and browser storage, with folders:
    - copy and move files and whole folders (onto TR-DOS / CP/M their files go into one place); free space is checked first, files that do not fit are named;
    - a ZIP is a folder: Enter opens it, its files are copied out (that unpacks it) and in, MkDir and Delete work in it, new archive replaces old file; Upload puts a ZIP in as it is;
    - Enter mounts images from any panel (a ZIP too): disks into A: / B: (or Mount and Run), hard disk and SD card images into HDD 0 / HDD 1 / SD card, with their .chs from the same folder, without a reset;
    - delete, view and edit files, exchange files with computer; New Disk: TR-DOS (640K or 1 MB), CP/M, iS-DOS, Profi CP/M, PC floppy, HDD (CP/M, iS-DOS, FAT as a VHD) and SD card images;
    - Zero Free Space makes a FAT image pack smaller (FC's own Delete zeroes it already); Sprinter Boot puts DSS boot loader on a FAT hard disk (as SYS C:), so a new disk with DSS files boots. Compile (F9) assembles a project with sjasmplus built to WebAssembly; output, listing and log go to RAM disk.
- Graf Search: memory shown as a picture in ZX, ATM and TS-Conf graphics modes.
- RZX: playback with a seek bar over screen and Take control (ZX Spectrum 48K / 128K / +2 on Sinclair ROMs), with its ZX ULAX .dux too; recording from Save on ZX Spectrum 48K / 128K / +2, Pentagon, +3.
- On-screen keyboards: ZX+, ZX48, XT (short, arrows in main block) and XTf (full PC keyboard without number pad); joystick, touch mouse, Kempston mouse. A phone in landscape: keyboard is split to both sides of screen.
- Screen: F6 saves a screenshot (PNG as shown, or ZX screen as SCR); MMC / GOTEK over screen (gray) while DivMMC / Gotek is on, a click switches it off; Hide Menu Bar (top-left corner brings it back), Mix Frames for GMX gigascreen pictures, landscape layout for phones.
- Load: server lists, a local server folder, files of this computer and browser storage (files kept as they were opened, a ZIP as a ZIP: Mount / Run asks which image).
- REST API: a link can choose machine and its speed, insert disks, tapes, HDD, SD, MMC and USB stick images, and start a program; 3d= turns the 3D board on (zx3d or atm3d) or off (none) for a visit; Tools / REST API link builds one (a file from server list brings its own run link into fields).
- Offline copy through a service worker (https or localhost).

## Hard disks and SD cards

- Images: a raw image (.hdd, .img, .hdf) with its geometry in a .chs file next to it in ZIP (CHS=C/H/S Interface=...), or a fixed VHD that has geometry in its footer (no .chs needed). A dynamic VHD is not read: convert it to a fixed one.
- TR-DOS files outside TR-DOS (any other disk: CP/M, iS-DOS, FAT, Browser, RAM, ZIP, PC): plain files, copied byte for byte under their own names. Copy / Download show two check boxes when one side is a TR-DOS disk: *as Hobeta* (TR-DOS -> other writes Hobeta `NAME.$t`, CP/M `NAME.<TYPE>TR`; Hobeta files are always restored to TR-DOS) and *Ext in start* (on: 3-letter extension lives in start field, `guide_ru.txt` is type `t`, start `xt`; capital type letters give `NAME.<type>`; off: extension is type letter only, `CURT.COM` -> `CURT.C`).
- File systems: File Commander reads and writes FAT12, FAT16 and FAT32, on a whole image (superfloppy) or in MBR partitions, for HDD and SD images alike.
- New Disk (File Commander): HDD FAT and SD card as FAT16 or FAT32 (Auto: FAT16 up to 256 MB, FAT32 above; FAT32 needs at least 35 MB), both made as a fixed VHD (no .chs). SD images of NedoOS, Wild Commander and OSZ are made as FAT32 VHD.
- Save: an SD, MMC or USB (Gotek) card image goes out as a fixed VHD (it can be mounted on a PC) or a raw IMG, by default as card was put in (last choice is kept); an HDD that is a VHD goes out alone, a raw one with its .chs.
- Sprinter: a 64 MB fixed VHD with one FAT16 partition (16 heads, 63 sectors), Estex DSS 1.71 and system.zip of Sprinter Team update 3.06. a 16 MB disk with DSS 1.71, FM and TMNT Fighters 1.2. A disk of your own: File Commander / New Disk / HDD FAT, copy DSS files onto it, then Files / Sprinter Boot.

## ZX Spectrum Next

-- Terms: distribution is under Next License (LICENSE.md in it): no sale, no duplication fee; a copy without source code must have a link to it. Full distribution: https://www.specnext.com/latestdistro/ , sources: https://gitlab.com/thesmog358/tbblue

## License

Code written for this port is released under MIT license, see LICENSE. UnrealSpeccy sources and third-party components keep their own terms, which are listed in the same file.

## Credits

- UnrealSpeccy by SMT and its contributors.
- Xpeccy by SAM style: model for deBUGa debugger.
- TS-Labs: ZX Evolution and TS-Conf.
- Peters Plus (Ivan Mak and team): Sprinter Sp2000, its BIOS and Estex DSS; Sprinter Team: BIOS 3.06, Estex DSS 1.71 and their system software (2009–2025, update of 25.06.2025); Anton Enin: Flex Navigator, TASM, GFX Viewer; Vasil Ivanov: FM (programs on hdd/dss.zip); Andrei I. Holub: MAME Sprinter driver.
- MOA: GMX board of Scorpion ZS 256 and Shadow Service Monitor; LW / PL(M): ProfRom_full.44.9643.zip from channel ProfROM (https://t.me/ZS_ProfRom/10596): ProfROM 4.44su, GMX flash of 2022–2025 (GMX Loader 2.00, Shadow Service Monitor 6.44su).
- SpecNext Ltd: ZX Spectrum Next and System/Next distribution; Garry Lancaster: NextZXOS; Andrei I. Holub: MAME Spectrum Next driver.
- Lethargeek: author of ZX ULAX and of the .dux format (board, its documentation, emuL emulator, game pack of dux colorizations); drbars: troubleshooting of ZX ULAX and .dux.
- Spectre: overall troubleshooting and new ideas.
- Mario Prato: DivMMC; Papaya Dezign (lordcoxis, UB880D and contributors): esxDOS.
- Keir Fraser: FlashFloppy (Direct Access); Jean-François Del Nero: HxC Floppy Emulator's Direct Access; SD card timing profiles of Unreal-NG (alfishe).
- izzx: OSZ, multitasking OS of Scorpion GMX.
- Alone Coder and NedoOS team: NedoOS.
- sjasmplus by Aprisobal, z00m128 and contributors (BSD-3-Clause).
- RZX format by Ramsoft; Sinclair ROMs © Amstrad, distributed with its permission.
- ymfm by Aaron Giles; stb_image by Sean Barrett; inflate code follows puff by Mark Adler.
