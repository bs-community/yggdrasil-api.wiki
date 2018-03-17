反正也就那么几个错误，懒得写了。

总之请检查这么几项：

## ☑️ 启动器是否配置正确

如果配置正确了，你应该可以：

- 使用皮肤站的邮箱和密码登录
- 正常启动游戏

## ☑️ 游戏本体是否正确加载 authlib-injector

首先请你打开你的启动器的【查看日志 / 显示日志】选项后再启动游戏（`.minecraft/logs/latest.log` 中是不会有这部分的日志的，还请注意）。

![Snipaste_2018-02-21_23-09-00.png](https://i.loli.net/2018/02/21/5a8d8ba9eb94e.png)

如果你在日志中看到类似这样的字样的话：

```
[authlib-injector] transform [https://sessionserver.mojang.com/session/minecraft/profile/] to [http://skin.test/api/yggdrasil/sessionserver/session/minecraft/profile/]
[authlib-injector] transform [https://sessionserver.mojang.com/session/minecraft/join] to [http://skin.test/api/yggdrasil/sessionserver/session/minecraft/join]
[authlib-injector] transform [https://sessionserver.mojang.com/session/minecraft/hasJoined] to [http://skin.test/api/yggdrasil/sessionserver/session/minecraft/hasJoined]
```

就说明你已经正确加载了。如果没有，就说明你哪个步骤出错了。

这时候你应该可以：

- 进入单人游戏，可以看到自己在皮肤站所设置的皮肤正确加载

## ☑️ 服务端是否配置正确

同上，如果服务端正确加载了 authlib-injector 的话，你应该可以在控制台看到如下输出：

```
[22:56:36] [main/INFO]: [STDERR]: [authlib-injector] transform [https://sessionserver.mojang.com/session/minecraft/profile/] to [http://skin.test/api/yggdrasil/sessionserver/session/minecraft/profile/]
[22:56:36] [main/INFO]: [STDERR]: [authlib-injector] transform [https://sessionserver.mojang.com/session/minecraft/join] to [http://skin.test/api/yggdrasil/sessionserver/session/minecraft/join]
[22:56:36] [main/INFO]: [STDERR]: [authlib-injector] transform [https://sessionserver.mojang.com/session/minecraft/hasJoined] to [http://skin.test/api/yggdrasil/sessionserver/session/minecraft/hasJoined]
```

如果没有，就说明……以下略。

这时候你应该可以：

- 进入服务器，看到自己和别人的皮肤正确加载

## 🙃 常见问题

### 1. 皮肤无法加载

请检查皮肤站后台「插件配置」中皮肤域名白名单是否正确。

请检查材质数字签名是否正确（插件配置中的密钥对配置）。

请检查你的皮肤站服务器或 CDN 是否屏蔽了对材质图片的请求。

一般情况下，客户端日志中也会有相应的报错，请查阅以寻找可能的原因。

注意，此方法不支持【高清皮肤 / 披风】，如确实有需要，请使用 CSL 等皮肤 Mod。

### 2. 无法进入服务器

一般来说这说明你游戏客户端或者服务端出现了问题。

如果你实在不晓得为什么会这样，可以加入 QQ 群 573741451 讨论。