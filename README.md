# Utopia · Digital City 多设备工作台

Utopia 通过 Web 与 Android 控制端驱动运行节点，让用户从同一座数字城市访问任务、服务和设备。它是 Digital City 的产品参考实现，也是 Celestial 后继工作的冻结基线。

Utopia connects Web and Android control surfaces to real runtime nodes through a platform-neutral protocol. It remains a reference implementation for later projects.

## 设备连接与服务

Windows 主机运行服务，浏览器和 Android 通过配对加入。项目记录了单主机与 Android 实机配对、五项服务的 Capability Bridge，以及两台 Windows worker 和一个 Android 控制端的三端路由验收。每项结论对应各自的设备与测试范围。

## 从哪里开始

Windows 用户可从仓库根目录打开 `Utopia.cmd`。启动器在缺少运行时或依赖时进行准备，随后按输出地址打开 Web，在 Pairing 页生成临时二维码或短码。仅在受信任的局域网使用，永久令牌和本地配置应留在主机。

- [中文运行手册](https://github.com/zhiheng-zhang-Mera/utopia/blob/main/docs/zh-CN/RUNBOOK_ALIEN_WINDOWS.md)
- [English host runbook](https://github.com/zhiheng-zhang-Mera/utopia/blob/main/docs/en/RUNBOOK_ALIEN_WINDOWS.md)
- [Android 实机指南](https://github.com/zhiheng-zhang-Mera/utopia/blob/main/docs/zh-CN/RUNBOOK_ANDROID_REAL_DEVICE.md)
- [三设备演示](https://github.com/zhiheng-zhang-Mera/utopia/blob/main/docs/zh-CN/DEMO_THREE_END_MESH.md)
- [验收记录](https://github.com/zhiheng-zhang-Mera/utopia/tree/main/evidence/zh-CN)
- [PROJECT_LINKAGE.json](https://github.com/zhiheng-zhang-Mera/utopia/blob/main/PROJECT_LINKAGE.json)

- [完整技术说明与操作细节（固定版本）](https://github.com/zhiheng-zhang-Mera/utopia/blob/944f47dd6c7e18b3388b6d769dbbb6dddbe74f00/README.md)

[项目主页](https://github.com/zhiheng-zhang-Mera/utopia)
