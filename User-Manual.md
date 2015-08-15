Before starting, if what you are going to read reminds you of [this tutorial ](http://heartnokuni.livejournal.com/70323.html), it's normal. HAT is basically a tool that automates some parts of the manual text hooking workaround described there.

If you are using HAT for the first time on a game, let the following steps guide you:

1. Start your game, or start your emulator, then your game.
2. Start Cheat Engine. If you want to hook the text of an emulated games, chances are you will need to enable memory mapping: Edit > Settings > Scan Settings > Check "MEM_MAPPED". This is not necessary for JPCSP, but it is for PPSSPP, for example.  
![MEM_MAPPED option](http://mx-futhark.github.io/hook-any-text/images/tutorial/user_manual_001.png)
3. Open the process corresponding to your game or emulator: File > Open Process, or click the blinking button.
4. Play the game until someone starts to speak, or until narration text appears.
5. Write the Japanese line (or part of it) you see on screen somewhere. Try to make it as long as possible to make Step 8 easier, and make sure there are no errors. If you have no idea how to Japanese, either: 
   * Take a screen capture and upload it to an online [OCR](http://maggie.ocrgrid.org/nhocr/).
   * Ask for help from someonewho does.
   * Try to copy a sequence of hiragana visually using a [virtual keyboard](http://www.lexilogos.com/keyboard/hiragana.htm). Be careful, some of these characters are pretty similar to one another.
6. Convert the line you just wrote to hexadecimal, using the same encoding for the string as the one used by the game. Most Japanese games are either encoded in Shift-JIS, UTF-16 or UTF-8. If you don't know which is the right one, you will have to experiment. Shift-JIS is very common, though. Hexadecimal conversion can be done [here](http://freaka.freehostia.com/charset_js2.html) for Shift-JIS and [here](http://www.mobilefish.com/services/latin_utf_base64_to_hex/latin_utf_base64_to_hex.php#text_hex_output) for UTF-8 and UTF-16. Be careful, UTF-16 doesn't force a specific [endianness](https://fr.wikipedia.org/wiki/Endianness). You may need to try UTF-16 for both big endian and little endian. The "Original Text" tab of Translation Aggregator can also do the job: right click > SJIS to Hex or UTF16 to Hex (endianness depending on your system, little endian for x86)  
![MEM_MAPPED option](http://mx-futhark.github.io/hook-any-text/images/tutorial/user_manual_002.png)
7. At this point, pausing the game if you are using an emulator is recommended. Now, select "Array of byte" as value type in Cheat Engine and copy your hexadecimal string into the "Value" text box, then start a new scan.  
![MEM_MAPPED option](http://mx-futhark.github.io/hook-any-text/images/tutorial/user_manual_003.png)
8. A few addresses should show up in the container on the left. If none do, either your string or the encoding you chose is wrong. If more than one address show up, good: choose one. You might want to write down the list of addresses and redo the whole process to compare the first list with the second one, it will let you know which addresses are fixed. If there is no fixed address, you will need to redo the whole process everytime you start the game. If there is more than one fixed address, you will need to experiment.  
![MEM_MAPPED option](http://mx-futhark.github.io/hook-any-text/images/tutorial/user_manual_004.png)  
When you find a good one, save it: right click on it > add selected addresses to the addresslist, and File > Save As...
9. Open the memory viewer (Ctrl+B or right click > browse this memory region on the address you found in the previous step) and select a region starting from where your string starts. If you have no idea what you're seeing, just select as many hexadecimal symbols as you can, starting from the top-left part of the memory view, on the right of the hexadecimal address column.  
![MEM_MAPPED option](http://mx-futhark.github.io/hook-any-text/images/tutorial/user_manual_005.png)
10. Unpause the game if you paused in at step 7. Now, play. Every new line is put in the clipboard. If you are using Translation Aggregator, it will detect changes in the clipboard automatically. If new lines are not detected, chances are you selected the wrong address. Go back to step 8. If you chose the right address, you should see hexadecimal values changing in the memory viewer at the same time as the text changes in the game.

If you found a fixed address, you can skip steps 4 to 8 by opening the Cheat Table you saved in step 8 and browsing its memory region. You can further automate the process by enabling Cheat Engine to attach itself automatically to a process: Setting > General Settings > Automatically attach to processes named ...