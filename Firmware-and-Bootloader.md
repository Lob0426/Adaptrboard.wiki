This page under construction, it might take some time to finish this. Help would be appreciated.

To upgrade to the SKR boards, from the Printrboard's, you need a Firmware that has the right settings to operate that particular board and your printers installed hardware. Many of these can be found here [Printrbot Adaptrboard](https://github.com/Printrbot/Adaptrboard).

The SKR boards come with a Bootloader installed. This makes the "Flashing" of the board very easy to do. You find the right firmware for your board, and its installed hardware, copy it to the Micro SD card and install it in the Motherboards Micro SD card slot. Then you power up the printer (or just the board) and let it update. This normally takes 10 to 15 seconds. Then remove the MicroSD card from the motherboard. If you plan on using this card in the printer, remove the "firmware.bin" file from the card. If you don't, it will update every time you power on the printer. This is not good for the life of the FLASH storage and slows down your printer from being ready to use. You cannot use the SD card  or USB ports on the TFT display to perform these updates. The card must be in the Motherboards MicroSD card port!

If you have some non-standard hardware you may need to "Roll your own" firmware or find someone to do it for you. There are a lot of settings that can be changed to accommodate different hardware. That will be what needs to be written here for further information. There are some good video's about SKR boards and firmware!

[3D MakeIt](https://www.youtube.com/watch?time_continue=1&v=KZZXaDGCWpo&feature=emb_logo)

to be continued.