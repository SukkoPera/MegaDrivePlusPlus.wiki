1. **Is MegaDrive++ compatible with all games?**

   MegaDrive only *passively* snoops the signals between the controller and the console, it does not interfere with them at all. This means that while it can interpret the signals incorrectly and misbehave in its own functions (i.e. trigger a spurious reset or change region randomly), it cannot cause any misinterpretation of controller inputs in games.

   The In-Game Reset function should work on all games. There are currently some issues with EA games getting stuck in a reset loop but hopefully that will be fixed soon.

   Setting the console region should also work on all games if you do that before the game starts. Also see next question.

2. **Will all games allow switching video mode during play?**

   No, some games will crash, hang or lose sync if you do that. For instance, _Sonic_ is pretty forgiving, while _Streets of Rage 3_ is definitely not. Try to set the desired mode as soon as the game starts, and please report problematic games so that we can build a list.

3. **MegaDrive++ does not seem to detect my controller movements! It does not react to IGR and it does not switch video modes!**

   Did you download the *readpad.S* file and put it in the same directory as *MegaDrivePlusPlus.ino* before compiling?

4. **I get an error similar to the following one during compiling, what shall I do?**
  
   ```
   avrdude: stk500_recv(): programmer is not responding
   avrdude: stk500_getsync() attempt 1 of 10: not in sync: resp=0x3a
   ```
  
   Disconnect your controller before flashing.

5. **Does this work with an adapter for Master System games?**

   No idea. Please report back if you have any information.

6. **Does this work with Sega CD?**

   No idea. Please report back if you have any information.

7. **Does this work on the Sega Saturn?**

   The switchless mods on the Mega Drive and Saturn are basically the same, as the original D4s/Seb mod works with both with exactly the same code and the same PIC. Although, While it sounds simple enough, the Saturn controller protocol is not compatibile with the Mega Drive's, so MegaDrive++ *should* work for region/video mode setting, but you will only be able to use the reset button to switch modes. No mode switch through the controller and no IGR functions will be available.

   Anyway no tests have been made in this regard, so this is not supported, try it at your own risk.

8. **Pin 0 on the Arduino Nano is actually the *second* pin. Is this an error in the silkscreen? What pin shall I solder to?**

   The correct pin to solder pad port pin 9 is RX0, TX1 must have nothing connected. For some weird reason, TX1 is the first pin on the Nano, and RX0 is the second, but RX0 is still the correct pin to solder to.

9. **I'm having troubles with the screen positioning: PAL mode is OK, but the NTSC mode is quite far off to the right - is this normal?**

    MegaDrive++ only tells the console to switch to NTSC mode, it has no control on the signal that the console actually generates, so it cannot center (or de-center, for that matter) the display. Anyway all my consoles generate slightly different signals, luckily I run them through an upscaler so I can correct the image a bit.

10. **How does the Mega Drive/Genesis controller protocol work?**

    A description of the Mega Drive controller protocol can be found at the following pages:
    - http://www.cs.cmu.edu/~chuck/infopg/segasix.txt
    - https://applause.elfmimi.jp/md6bpad-e.html
    - http://mdpal60.net/wiki/megadrive/regionmod/start

    Some of the above pages have also been archived on this wiki, in case they disappear, have a look at the menu on the right.