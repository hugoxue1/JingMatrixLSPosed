# MIGRATION — CkbSmartN 定制向 Vector(LSPosed A17) 基座迁移方案（1130 立项）

> **目标**：以 JingMatrix/Vector（最新 LSPosed 复活版，Android 8.1–17 Beta）为基座，
> 移植 CkbSmartN 定制中的 **sshook system_server 服务族伪装**（§八b 双层分工定稿），
> 支持 A15/16/17。**vcomp 抓包引擎不动**（独立在役，见 §分工）。

---

## 一、双层分工（ authority = 114_改机系统全链路架构文档 §八b）

| 层 | 承载 | 本仓角色 |
|---|---|---|
| 系统服务伪装 | **LSPosed(Vector)+sshook**（AMS/PMS/Connectivity/CellInfo/BT/a11y/SSAID） | **本仓 = Vector 基座 + port sshook** |
| 进程注入（抓包+残余钩） | vcomp 引擎（000/036 v2.1，独立在役） | 不进本仓（frida_gum_build/WhatsAppPoker 各自管辖） |
| DRM/文件指纹 | CkbDrmHook / IO_Redirect KPM（独立模块） | 不进本仓 |

## 二、迁移范围清单（对照 CkbSmartN 组件地图）

| 组件 | 处置 | 说明 |
|---|---|---|
| **sshook/**（34 文件：AMS/BT/CellInfo/Connectivity/PMS/a11y handlers） | ✅ **移植**（本仓核心工作） | 依赖：SSHookJniBridge/HookAtBridge/BaseHookHelper（CkbXCommonLib）需随迁或适配 Vector 的 LSPlant API |
| modify/ 每App钩族（BuildFields/MediaDRM/MediaStore/CellLocation/Properties…） | ❌ **退役** | 覆盖项由系统层承接（§八b 承接矩阵）；Build 保真机=设计语义 |
| LSPlant 定制（trampoline .bss 拟态/execmem two-step） | 🟡 **评估移植** | Vector 用 JingMatrix/LSPlant fork——先实测 Vector 的 LSPlant 是否已含等价反检测；缺则把定制补丁重放到 JingMatrix/LSPlant fork |
| vcomp 引擎装载链（smartLoader/magisk_loader：ZTD-2/E4/companion/白名单门控） | 🔴 **关键依赖——随 vcomp 保留在原架构** | 引擎装载与 Vector 的 Zygisk 入口共存方案待设计（两模块协同 or 引擎装载迁入） |
| hideFeature / smartCore / smartServices / smartDaemon / xdl | 🟡 按需评估 | Vector 自带 daemon/services 体系；CkbSmartN 特有部分逐个判定 |

## 三、本仓已完成的基座搭建（1130）

- ✅ Vector 完整代码克隆（3120 提交基座，A8.1–17 Beta）
- ✅ git 拓扑：`origin`=hugoxue1/CustomLsposed（推送目标）/ `JingMatrix`=上游（拉更新）
- ✅ 关键子模块就位（external/lsplant→JingMatrix/LSPlant、dobby、fmt、xz-embedded）
- ✅ 结构测绘：zygisk/module.cpp（system_server 注入点）/ ParasiticManagerSystemHooker（寄生管理器）/ services/daemon-service（IPC 体系）

## 四、迁移步骤（按序）

| 步 | 内容 | 产出 |
|---|---|---|
| 1 | Vector 空载构建验证（gradle 构建通过+Zygisk 模块可刷） | 构建产物 |
| 2 | sshook 34 文件移植 + 依赖适配（CkbXCommonLib 钩框架→Vector LSPlant API） | system_server 钩族在 Vector 内编译通过 |
| 3 | A15/16/17 框架内部适配（AMS/PMS/Connectivity 内部结构每版变——真机实测驱动） | 各目标 Android 版本钩子生效 |
| 4 | 四关验证（构建/Momo-Hunter 基线/七项核验+35 断言/实弹） | 全绿 |
| 5 | 与 vcomp 引擎装载共存方案定稿（两模块协同） | 完整闭环 |

## 五、已知风险

1. Vector 用 JingMatrix/LSPlant fork（非 CkbSmartN 的 231 定制 fork）——反检测定制（trampoline 拟态/execmem bypass）需评估是否已在 JingMatrix fork 中，缺则重放
2. sshook 钩的框架内部结构（AMS/PMS/Connectivity）在 A15/16/17 各有变化——逐版本适配
3. Vector 与 vcomp 的 Zygisk 共存（同进程两套注入体系）需协同验证
