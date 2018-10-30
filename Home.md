Welcome to the OkDeepLink wiki!
Android 组件化 —— 路由设计最佳实践
https://www.jianshu.com/p/8a3eeeaf01e8
对比目前的开源路由：ActivityRouter、天猫统跳协议、ARouter、DeepLinkDispath、OkDeepLink

选择适合自己最重要！具体项目具体分析。

如果你的项目中没有引入RxJava,那么ARouter接入成本低，首选。

如果引入了RxJava，可以考虑OkDeepLink.

网络请求框架Retrofit很好的兼容RxJava,OkDeepLink借鉴了Retrofit接口处理设计，OkDeepLink对跳转之后的回退会返回一个Observable 对象，可以无缝接入RxJava.