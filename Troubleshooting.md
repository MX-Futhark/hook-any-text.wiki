#### I want to use HAT because I can't read Japanese, and yet it expects me to write Japanese to use it...

This behaviour will be fixed as soon as possible, but keep in mind that HAT is still a very young project. You indeed need to write one line in Japanese every time you need to use HAT with a new game, but the task is not as daunting as it sounds, even if you can't read moon runes. There are several solution to your problem:
 * The easy way: ask someone who can write Japanese. The translation section of visual novel forums is generally a good place to start if you explain your situation.
 * The other easy way: use an optical character recognition system. Take a screenshot of the line you want to use, crop it, and feed it to an OCR. [This one](http://maggie.ocrgrid.org/nhocr/) is free and works pretty well, provided the character are well defined.
 * The hard way: try to copy a sequence of hiragana visually using a [virtual keyboard](http://www.lexilogos.com/keyboard/hiragana.htm). Be careful, some of these characters are pretty similar to one another.

#### I followed the user manual perfectly, and I can't seem to find a good address.

Your game might not yet be supported by HAT. You might have better chance with a different text hooker. All games known not to work with HAT are listed [[here|Unsupported-games]].

#### Some dialog seems not to be recognized by HAT.

HAT uses a parameter called "strictness" which defines at which point a string is considered garbage. Currently (v0.4.0), the default value is 20, but you can change it by opening selectionConverter.lua in a text editor in administrator mode, and decrease the value at the end of the following line:
```
local STRICTNESS = 20
```
The new value may be negative.

#### Weird characters show up before or after of the dialog.

The issue is the opposite of the above. Increase the strictness.

#### Weird characters show up in the middle of the dialog.

These characters are formatting information used by the game. Currently (v0.4.0), HAT does not remove formatting information. User-made pattern replacement will be added in a later version in order to solve this problem.

#### The dialog is sometimes entirely replaced by a bunch of incomprehensible characters.

The encoding detection may have failed. Currently (v0.4.0), HAT does not require the user to inform it of the encoding used by the game, and proceeds to detecting the right encoding by itself. The method is not flawless, though, and you might want to fix the encoding while playing. Open selectionConverter.lua in a text editor in administrator mode, and change the content of the string in the following line:
```
local ENCODING = "-detect-enc"
```
Valid values for the ENCODING variable are:
 * "-sjis" for Shift JIS. This is the most likely one. If it doesn't work, try the other ones below.
 * "-utf16-le" for UTF-16 little endian.
 * "-utf16-be" for UTF-16 big endian.
 * "-utf8" for UTF-8.

#### Cmd.exe shows up when I open Cheat Engine with HAT is installed, and HAT stops working if I close it

This behaviour will be fixed in a later version.