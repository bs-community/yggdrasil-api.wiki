本插件只是基于 Blessing Skin 皮肤站原有的用户系统，完整实现了一套符合 Yggdrasil API 规范的 API（这一套规范就是 Mojang 官方用于 Minecraft 正版登录鉴权的 API），而我们必须使用 [authlib-injector](https://github.com/to2mbn/authlib-injector) 这个程序，以在运行时将游戏内的【Mojang 正版登录的 API 地址】替换成【皮肤站提供的 Yggdrasil API 地址】，从而实现外置登录系统。

## ☑️ 配置启动器

目前已知的直接支持 authlib-injector 的启动器有：

- **[推荐]** [HMCL3](http://www.mcbbs.net/thread-142335-1-1.html) 👍👍👍
- [已弃坑] [MCCL (ChocolaLauncher)](http://www.mcbbs.net/thread-627838-1-1.html)
- [PML 像素启动器](https://pml.timewk.cn/)

这些启动器可以直接设定登录时使用的 Yggdrasil API 地址。如果你知道其他更多支持此功能的启动器，可以联系我添加到此列表中。

👉 以 HMCL3 为例：

![hmcl3-tutorial](https://i.imgur.com/YC47PWh.png)

👉 以 MCCL 为例：

![mccl-tutorial](https://i.imgur.com/uvRNC6U.png)

## ☑️ 为游戏服务端加载 authlib-injector

请参照 [Wiki - 在 Minecraft 服务端使用 authlib-injector](https://github.com/to2mbn/authlib-injector/wiki/%E5%9C%A8Minecraft%E6%9C%8D%E5%8A%A1%E7%AB%AF%E4%BD%BF%E7%94%A8authlib-injector)。

## ☑️ 正确加载 authlib-injector

需要注意的是，authlib-injector 是通过 JVM 的 `-javaagent` 参数来实现运行时字节码替换的，所以你必须保证：

- 启动器支持使用自定义 Yggdrasil API 进行认证
- Minecraft 游戏本体正确加载了 authlib-injector
  - 如果你使用的是 HMCL3，此项工作已由启动器自动完成
- Minecraft 服务端加载了 authlib-injector（必须 `online-mode=true`）

**以上三者必须使用同一个 Yggdrasil API。**

否则会出现：

- 无法登录
- 不显示皮肤或显示错乱
- 无法进入服务器

等情况，敬请知悉。

## 🎉 恭喜！

如果命运的齿轮没有出差错，你应该已经可以 **正常登录、正常进入服务器并看到自己的皮肤** 了。

![Snipaste_2018-02-21_22-58-37.png](https://i.loli.net/2018/02/21/5a8d89606b803.png)

如果没有，那很遗憾，请参阅 [0x04 常见错误 Troubleshooting](https://github.com/bs-community/yggdrasil-api/wiki/0x04-%E5%B8%B8%E8%A7%81%E9%94%99%E8%AF%AF-Troubleshooting) 来排除可能的错误原因。
