* I'm not responsible for bricked motherboards, dead SSDs, thermonuclear war, or you getting fired because windows got a new update (like it did for me...).
* YOU are choosing to make these modifications, and if you point the finger at me for messing up your PC, I will laugh at you.
* Your warranty will be void if you tamper with any part of your device / firmware.


ASRock H81M-VG4 R2.0 P1.70 unofficial release by FrancoTecno

BIOS Date : 20/12/2026

Based on ASRock H81M-BDS R2.0 P1.81 (port)

Tested and using on my H81M-VG4 R2.0


Features :

- dTPM 2.0 Support
- Resizable Bar support (reBART project)
- Updated Secure Boot keys (PK/KEK/DB/DBX)
- Updated Intel Microcode (0x28)
- Updated iGPU GOP Module
- Unlocked and adapted UEFI Setup vars ;
NVMe options menu
ME Update menu
PCI settings
Network Stack
Intel RC Driver version details
Secure Boot Key Management
etc


Bugs :
- Wrong BIOS version reported in SMbiosdata (Windows System Information)
- Wrong +12v sensor reading in Setup
- You tell me

unknown bugs may appear since its a PORT of a BETA bios from another motherboard model, be aware of that. Anyway you can report them to try a workaround!


Microcode 0x07 Version :
This version contains all new features described above, but replaces the microcode by an older one who makes non-K CPUs to get maximum multiplier ratio on all Cores.
Using this microcode exposes you to unmitigated and unpatched vulnerabilities on microcode side (like very knowed Spectre and Meltdown mitigations).
To make use of this microcode, you also need to avoid the microcode override by Windows kernel/Linux, modifying a .DLL or adding a bootarg in linux.
To put all cores at maximum ratio, you can use ThrottleStop and set all cores to maximum multiplier it allows in the FIVR section.
Also, latest microcode versions (from 0x23) have performance penalties due to built-in mitigations for above mentioned vulnerabilities, so you can get a better multitasking performance 
using an older microcode version like this one.


Instructions to flash :

Requirements : a USB flash drive

1 - Plug your USB flash drive

2 - Run "rufus.exe" on utilities folder

3 - On boot selection, select "freeDOS" image inside and click under on START

4 - Drag "AFUDOS.exe" into the USB root folder

5 - Drag BIOS file ("H8M4R2_1.70") into the USB root folder

6 - Restart the PC and boot with the USB flash drive (F11 Key), be sure of being in CSM UEFI mode (disabled fast boot mode)

7 - Once in Command Prompt, lets make a current BIOS dump, this only makes a copy of the BIOS region of the SPI chip (not Intel ME region). Write "afudos.exe /o dump.rom" on Command Line. This will create a .ROM file in the USB drive root

8 - Lets flash the new BIOS, "afudos.exe H8M4R2_1.70 /P /B /N /GAN". if you get an error message about BIOS size mismatching, abort the flash process!!!

9 - Once it finishes, do CTRL+ALT+DEL(Supr) key combination to restart the system

10 - If ASRock logo appears, the new BIOS should be successfully flashed! Check BIOS version on UEFI Setup to confirm

11 - Perform a CMOSCLR, changing physical jumper position for a few seconds, disconnecting RTC battery and pushing power buton for 30 seconds with any power source disconnected, to ensure a clean NVRAM.

12 - Enjoy!


if you need to back to your previous BIOS version, do the same steps but aiming to your dump file. e.g: "afudos.exe dump.rom /P /B /N /GAN"
save your dump file carefully!
You can even use this BIOS file to directly flash your SPI NOR chip with an external SPI programmer, this board model uses a DIP8 header so you dont need soldering skills.


Post-flash :

-You should be able to use a dTPM 2.0 module now, as a personal recommendation, use an INFINEON SLB9665 chip, but probably any ASRock TPM 2.0 18pin Module listed on aliexpress should work.

If you get TPM Attestation errors on game anticheats, be sure of updating the TPM Firmware.

-New Windows compilations signing its bootloader with newer CA 2023 certificate now should be able to boot with secure boot mode (Windows 11 25H2+).

-to set up ReBar, you should run "ReBarState.exe" and select a BAR size, setting Rebar at the first time may be tedious, be sure of doing a NVRAM reset (CMOSCLR) before all and try first with lower BAR values like 512MB



Special thanks to :

[@xCuri0](https://github.com/xCuri0) , for ReBarUEFI 

[@roschank](https://github.com/roschank) , for reBART

[@Longsoft](https://github.com/longsoft) , for UEFITool

SoniX, for UBU Tool



Discord : FrancoTecno

NotebookTalk : FrancoTecno

Win-Raid forum : FrancoTecno

