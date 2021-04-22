## features

* Router 路由保留装饰器路由，移除默认路由，降低路由的理解
```js
@Path('/user')
class User extends BaseController {
  @Path()    // url: /user
  index() {}

  @Path('/list')  // url: /user/list
  list() {}
}
```

* Aspect 简化，仅保留 around，使用 @Around 进行装饰
> 移除 before， after, afterReturing, afterThrowing
>
> 依旧提供 middlewareToAround 方法
>
> 框架提供 Middleware 装饰器
```js
const Middleware = middlewareToAround(middleware);
```

* Router 代码重构，只负责 URL 处理及匹配
* Loader 优化，不再强制文件命名
> 只需要特别加载 config 和 plugin
>
> 不强制文件命名，因此路由仅支持 Path 路由，不再支持默认路由
>
> Around、Inject 等装饰器仅支持函数引用
```js
@Around(fn)
@Inject(clazz)
```

* Result 加上范型，供返回使用
* 插件
> 提供外挂方法支持 egg、think 等其它插件;丰富插件市场，提供Redis  MongoDB，MySQL集成插件

* SSR同构解决方案：plugin-react-ssr

目前 deno 版基本实现 [uma-deno](https://github.com/Umajs/umajs-deno)