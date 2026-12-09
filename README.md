# Stellaris AI recorder

录下你自己玩群星时的操作，用来给 stellaris-ai 网络做模仿学习。这个仓库只发布插件，不含源码。

## 录什么

- 你自己发出的命令（研究、建造、舰队移动、外交等）和你选的事件选项
- 每条命令发出时的游戏日期、你的帝国状态和可选目标，都是触发器算出的 0/1 值

不录 AI 或其他玩家的命令，也不录聊天。记录里没有账号、Steam ID 或电脑信息；你在游戏里自己起的名字（比如重命名舰队）可能会出现在命令参数里。

## 自动发送

插件本身只把记录写到本地。从 0.5.0 起，[stellaris-launcher](https://github.com/Yidhar/stellaris-launcher)（0.1.16 及以上）会在一局游戏关闭后，把这局的记录**匿名**发送到 stellarismod.com，用来训练 stellaris-ai 网络：

- 只发送录制文件本身（压缩后），以及它的大小、SHA-256、游戏版本和插件版本
- 不发送站点账号、Steam ID 或机器标识，登录与否都一样
- 记录存在一个不公开的存储桶里，只用于训练
- 游戏还开着时，正在写的那一局不会发送
- 0.5.0 之前的版本（Stellaris 4.5.3 及更早）录下的记录不会发送，一直留在你的电脑上
- 插件随游戏更新后，之前在旧版 4.6 里录的、还没发出去的记录照样发送（需要启动器 0.1.17 及以上）

不想发送：在启动器的设置里关掉「把 stellaris-ai 录制器的录像发给 stellarismod.com」。也可以设置环境变量 `STL_NO_RECORDINGS=1`。关掉以后，记录照样写到本地。

## 使用要求

- Stellaris **4.6.2**（`stellaris.exe` 构建 `0x6B12A621`）。其他版本插件不会启动；4.6.1 请用 [v0.6.0](https://github.com/Yidhar/stellaris-ai-recorder/releases/tag/v0.6.0)，4.6.0 请用 [v0.5.1](https://github.com/Yidhar/stellaris-ai-recorder/releases/tag/v0.5.1)
- 用 [stellaris-launcher](https://github.com/Yidhar/stellaris-launcher) 启动游戏：只有它会加载这类插件

## 安装

1. 从 [Releases](../../releases) 下载 `stellaris-ai-recorder-v*.zip`，解压到一个文件夹
2. 安装并启动：

```bash
stl plugin install <解压出的文件夹>
```

```bash
stl plugin enable stellaris-ai
```

```bash
stl launch
```

进入一局游戏后就开始录制，正常游玩即可。

## 记录在哪

```
文档\Paradox Interactive\Stellaris\plugins\stellaris-ai\recordings\
```

每次启动游戏生成一个 `.jsonl` 文件。整局完整游玩的记录最有用，开局到中期尤其重要。启动器会自动发送（见上文）；关掉了自动发送的话，也可以把文件打包发给联系你的人。

## 关闭录制

把 `plugins\stellaris-ai\config\stellaris_ai.ini` 里的 `record_human=1` 改成 `0`，或者：

```bash
stl plugin disable stellaris-ai
```
