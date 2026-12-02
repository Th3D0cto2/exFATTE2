# exFATTE2

Installs the exFAT driver on a Nintendo Switch 2 on firmware 23.0.1 with kaiHEN, completely offline, with no Switch 1.
The PC and the console share the board's wifi: N-Hole from a Civ-Autoloader ESP32-S3, or 90DNSpico from a Pico 2 W.

One window: tick the requirements, drop four files (your prod.keys, a Switch 1 firmware zip, the Switch 2 23.0.1
firmware zip, the AIO zip by JmpCallPoo), pick the SD card, then fire (firewall rules), play (server), skull (rules
removed). A step-by-step strip shows every move on the PC, the board and the console; every error is explained in the
log and behind the ! button.

Download the one `exFATTE2.exe` from Releases. Nothing to install; it unpacks itself into `%LOCALAPPDATA%\exFATTE2`
on first start. Needs the Microsoft Edge WebView2 Runtime, which Windows 11 and updated Windows 10 already have.
Nothing is downloaded by the app and nothing leaves the PC. Keys and firmware are your own dumps, never shared.

## Credits

- kaiHEN: ouncebrew and kurumuz
- ns2jb: pepsipu, kurumuz
- CivSwitch: Gezine
- CivSwitch Kit: mza1010, on slapah and Hokage's work
- civ7-fs: HerXayah
- CivSwitchFS and Civ-Autoloader, the N-Hole board: SeanHeuc
- AIO nx2-local-updater, the server and the installer: JmpCallPoo
- 90DNS, the Pico wifi: the 90DNS project
- Lockpick_RCM: shchmue
- exFATTE2: TH3D0CTO2

## License

GPL-2.0. See LICENSE. Python is under the PSF license.
The complete source is inside the exe and sits in `%LOCALAPPDATA%\exFATTE2\app` after the first start.
