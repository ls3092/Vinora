# Vinora 工程规则

## 项目定位
Vinora 是在 HarmonyOS PC / 2in1 上运行 Windows 应用的兼容层，
fork 自 WineHua，GPLv3 开源。仅做 PC 端，不做手机端与平板端，
任何设计不得引入移动端形态、触控映射或串流功能。

## 架构硬约束
- 图形路径唯一：DXVK/vkd3d-proton 编译为 ARM64 原生库，
  经 XComponent 获取 OHNativeWindow，再经 VK_OHOS_surface
  创建 VkSurfaceKHR；禁止回退 VirGL/Venus 转发路径。
- 指令翻译：box64 单层翻译运行 x86_64 Linux 版 Wine；
  Steam 采用 Linux 版客户端 + SteamCMD 分工：
  分发与更新走 SteamCMD，完整客户端只负责入库校验与启动。
- 输入：键鼠注入以 WM_POINTER 为主，
  对只认合成鼠标消息的老程序做 WM_MOUSEMOVE 双路兜底；
  手柄走 Game Controller Kit，必须先注册设备上下线监听，
  再注册轴事件与按键事件监听。
- 音频：Wine winealsa/winepulse 后端桥接 OHAudio，
  默认走系统音频会话，设置页提供设备选择。
- 网络加速：ArkTS 原生重写本地反代实现，
  自签证书导入 Wine 注册表存储，禁止触碰系统 CA。
- UI 不直接调用 Wine，全部通过 Broker 的 IPC 接口；
  Broker 是唯一有权拉起/杀掉 Wine 进程的模块。

## 代码规范
- ArkTS 严格类型，禁止 any；状态管理使用 V2 版本注解。
- 导入使用标准 @kit 形式。
- UI 获取上下文使用 getUIContext().getHostContext()，
  返回值须判空并 as Context 断言；禁止使用已废弃的 getContext。
- Native 代码沿用 WineHua 既有命名规范，新增文件带模块头注释。

## 兼容性边界（写入产品声明，不得弱化）
- 带内核级反作弊（EAC、BattlEye、RICOCHET、Vanguard）的
  多人游戏标注不兼容；不做任何环境伪装。
- 性能目标：轻量独立游戏与 2015 年前后的老 3A，
  低画质 30 帧为验收线；不承诺新 3A。
- 仅支持 HarmonyOS PC / 2in1。
