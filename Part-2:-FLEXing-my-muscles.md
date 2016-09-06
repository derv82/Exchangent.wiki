## (Flipboard) FLEX to the Rescue!

[Flipboard/Flex](https://github.com/Flipboard/FLEX) (referred to as *FLEX* from here on out, not to be confused with "Flex 2" mentioned earlier) is *"An in-app debugging and exploration tool for iOS"*.

This GIF barely scratches the surface on what FLEX allows you to do:

![Flipboard FLEX gif](https://camo.githubusercontent.com/9986601c5e4306f7935032465911c0f70596e046/687474703a2f2f656e67696e656572696e672e666c6970626f6172642e636f6d2f6173736574732f666c65782f62617369632d766965772d6578706c6f726174696f6e2e676966)

## Installing FLEX is easy

Just search BigBoss repo for [Flipboard Flex Loader](http://moreinfo.thebigboss.org/moreinfo/depiction.php?file=flipboardflexloaderDp) and install it. You have to "whitelist" which applications will show the FLEX bar within settings (kind of a pain).

But I also installed [FLEXing](http://moreinfo.thebigboss.org/moreinfo/depiction.php?file=flexingDp) (BigBoss) which allows you to launch the FLEX bar from *anywhere* using an [Activator](http://rpetri.ch/cydia/activator/beta/) action. No settings-modification required (except setting up the Activator gesture).

Now I can open the Mail application on my iPhone, trigger Activator to open the FLEX pane, and dive in.

FLEX shows you a *lot* of things. What I found most useful was:

## Network History

Turn on Network Debugging within FLEX: `Menu > Network History > Settings > Network Debugging (on)`

This allows you to see exactly what is being sent to/from the server, including headers. I saw this in the `Request Headers` (headers sent from my device to the email server):

`User-Agent: iPhone8C2/1037.34`

Weird. It doesn't say `iPhone6S+/9.3.3` like I would expect. It's obfuscated somehow.

Googling for `iPhone8C2` brought me to http://justworks.ca/blog/ios-and (*"Exchange ActiveSync iOS and Android User Agent Strings"*) which contains a list of iDevices and iOS versions, and their mappings to this User-Agent format.

Looks like `iPhone8C2` means `iPhone6S+` and `1037.34` means `9.3.3`. And iOS version `9.3.5` maps to `1037.36`.

So all I have to do is change the User-Agent headers in the mail app to say `1037.36` instead of `1037.34`. Seems easy enough.

## FLEX's `*Controller` view

FLEX loads all elements related to the currently-running application. For the `MobileMail` app, this includes `MobileMail Classes`, `MailAppController`, `MFApplicationSceneController`, etc. all the way up to `UIDevice`.

What I found useful was the `MailAppController` as it provided all classes used by the Mail app *with references to the instantiated classes*. This way I can dive into the currently-running processes to view the inner-workings.

FLEX's Controller view is a "class dump" similar to Flex 2, but it's better-organized, contains references to running objects, and allows you to **call** methods & **view** properties for any class!

## Aside: FLEX will be invaluable later during my tweak's development

Other features in FLEX include "System Log" which is a semi-easy way of viewing the system log. This comes in handy later when we start writing to the system log.

Also, validation! I need to know if my soon-to-be-written tweak works, so now I can simply look at the Network History in FLEX and see which `User-Agent` I'm sending. Easy!

Now that I can arbitrarily call methods and view properties of the Mail application's libraries, I need to know where to look.