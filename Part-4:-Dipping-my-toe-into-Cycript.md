The website http://www.cycript.org/ summarizes it nicely:

> Cycript allows developers to explore and modify running applications on either iOS or Mac OS X using a hybrid of Objective-C++ and JavaScript syntax through an interactive console that features syntax highlighting and tab completion.

So you know how we were looking at `DataAccess > DATaskManager > userAgent` before? Here is a way to call that method using Cycript (from the terminal):

```bash
# Attach to the mail application process
% cycript -p MobileMail

# Confirm the class DATaskManager is known
cy# DATaskManager
DATaskManager

# Select a running instance of DATaskManager
cy# choose(DATaskManager)
[#"<ASTaskManager: 0x12cded5c0>"]

# Store the only instance in a variable
cy# var datm = choose(DATaskManager)[0]
#"<ASTaskManager: 0x12cded5c0>"

# Autcompletion of properties/methods
cy# datm.<tab>
Display all 201 possibilities? (y or n)
n

# Call the "userAgent" method
cy# datm.userAgent()
@"iPhone8C2/1307.34"

# Exit via Ctrl+D or:
cy# ?exit
```

You can also *really easily* hook into methods/properties using Cycript:

```javascript
MS.hookMessage(DATaskManager, @selector(userAgent), function() {
    return @"Apple-iPhone8C2/1307.36";
  }
)
```

Then open the Mail app, refresh mail, confirm it works using FLEX's `Networking History`.

You can learn more about Cycript at the website. You can install it via Cydia, or [read the manual](http://www.cycript.org/manual/) with more info on the language, and integrating Cycript with MobileSubstrate.

But from playing with Cycript, I know for a fact that MobileSubstrate can hook into this class/method, and override what is returned, and that this will solve my problem.

I did not pursue creating/publishing my tweak using Cycript (instead I opted to create a tweak the "common" way using Theos). Mostly because I didn't know how to publish a tweak to a repo that was written in Cycript, and I didn't know how to get Cycript to interact with the iOS Preferences.