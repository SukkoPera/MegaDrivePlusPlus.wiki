1. **Is MegaDrive++ compatible with all games?**

   MegaDrive only *passively* snoops the signals between the controller and the console, it does not interfere with them at all. This means that while it can interpret the signals incorrectly and misbehave in its own functions (i.e. trigger a spurious reset or change region randomly), it cannot cause any misinterpretation of controller inputs in games.

   The In-Game Reset function should work on all games. There are currently some issues with EA games getting stuck in a reset loop but hopefully that will be fixed soon.

   Setting the console region should also work on all games if you do that before the game starts. Also see next question.

2. **Will all games allow switching video mode during play?**

   No, some games will crash, hang or lose sync if you do that. For instance, _Sonic_ is pretty forgiving, while _Streets of Rage 3_ is definitely not. Try to set the desired mode as soon as the game starts, and please report problematic games so that we can build a list.

3. **MegaDrive++ does not seem to detect my controller movements! It does not react to IGR and it does not switch video modes!**

   Did you download the *readpad.S* file and put it in the same directory as *MegaDrivePlusPlus.ino* before compiling?

4. **How does the Mega Drive/Genesis controller protocol work?**

   A description of the Mega Drive controller protocol can be found at the following pages:
   - http://www.cs.cmu.edu/~chuck/infopg/segasix.txt
   - https://applause.elfmimi.jp/md6bpad-e.html
   - http://mdpal60.net/wiki/megadrive/regionmod/start

   Some of the above pages have also been archived on this wiki, in case they disappear, have a look at the menu on the right.