本插件只是基于 Blessing Skin 皮肤站原有的用户系统，完整实现了一套符合 Yggdrasil API 规范的 API（这一套规范就是 Mojang 官方用于 Minecraft 正版登录鉴权的 API），而我们必须使用 [authlib-injector](https://github.com/to2mbn/authlib-injector) 这个程序，以在运行时将游戏内的【Mojang 正版登录的 API 地址】替换成【皮肤站提供的 Yggdrasil API 地址】，从而实现外置登录系统。

## ☑️ 下载 authlib-injector

你可以直接在 [这里](https://ci.to2mbn.org/job/authlib-injector/) 下载已经构建好的 Jar 文件，或者参照文档自己编译（如果你会的话）。

## ☑️ 正确加载 authlib-injector

需要注意的是，authlib-injector 是通过 JVM 的 `-javaagent` 参数来实现运行时字节码替换的，所以你必须保证：

- 启动器
- Minecraft 游戏本体
- Minecraft 服务端（必须 `online-mode=true`）

**三者均加载了 authlib-injector 且使用相同的配置。**

否则你会出现：

- 无法登录
- 不显示皮肤或显示错乱
- 无法进入服务器

等情况，敬请知悉。

## ☑️ 修改启动器正版登录使用的 Yggdrasil API 地址

目前支持直接自定义 Yggdrasil API 认证地址的启动器，据我所知有：

- [MCCL](http://www.mcbbs.net/thread-627838-1-1.html)
- [PML 像素启动器](https://pml.timewk.cn/)
- 遥遥无期的 HMCL3

这些启动器可以直接在配置项中指定登录鉴权时要使用的 Yggdrasil API 地址，如果你知道其他更多支持此功能的启动器，可以开个 issue 叫我添加进这个列表中。

如果你使用 HMCL 这类使用 Java 编写的启动器的话，你也可以下载其 `.jar` 版本并带上 `-javaagent` 参数启动之来实现对启动器 Yggdrasil API 认证地址的自定义。下面以 HMCL v2.7.9.55 作为示例：

在命令行界面运行如下语句（保证你的 Java 在 `PATH` 环境变量里），或者将其修改后保存为 `.bat` 文件双击运行：

```
java -javaagent:{path/to/authlib-injector.jar}={api-root} -jar {path/to/hmcl.jar}
```

> 其中 `{path/to/authlib-injector.jar}` 修改为 `authlib-injector.jar` 的所在位置（相对或绝对路径），`{api-root}` 修改为 `你的皮肤站地址/api/yggdrasil`，`{path/to/hmcl.jar}` 修改为 HMCL 启动器 Jar 文件的所在路径。

例如：

```
java -javaagent:authlib-injector-1.1.13-c7866c1.jar=http://skin.test/api/yggdrasil -jar HMCL-2.7.9.55.jar
```

![Snipaste_2018-02-21_22-29-08.png](https://i.loli.net/2018/02/21/5a8d834675658.png)

什么，你看不懂？

那可不关我事，用上面那些支持直接修改 API 地址的启动器去吧。

另外，如果你是自己写启动器的选手的话，那么直接把原本正版登录的 `https://authserver.mojang.com` 替换成 `你的皮肤站地址/api/yggdrasil/authserver` 就可以了。

## ☑️ 为游戏本体加载 authlib-injector

除了启动器，我们还必须为 Minecraft 游戏本体加载 authlib-injector。这一步是通过修改 Minecraft 启动时的 JVM 参数来实现的，一般启动器都有提供添加自定义 JVM 参数的功能。

听清楚了吗？【启动器】和【游戏本体】必须全都 hook 了这套登录系统才能正常工作。

下面依旧以 HMCL 为例：

![Snipaste_2018-02-21_22-40-54.png](https://i.loli.net/2018/02/21/5a8d850353f2c.png)

需要注意的是，这里的相对路径是相对于 `.minecraft` 目录的。举个栗子，如果你的 `authlib-injector.jar` 放在 `.minecraft` 目录中，那么这里的 JVM 参数只需要填写 `java -javaagent:authlib-injector.jar={api-root}` 即可。

## ☑️ 为游戏服务端加载 authlib-injector

请参照 [Wiki - 在 Minecraft 服务端使用 authlib-injector](https://github.com/to2mbn/authlib-injector/wiki/%E5%9C%A8Minecraft%E6%9C%8D%E5%8A%A1%E7%AB%AF%E4%BD%BF%E7%94%A8authlib-injector)。

## 🎉 恭喜！

如果命运的齿轮没有出差错，你应该已经可以 **正常登录、正常进入服务器并看到自己的皮肤** 了。

![Snipaste_2018-02-21_22-58-37.png](https://i.loli.net/2018/02/21/5a8d89606b803.png)

如果没有，那很遗憾，请你阅读下一篇文章来排除可能的错误原因。
