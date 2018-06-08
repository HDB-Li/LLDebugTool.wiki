## 这个页面讲述了如何仅在Debug环境中使用LLDebugTool。

[Click here for an English introduction](https://github.com/HDB-Li/LLDebugTool/wiki/Use-in-Debug-environment)

#### CocoaPods
通常情况下，当你只想在`Debug`环境下使用某个库时，你会在Podfile里这样写入一行`pod 'LLDebugTool' ,:configurations => ['Debug']`。

当您以这种方式进行集成时，您将发现您的代码在`Release`环境中会有许多报错，您可以通过以下方式解决大多数的`LLDebugTool`和`LLConfig`锁造成的报错。您可以通过在`#ifdef DEBUG`和`#endif`来包裹着`LLDebugTool`的代码，来确保该代码只在`Debug`环境中编译。

```
#ifdef DEBUG
#import "LLDebug.h"
#endif

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
#ifdef DEBUG
    [LLConfig sharedConfig].userIdentity = @"Your user Identity";
    [[LLDebugTool sharedTool] startWorking];
#endif
}
```

如果它是`LLog`宏或其他的`LLog`宏，那么这样做就显得很傻，因为您需要在每个`LLog`宏前后添加`#ifdef DEBUG`和`#endif`。更好的解决这个问题，可以查看[`LLDebugToolMacros.h`](https://github.com/HDB-Li/LLDebugTool/blob/master/LLDebugTool/DebugTool/LLDebugToolMacros.h)这个文件，并将以下代码复制到PCH文件中。

```
// Your PCH file.
#ifndef DEBUG
 #define LLog(fmt, ...) NSLog(fmt)
 #define LLog_Event(event , fmt , ...) NSLog(fmt)
 #define LLog_Alert(fmt, ...) NSLog(fmt)
 #define LLog_Alert_Event(event, fmt , ...) NSLog(fmt)
 #define LLog_Warning(fmt, ...) NSLog(fmt)
 #define LLog_Warning_Event(event, fmt , ...) NSLog(fmt)
 #define LLog_Error(fmt, ...) NSLog(fmt)
 #define LLog_Error_Event(event, fmt , ...) NSLog(fmt)
#endif
```

这样你就解决了全部的报错情况，`LLog`宏会在DEBUG环境时调用`LLDebugTool`的方法，而在`Release`环境时调用`NSLog`的方法。

#### 源文件

稍后更新。

## 最后，如果你发现这篇文章不能解决你的问题，请打开一个issue。