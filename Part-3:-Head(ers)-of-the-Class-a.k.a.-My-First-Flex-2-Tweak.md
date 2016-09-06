So I need to find a "User-Agent" that the Mail app was sending. That's all I know.

After spending hours looking through the `MailAppController` in FLEX (and sometimes crashing it due to the number of results), I needed a better way.

## Searching iOS Headers

It turns out people have taken class dumps of the entire iOS and put it on Github for learning & searching purposes. The class dumps don't contain the *code*, only the *headers* (methods and property names, as well as the class structures).

For example, see CPDigitalDarkroom's repo: https://github.com/CPDigitalDarkroom/iOS9-SpringBoard-Headers/

You can easily search Repos on Github, such as [this search for `useragent` in CPDigitalDarkroom's repo](https://github.com/CPDigitalDarkroom/iOS9-SpringBoard-Headers/search?utf8=%E2%9C%93&q=userAgent) which shows some results.

After scanning the results, I didn't see anything *specific* to the "Mail" app or "Exchange", which meant I needed to try modifying *all* of the `userAgent` fields and see which one was being used by the Mail app.

## Overriding in Flex 2

This was easy. Almost too easy. Let's look at one of the results:

[`/System/Library/PrivateFrameworks/ManagedConfiguration.framework/MCHTTPTransaction.h`](https://github.com/CPDigitalDarkroom/iOS9-SpringBoard-Headers/blob/a11be523d5644a178614585ff57f9638300c2cc0/System/Library/PrivateFrameworks/ManagedConfiguration.framework/MCHTTPTransaction.h)
* Contains `@property (nonatomic,retain) NSString * userAgent;`

The important parts of that path are:
* `ManagedConfiguration` (the Library)
* `MCHTTPTransaction` (the Class)
* `userAgent` (the Property)

And another:

[`/System/Library/PrivateFrameworks/DataAccess.framework/DATaskManager.h`](https://github.com/CPDigitalDarkroom/iOS9-SpringBoard-Headers/blob/a11be523d5644a178614585ff57f9638300c2cc0/System/Library/PrivateFrameworks/DataAccess.framework/DATaskManager.h)

* `DataAccess` (Library)
* `DATaskManager` (Class)
* `-(id)userAgent` (Method)

For each result, I created/updated my Flex 2 tweak to override each of the Library/Class/Method in the search results. This would override with a Return Value `NSString` of `iPhone8C2/1037.36` (i.e. `9.3.5`). Then I enabled the tweak in Flex 2 (checkbox), refreshed the Mail app, and saw if it worked.

Eventually I found that I could spoof the `User-Agent` by overriding the `DataAccess > DATaskManager > userAgent` method to return the newer User-Agent expected by the server. I confirmed this using FLEX's `Network History` view.

Note that some libraries won't be found in the Flex 2 class dump. This means the application you're overriding (Mail in my case) does not use that library. So just skip it and move on.

I noticed that while Mail worked, Calendar didn't. So I changed the tweak to be System-Wide, then confirmed Calendar worked, and then submitted the tweak to Flex 2's Cloud Tweaks as *"Exchange (Mail/Calendar) 9.3.5 Override"*. Already 10 downloads!

So there. Problem solved... but only as a Flex 2 tweak. I'm worried that:

1. People might not know the tweak exists in the Flex 2 Tweak Cloud, or won't be able to find it (there's no way to search in Flex 2 !!!)
2. People don't want to spend $4 for what is a really simple tweak.

And I want to learn how to make an iOS jailbreak tweak. And I want it to be free!