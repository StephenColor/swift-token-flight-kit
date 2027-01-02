![TokenFlightKit](assets/banner.svg)

# TokenFlightKit

**iOS 单飞 Token 刷新引擎。** 一个 actor 同时持有凭证、刷新调用和钥匙串，因此 100 个请求
同时撞上 `401` 时只会发起 **1 次**刷新，随后全部自动重放。

纯 Swift · iOS 15+ · 零第三方依赖 · 零 SwiftUI · Swift 6 严格并发零警告

**[English](README.md) · [中文](README_ZH.md)**

---

## 它消灭的那个 bug

```swift
if response.statusCode == 401 { try await refreshToken() }
```

首页 8 个并发请求同时失败，8 个都去刷新，服务端每次刷新都轮换 refresh token，其中 7 个
返回 `invalid_grant`——用户被莫名登出。

| 场景 | TokenFlightKit |
|---|---|
| 100 个请求在 50 ms 内同时拿到 `401` | 1 次刷新调用，100 个请求全部重放成功 |
| `401` 在刷新完成之后才到 | 直接复用已刷新的 token，不再发第二次 |
| 刚签发的新 token 又被拒绝 | 抛 `refreshRejected` 并只触发一次登出回调，不进刷新风暴 |
| 刷新进行中用户登出 | 迟到的 token 被丢弃，存储再清一次 |
| 发起刷新的调用方被取消 | 刷新对其它等待者继续有效 |
| 刷新失败 | 所有等待者同时拿到同一个错误，登出回调只触发一次 |

![401 风暴前后对比](assets/01-storm.png)

## 四大模块

**`TokenFlightCoordinator`** —— actor，持有缓存 token、唯一在途刷新和凭证存储。过期驱动的
刷新走同一条单飞路径，冷启动 token 已过期时也不会并发刷新。

**`NetworkClient`** —— 异步拦截器链（带每次尝试的 `RequestContext`）、幂等去重（在途的相同
`GET` 合并成一次传输）、`401` → 刷新 → 重放、指数退避 + Full Jitter，并遵守 `Retry-After`
的两种写法。

![请求管线](assets/05-pipeline.png)

**SPKI 钉公钥** —— `base64(SHA-256(subjectPublicKeyInfo))`，同一把钥匙重新签发证书不会锁死
App。DER 解析与 SHA-256 都在套件内实现（约 90 + 120 行），与 OpenSSL 结果和 FIPS 向量逐字节
对齐，因此依赖仍然只有 Foundation / Security / os。

![SPKI 钉公钥](assets/04-pinning.png)

**`KeychainCredentialStore`** —— 一条 generic-password 记录，上面是 `CredentialStore`、
下面是 `KeychainEngine` 两层协议，另附 `InMemoryCredentialStore` 供测试与预览。

## 快速接入

```swift
import TokenFlightKit

let coordinator = TokenFlightCoordinator(
    store: KeychainCredentialStore(service: "com.example.app.credentials"),
    refresher: HTTPTokenRefresher.oauth(
        tokenURL: URL(string: "https://api.example.com/oauth/token")!,
        transport: transport
    )
)

let client = NetworkClient(
    transport: transport,
    coordinator: coordinator,
    requestInterceptors: [BearerAuthInterceptor(coordinator: coordinator)]
)
```

## 带 Extension 的 App——多进程边界

“单飞”保证是**按进程**的：共享 Keychain access group 共享的是存储项而不是刷新航班，App、Widget、Notification Service Extension 各自建协调器时，都可能各自刷新、把 refresh token 叠着轮换。TokenFlightKit 1.1.0 提供可选的跨进程协调：App Group 容器里覆盖整个刷新周期的 `flock`（绝不 unlink，持锁进程死亡由内核释放）、与 token 写在同一条 Keychain 记录里的 `generation`（登出墓石拒绝迟到写入）、提交后的 Darwin 通知与下次使用前重读，以及永不登出的 `.appExtension` 角色（只上报并请主 App 刷新）。客户端解决不了的是：服务端已轮换但响应丢失或进程被杀——只有服务端幂等键或短轮换宽限窗才能堵上。

## 已在真实 Apple 工具链上验证

套件自带测试，并在 Codemagic 的 `mac_mini_m2` Mac 上用 `xcodebuild test` 配合
`-strict-concurrency=complete -warnings-as-errors` 构建。最近一次实测（build
`6b2b2e0129d47bc295eb296e`，commit `60c9ffc`）在 Xcode 27.2 的 iOS 模拟器上执行
**127 项测试，1 项跳过，0 失败、0 条 Swift 警告 / 错误**。跳过的是需要钥匙串权限的模拟器钥匙串往返
用例（Runner 不授予该权限）。100 并发 `401` 风暴跑在真实 `URLSession`（`URLProtocol` 桩）上，覆盖取消
竞争与 1.1.0 的跨进程协调，并用 `XCTMetric` 记录管线、去重与刷新扇出的实测数据：

![XCTMetric 实测](assets/03-benchmarks.png)

## 环境要求

* iOS 15.0+ / Swift 5.9+ / Xcode 15 以上
* 零第三方依赖（Foundation、Security、os）
* 不含 SwiftUI，与视图层无关

## 已验证测试与已修 Bug 日志

- **测试套件 —— 127 项测试：通过 126、跳过 1、失败 0。** Codemagic `mac_mini_m2`、Xcode 27.2、iOS 模拟器、build `6b2b2e0129d47bc295eb296e`（commit `60c9ffc`）、严格并发 + 警告即错误 —— 0 条 Swift 警告。跳过的 1 项是模拟器钥匙串往返测试，需要 CI runner 未授予的钥匙串权限。
- **测试全绿之后才抓出并修掉的真 Bug：7 个** —— 并发 · 重试 · 打包。
- **Bug 日志摘录（据审计记录译出）：**

> RetryPolicy 没有钳制负的 maxDelay；被取消的调用方在 0.2 秒的预算下阻塞了 2.02 秒；ensureLoaded() 在存储读取返回之前就标记成功；Package.swift 里的 .unsafeFlags 让所有依赖方构建失败。

以上数字与公开的 [2026 归档站](https://stephencolor.github.io/ios-flutter-2026-archive/) 一致：十款 Swift/UIKit 套件合计 2,133 项测试、45 个真 Bug（2026 年 12 月审计）。

## 已知局限 / 不在范围内

- **本仓库是展示页，不是商品本身。** 这里只有 README、授权、架构图与截图；完整 Swift 包源码（26 个库文件）、127 项 XCTest 套件（12 个测试文件）与 `Examples/TokenFlightDemo` 都在付费压缩包里。本仓没有任何 `.swift` 文件。
- **技术栈与要求：** iOS 15.0+，Swift 5.9+，Xcode 15+；仅 Foundation、Security 与 `os` —— 零第三方依赖、零 SwiftUI（与视图层无关）。
- **单飞保证默认按进程生效。** 共享 Keychain access group 共享的是存储项，而不是正在进行的刷新请求；App 与 Extension 需要显式开启 `crossProcess` 协调（App Group 里的 `flock`、generation 记录、Darwin 通知）。
- **有些缺口只有服务端能补：** 如果服务端已经轮换了 refresh token，而响应丢失或进程在提交前被杀，任何客户端锁都救不回来 —— 需要服务端幂等键或一段短轮换宽限期。
- **不是 OAuth 登录界面，也不是认证服务器：** token 端点、SPKI pinning 用的证书指纹与 `onSessionExpire` 钩子都由你提供。演示 App 在 CI 中构建、安装并在 iOS 模拟器上启动。

## 购买前须知（FAQ）

**压缩包里有什么？买之前能先试用吗？**
Gumroad 压缩包里是 Swift 包源码（26 个库文件）、127 项 XCTest 套件（12 个测试文件）、`Examples/TokenFlightDemo`（8 个 Swift 源文件，自带 Xcode 工程）、中英文 README、`CHANGELOG.md` 与商业授权。本仓库展示的是 README、架构图与截图 —— 没有源码。

**拿到的是什么授权？能用在客户项目里吗？**
商业授权，一次买断：可用于不限数量的自有、运营或作为客户外包项目交付的 App，可修改、可闭源发布；不得转售或再分发源码。完整条款见 `LICENSE-COMMERCIAL.md`。

**退款、支付方式和全家桶怎么算？**
30 天退款保证 —— 回复 Gumroad 收据即可退款。Gumroad 结账目前仅支持银行卡付款，结账页不提供 PayPal。也可以看 [Swift/UIKit 10-in-1 全家桶](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit-bundle)：十款一起 **$19.90**（单买合计 $29.00，立省 $9.10 / 31% · 2,133 项测试：2,130 通过、3 跳过、0 失败、0 警告 · 30 天退款）。

## 授权与购买

商业授权，一次买断：**$2.90** 在
[Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit)，或 **$15** 在
[Codester](https://www.codester.com/items/78753/)。

完整源码、测试与文档在交付包内，条款见 `LICENSE-COMMERCIAL.md`。非开源，禁止再分发源码。

## 同系列套件

十款 UIKit 套件同一套规则：纯 Swift、不用 SwiftUI、零第三方依赖，每个数字都由 Codemagic `mac_mini_m2` 上的 `XCTMetric` 实测；Gumroad 各 `$2.90`，前三款另有 Codester `$15`：

| 套件 | 是什么 | 购买 |
| --- | --- | --- |
| **AsyncFeedKit** | 后台 CoreText 排版、ImageIO 降采样与单飞解码池，让信息流不卡顿。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) · [Codester](https://www.codester.com/items/78752/) |
| **TokenFlightKit**（本套件） | 一个 actor 掌管 token、刷新航班与钥匙串，一百个并发 `401` 只换一次 token。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) · [Codester](https://www.codester.com/items/78753/) |
| **StreamTextKit** | 面向逐 token AI 文本的 TextKit 2 增量排版：一个块重解析、一次写进文本存储。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) · [Codester](https://www.codester.com/items/79097/) |
| **SyncQueueKit** | 离线优先的 iOS REST 写入队列：WAL 持久化、幂等重放、合并、退避与 409 冲突处理。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) |
| **VoiceSessionKit** | iOS 实时语音会话引擎：会话状态机、打断策略、零分配 PCM 环形缓冲、vDSP 频谱、能量 VAD 与 UIKit 控件。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) |
| **ResumableUploadKit** | 经得起断网与 App 被杀的大文件断点续传：actor 协调器拒绝陈旧结果、流式分片 SHA-256/MD5/CRC-32、自适应分片、双槽位防崩溃清单与 UIKit 进度中心。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) |
| **SheetPhysicsKit** | 物理驱动的底部弹窗：闭式解弹簧、带精确反解的橡皮筋、UIScrollView 同款投影与 `snapBias`、带 generation 令牌的状态机、嵌套滚动仲裁器、键盘 + intrinsic 档位、Reduce Motion / VoiceOver 与纯 UIKit 转场层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) |
| **AgendaGridKit** | 扛得住夏令时、重叠与真实拖拽的日历时间轴：显式 Calendar 时间轴（23 h / 25 h 日）、带列宽扩展的重叠簇、带 `+N more` 的全天横幅、O(log N + K) 区间索引、吸附策略、generation 令牌异步提交 + 撤销/重做、可回收的可访问 UIKit 层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) |
| **TileCropKit** | 大图分片：EXIF 感知金字塔 + 缩放滞回、旋转视口 SAT 分片选择、带字节上限 LRU 与 generation 令牌的 actor 解码池、闭式内接裁剪几何、拖动合并撤销、分条带 PNG/JPEG/HEIC 导出与纯 UIKit 裁剪层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) |
| **BiometricLockKit** | 像系统那样锁住 App：Face ID / Touch ID 与录入变更检测、加盐 150,000 轮 PBKDF2 PIN 与常数时间比对、无视改时钟的退避限制器、generation 令牌锁状态、切后台隐私遮罩与可访问的纯 UIKit 锁屏（200 项测试、0 警告）。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) |

> **想要全部 10 款？** 直接入手 **[Swift/UIKit 10-in-1 全家桶 — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit-bundle)**（单买合计 $29.00，立省 $9.10 / 31% · 2,133 项测试、0 失败、0 警告 · 30 天退款）。
