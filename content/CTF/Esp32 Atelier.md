# Tools:
- esptool: communicate with the ROM bootloader of Espressif Systems microcontrollers. [esptool github](https://github.com/espressif/esptool)
- pyserial: communicate with external hardware devices over a serial port. [pyserial github](https://github.com/pyserial/pyserial)
- ghidra: software reverse engineering (SRE) framework. [ghidra github](https://github.com/nationalsecurityagency/ghidra)
- esp32 ghidra-extension: allows you to import ESP32 flash images into Ghidra [esp 32 flash loader](https://github.com/dynacylabs/ghidra-esp32-flash-loader)
# Questions:

## Esptool (Hardware)
First, you need to find some informations about the esp.
1) What is the chip type ?
2) What is the flash size ?
3) What is your port ?
4) What is the welcome message ?
5) What is the command to read flash memory content ?
## Ghidra (Reverse Engineering)
At this point, you should have dump the flash memory content and have a `.bin` file. You will need to install an extension to import ESP32 flash images, as Ghidra cannot recognize the binary by default. You may want to follow this tutorial: [Nardre.com esp32 ctf ](https://nardre.com/CTF/ESP32-Hackropole-2026).
1) What is the Setup function virtual address ? (You may find strings search usefull)
2) What is the Loop function virtual address ?
3) What is the print_flag function virtual address ?
4) What is the encryption algorithm (ask LLM) ?  The encrypted flag ?The key ?
5) What is the flag ?
## Patching
6) What is the check_flag virtual address ?
7) What is the jump branch virtual address ?
8) What is the NOP assembly bytes in xTensa ?
9) What is the esptool write commands
10) What is the error ?
11) What is the app0 section offset ?
12) What is the new checksum and the  new sha256 ?
13) What happend on the regenbox when flag is printed ?
# Bonus
14) What is the check_flag password ? 
15) What are the GPIO pins numbers ?
# Answers:
## Esptool
1) ESP32-S3
2) 8MB
3) /dev/ttyACM0 (depends on your machine)
4) RegenBox redonne vie à vos piles jetables. https://regenbox.org. baurate: 115200.
5) ./esptool read-flash 0 0x800000 dump.bin
## Ghidra
1) 0x42002090
2) 0x420020e8
3) 0x4200219c
4) RC4, [0x74, 0xbc, 0xcd, 0x77, 0xad, 0x1c, 0x1d, 0x2a, 0xca, 0x44, 0x23, 0x98, 0xe6, 0xb9, 0x67, 0xb4, 0x48, 0x37, 0x57, 0x24, 0x0d, 0x7d, 0xfe, 0x7c, 0x87, 0x3a, 0x27, 0x09, 0xe5, 0xef, 0x7b, 0x64, 0xbc, 0xbf, 0x2b, 0xe7, 0xfa, 0xdc, 0x8b, 0x04, 0x4a, 0x00 ], RegenBox
5) Flag{LaCryptoDansLeReverseDansL'Hardware}
## Patching
6) 0x42002120
7) 0x42002102
8) 3d f0           nop.n
9)   ./esptool write-flash 0 ../patched.bin
10) E (78) esp_image: Checksum failed. Calculated 0x11 read 0xfa
11) 0x10000
12) 0x11, b'\xe0z%kkK\xfe#\xb88\x0f\x92x\xd3\x89\xf8\xec\xb8\xdf\xf1\x84\xaf\xf8\xee\xaa<\xa2U\xf0\xc6\x80\x7f'
13) Animation with colors.
## Password
14) [0, 2, 0, 1, 2, 3, 2, 0, 0, 1, 2, 3, 3, 2, 1, 0]
15) 16, 17, 18, 3 for the read and 6 for the led

# Thanks
https://medium.com/@wilcovanbeijnum/tutorial-hacking-and-patching-firmware-of-esp32-based-iot-devices-c12ba71a6522
