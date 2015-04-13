## Description

EPGP Settings window allows you to switch between DKP and EPGP mode , set GP formula and decay options.
This window is accessed from Settings window with button "EPGP Settings" in the bottom part of the [Settings window](Settings window).

Each item slot and quality has it's own modifier , additionally you can add your own multiplier. GP values can be seen on item tooltips (Settings window).

Decay can be performed here or from main window , there's no difference.It can be performed for EP and GP at the same time and is tracked by Undo. There are some Decay options:
* Use rounded values for Decay:
    * Typically EP/GP values are stored with quite a few decimal places , you can decay those values like you see them in roster , depending on the precision you have set in Settings window.
* Real GP Decay:
    * From standard (effective) GP value Base GP will be subtracted , this new value is decayed and the Base GP is added back to the decayed value.
* Don't allow GP to drop below 1.

On the very bottom you can set MinEP and BaseGP values which serve as the default values.Note that EP cannot be lower than MinEP.

## Screenshots
![Imgur](http://i.imgur.com/RXzH5vS.png)