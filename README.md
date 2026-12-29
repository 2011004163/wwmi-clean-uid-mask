# WWMI Clean UID Mask（鸣潮右下角特征码纯净隐藏补丁）

一个面向 **Wuthering Waves（鸣潮）PC DX11 + WWMI / XXMI** 的轻量像素着色器补丁：只精准隐藏屏幕右下角常驻特征码（UID），**自适应多分辨率，不误伤任何其他界面文字，不留描边/阴影残影，默认零额外性能开销**。

A lightweight pixel shader fix for **Wuthering Waves (PC DX11 + WWMI / XXMI)** that cleanly hides **only** the permanent bottom-right UID — resolution-scaled, zero collateral damage to other UI text, no leftover outline/shadow ghosts, and zero extra runtime overhead by default.

---

## 核心效果（Features）

- **只遮右下角特征码，零误伤其他字体**：严格限定在屏幕最右下角极小矩形内，不影响聊天栏、技能按键（`E / Q / R`）、剧情字幕、背包、地图、设置与菜单中的任何文字。
- **彻底清净，不留黑影/半字**：在目标矩形内对同一 UI 文本着色器直接执行 `discard`，同步清除白色字形、抗锯齿边缘、黑色描边与投影，避免“颜色阈值只切白字、留下灰黑阴影”的残留问题。
- **按 UI 高度自动等比缩放，兼容分辨率切换**：无需写死像素宽度，支持 720p / 1080p / 2K / 4K / 16:10 / 超宽屏自动缩放（横屏按高度驱动，超宽屏下不会无意义拉宽裁剪区）。
- **默认单文件、零额外运行时开销**：默认方案仅替换 `ShaderFixes\3352056f9c060c53-ps_replace.txt` 一个文件，不挂 `.ini` 命令列表，不占用任何 `IniParams` 槽位，保持 `hunting = 0` 正常运行。
- **附带可选 `F10` 热调版（`optional-hot-tune/`）**：为日语更长前缀、10 位宽数字、特殊窗口/DLSS 场景提供预留的 `IniParams[213]`（带 `post` 原值恢复、不污染其他 MOD）热调方案。

---

## 相比常见旧版 HideUID 的改进（Improvements）

旧版社区常见的 `3352056f9c060c53-ps_replace.txt` 通常存在两类痛点：**4K 下切不完** + **顺手误伤其他 UI 字体**。本版本保留原生着色器前 159 行（零改动采样、sRGB/HDR 色调映射与 alpha 管线），完全重写末尾裁剪逻辑：

| 对比维度 | 常见旧版 HideUID | 本版（WWMI Clean UID Mask） |
|---|---|---|
| **4K 右下角宽度** | 写死固定像素 `cb0[135].x - 320.0`（按 1080p 写），在 4K 下（实测简体 `特征码` 最左距右缘 406 px）会从 **「码」字中间劈开**，残留“特征”两字 | 改为按渲染高度等比缩放 `ceil((extent.y * box2160) / 2160.0)`，4K 下精确覆盖 **432 × 44 px**（左留 26 px 余量、顶留 9 px 余量），完整隐藏 |
| **垂直高度占用** | `v4.y > cb0[135].y * 0.97`（4K 下高达 **65 px**），容易靠近底部提示与按钮 | 收紧至 **44 px**（比旧版缩减 21 px），距上方 `E / Q / R` 图标底边（约 100 px）留足 **56 px** 安全空隙 |
| **其他区域误伤** | 附带 4 条额外全屏/颜色裁切（左半屏底 3% 无条件切、左中上矩形按 `o0.r > 0.999` / `0.792..0.793` 切、左下 10% 按 `0.909..0.910` 切），容易把普通菜单、聊天、字幕文字一并切没，且在 HDR 下颜色阈值失效 | **全部移除**，仅保留右下角单条四边封闭裁切，其他区域字体 100% 原样显示 |
| **越界保护** | 仅检查单侧不等式 | 四边封闭 `all(extent > 0.0) && all(d >= 0.0) && all(d < box)`，防止异常坐标或越界扩散 |
| **超宽屏表现** | 固定像素或按宽缩放，容易过窄或过宽 | 按高度 `extent.y` 缩放，21:9 / 32:9 下裁剪宽度不盲目膨胀 |
| **扩展性** | 改参数只能改 HLSL 重启 | 预留编译期开关 `#define UID_USE_RT 0`（默认关闭零开销）；启用后可配合 `UIDMask.ini`（`IniParams[213]` + 后置原值恢复）实现 `F10` 热调宽高与 RT 尺寸接管 |

---

## 各分辨率覆盖范围（Resolution Scaling）

默认基准参数为 4K 高度下的 `box2160 = float2(432.0, 44.0)`，按 `ceil((H * box2160) / 2160.0)` 在 DX11 半像素中心（`SV_Position`）下精确覆盖（已验证高度 `1..16384` FP32 无舍入漂移）：

| 分辨率 | 比例 | 遮挡范围（宽 × 高） | 右下角起始坐标 `(x, y)` |
|---|---:|---:|---:|
| `1280 × 720` | 16:9 | `144 × 15 px` | `(1136, 705)` |
| `1920 × 1080` | 16:9 | `216 × 22 px` | `(1704, 1058)` |
| `1920 × 1200` | 16:10 | `240 × 25 px` | `(1680, 1175)` |
| `2560 × 1440` | 16:9 | `288 × 30 px` | `(2272, 1410)` |
| `2560 × 1600` | 16:10 | `320 × 33 px` | `(2240, 1567)` |
| `3440 × 1440` | 21:9 | `288 × 30 px` | `(3152, 1410)` |
| **`3840 × 2160`** | **16:9（4K）** | **`432 × 44 px`** | **`(3408, 2116)`** |
| `5120 × 2160` | 21:9（5K2K） | `432 × 44 px` | `(4688, 2116)` |

---

## 安装与使用（Installation）

### 方案 A：默认极简版（推荐，零额外开销）
1. 确认游戏通过 **XXMI / WWMI** 以 **DX11** 启动（如启动参数含 `-dx11`；DX12 模式不支持 WWMI/3DMigoto）。
2. 将本仓库的 `ShaderFixes/3352056f9c060c53-ps_replace.txt` 复制到你的 `WWMI/ShaderFixes/` 目录（如有同名旧文件先自行备份到外部目录，并确认无同 Hash 的旧 `.bin` 文件）。
3. **完整退出并重新启动游戏**即可生效。

> **为什么按 `F10` 不生效？**
> `d3dx.ini` 默认配置 `hunting = 0`。在 XXMI 1.4.6 中，`hunting = 0` 时按 `F10` 只会触发 `reload_config`（重载 `.ini`），不会注册 `reload_fixes`（不会重编译 `ShaderFixes` 中的着色器）。因此修改或替换 `.txt` 后必须**重启一次游戏**；无需为了本补丁去改 `hunting` 配置。

### 方案 B：可选 `F10` 热调版（日语 / 特殊比例 / 自定义边距）
如果你需要更宽的遮挡框（例如日语 `ユーザーID：`、10 位宽数字），或在开启 DLSS/特殊窗口时希望强制改用当前 RenderTarget 尺寸（`rt_width / rt_height`）并支持游戏内按 `F10` 热调：

1. 将 `optional-hot-tune/ShaderFixes/3352056f9c060c53-ps_replace.txt`（已开启 `#define UID_USE_RT 1`）复制到 `WWMI/ShaderFixes/`。
2. 将 `optional-hot-tune/Mods/UIDMask/UIDMask.ini` 复制到 `WWMI/Mods/UIDMask/`。
3. **重启游戏一次**以加载新着色器。
4. 之后只需修改 `UIDMask.ini` 中的 `z213`（4K 基准宽度）与 `w213`（4K 基准高度），例如改宽到 `480` / `48`，保存后在游戏中按 `F10` 即可实时生效。

`UIDMask.ini` 使用 `IniParams[213]` 并在 `post` 阶段恢复原值，避免污染其他 MOD。

---

## 适配环境与已知边界（Compatibility & Notes）

- **已验证环境**：Windows DX11、XXMI 1.4.6、WWMI 1.2.2、`d3dcompiler_47.dll`（`ps_5_0 /O3`）双分支编译零报错零警告；4K 实机验收通过。
- **游戏版本依赖**：`3352056f9c060c53` 是当前游戏版本 UI 文字像素着色器的 Hash。若《鸣潮》后续大版本更新改变了该着色器字节码，Hash 可能变化，届时需重新定位更新。
- **刻意不遮挡的范围**：为彻底杜绝误伤普通界面文字，本补丁**不会**隐藏按 `ESC` 打开终端菜单时左侧名片里的 UID 或其他页面非右下角文字。
- **超宽屏安全区说明**：若游戏在 21:9 / 32:9 下将 HUD 锁定在居中的 16:9 安全区内而非贴紧物理右边缘，纯贴边公式会无法覆盖该安全区内的 UID，需结合具体偏移定制。

---

## 致谢与免责声明（Credits & Disclaimer）

- **Credits / 致谢**：Inspired by and based on the UI shader hash (`3352056f9c060c53`) and `cb0[135].xy` coordinate reference found in **Febby315**'s Hide mod. All clipping rules and multi-resolution / hot-tune logic in this repository have been completely rewritten from scratch to fix 4K truncation and eliminate collateral damage to other UI text.
- **Disclaimer / 免责声明**：本项目仅为基于 3DMigoto / WWMI 的第三方客户端视觉遮挡补丁（用于防 OLED 烧屏与截图净化），与库洛游戏（Kuro Games）无任何关联。着色器主体前 159 行为 3DMigoto 对游戏运行时着色器的反编译输出，本仓库仅对末尾自定义裁剪补丁、可选 `.ini` 与文档负责。
