## features

* Router 路由保留装饰器路由，移除默认路由，降低路由的理解
* Aspect 简化，仅保留 around，使用 @Around 进行装饰
* Router 代码重构，只负责 URL 处理及匹配
* Loader 优化，不再强制文件命名
* Result 加上范型，供返回使用

目前 deno 版基本实现 [uma-deno](https://github.com/Umajs/umajs-deno)