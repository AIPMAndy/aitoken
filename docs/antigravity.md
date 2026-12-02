# Antigravity（反重力）：登录、地区与 Gemini 不可用排障

> 适用：Google Antigravity 桌面智能体的安装登录阶段，以及配套 Gemini 的「国家/地区不可用」。
> 整理日期：2026-12-02。内容是我自己踩坑 + 社区（含其他博主）经验汇总，官方口径以 [Antigravity FAQ](https://antigravity.google/docs/faq) 为准。
> 说明：截图一律不放，因为原文档截图里带别人的 Gmail 地址，公开仓库不合适。步骤按界面文字写，照着点就行。

---

## 能用到哪些模型

Antigravity 里可选：

- **Gemini 3.5 Flash**（Medium / High / Low）：响应最快，日常干活首选
- **Gemini 3.1 Pro**（High）：复杂任务，慢但更稳
- **Claude Opus 4.6 / Claude Sonnet 4.6**（Thinking）：长链路推理
- **GPT-OSS 120B**（Medium）

---

## 先花 3 分钟确认三件事

90% 的登录失败都出在这三项，别急着换号：

| 检查项 | 怎么查 | 合格标准 |
|---|---|---|
| **账号地区** | [policies.google.com/terms](https://policies.google.com/terms) 看页面顶部「国家/地区版本」 | 在 [Antigravity 支持地区列表](https://antigravity.google/docs/faq) 里 |
| **年龄验证** | [myaccount.google.com/age-verification](https://myaccount.google.com/age-verification) | 显示「Your age is verified」；18 岁以下用不了 |
| **网络通路** | 客户端和浏览器是不是走同一条代理 | 建议开代理的 **TUN 模式 / 虚拟网卡模式**，全局流量统一 |

> 下文的「代理」= 机场 / VPN / ISP 家宽，原文里说的「魔法」就是这个意思。

---

## 问题 1：浏览器显示认证成功，但反重力一直转圈

**现象**：浏览器已经出现 `You have successfully authenticated.`，回到客户端却停在 `Awaiting Authentication...`，转圈不跳转。

**原因**：浏览器和 Antigravity 走的不是同一条网络通路，OAuth 回调到不了客户端。

**解决，按顺序试**：

### 1.1 开全局通路

打开代理工具的 **TUN 模式 / 虚拟网卡模式**，让系统流量统一走代理，然后重新登录。

### 1.2 还不跳？用 Antigravity Tools 接管 OAuth

下载：[github.com/lbjlaq/Antigravity-Manager/releases](https://github.com/lbjlaq/Antigravity-Manager/releases)

1. 选最新版，点 `Show all assets`，挑对应系统架构的包（Windows 是 `.exe`，macOS 是 `.dmg`）
2. 打开 Antigravity Tools，右上角点 **`+ 添加账号`**
3. 切到 **`OAuth 授权`** 标签 → 点 **`开始 OAuth 授权`**（会拉起默认浏览器登录 Google）
4. 浏览器里选账号、授权，看到 `Authorization Successful!` 就可以关窗口
5. 回到工具，点 **`一键切换最佳`**，Antigravity 就会被拉起来

平时用的时候：点右上角**账号管理图标** → 勾选账号 → 点切换按钮，就能打开反重力。

### 1.3 客户端里还有别的报错

`左下角设置 → Account → Sign Out`，退出账号重新登录，多试几次一般就通了。

---

## 问题 2：`Sorry, this account is ineligible to use Antigravity`（账号不符合资格）

**原因**：Google 账号当前关联的国家/地区不在 Antigravity 支持范围。

**查证**：

- 账号地区：[policies.google.com/terms](https://policies.google.com/terms)（页面顶部写「国家/地区版本：中国」这类）
- 支持地区：[antigravity.google/docs/faq](https://antigravity.google/docs/faq)

**解决**：申请修改账号地区 → [policies.google.com/country-association-form](https://policies.google.com/country-association-form)，登录后提交，等 Google 审核。

两种填法，社区都验证过：

- **方法 1（最省事）**：下拉直接选目标地区，理由勾 **`我居住在这里`**。有人反馈 4～5 个号都是这样一次过。
- **方法 2（稳妥）**：理由选 **`以上都不是`**，备注写清楚，例如「我因工作需要长期使用 xxx 地区的服务，请帮我将账号关联地区更改为 xxx」。

> ⚠️ **改地区每年只有一次机会**。改成功后一年内不能再改，提交前把目标地区想清楚。审核期间也会影响账号其他 Google 服务，建议用不急着用的号先试。

---

## 问题 3：登录要求 Verify，扫码后又要发短信

**现象**：点 `Verify` 后浏览器弹出二维码，扫码之后要求「向 244444 发送指定内容」的短信，而短信发不出去、或者发了没反应。

**解决思路**：

**先试原生相机**。用手机自带相机直接扫那个二维码，部分机型（比如小米）可以不发短信直接完成验证。记得手机也要挂代理。

**不行就走 Google App 这条路**（社区叫「焚诀」，成功率最高）：

1. 手机 / iPad 装 **Google App**
2. 手机设置里搜「**谷歌基础服务管理**」，把这个开关打开
3. 在 Google App 里登录一个**正常可用**的 Google 账号（平时自己注册的号一般没问题）
4. 打开 Google App → 点搜索框右侧的**相机图标** → 扫 Antigravity 那个二维码
5. 手机上出现「您是在尝试验证自己的信息吗？」，核对设备、位置、时间后点 **`是，继续`**
6. 显示「您现在已通过验证」→ 回到电脑，页面会显示身份验证成功
7. 回 Antigravity 点 **`Sign in again`**，重新登录该账号

**还是要求发短信怎么办**：换节点、换 Google App 里登录的账号、换设备，组合着重试，能过。

---

## 问题 4：反复 `Verify` → `Sign in again` 死循环

**现象**：浏览器明确显示身份验证成功，回客户端点 `Sign in again`，还是提示需要 Verify。

**原因**：账号**年龄验证**没过。Antigravity 要求 18 岁以上并完成年龄核验，FAQ 里写得很清楚。

**解决**：

1. 打开 [myaccount.google.com/age-verification](https://myaccount.google.com/age-verification)
2. 选 **`Take a selfie`**（自拍，推荐，比上传证件快）或 `Use your ID`
3. 用自拍会出现一个二维码，它本质就是个网址：点 `Link` 拿到 http 链接，**复制到手机浏览器**打开，做人脸识别
4. 手机上显示 `Your age is verified` 后，电脑端会显示「身份验证成功」，授权列表里能看到 Antigravity
5. 回 Antigravity 点 `Sign in again` 重新登录

> 实测一张脸可以反复扫，验证本身不消耗次数。
> 如果这一步过了**还**循环，回到问题 3 走 Google App 扫码。

---

## 问题 5：`Unexpected issue`，报错里带 `daily-cloudcode`

**现象**：登录时报 `Post "https://daily-cloudcode-pa.googleapis.com/v1internal:onboardUser": EOF` 之类的错误。

按报错内容对号入座：

| 报错 | 原因 | 怎么修 |
|---|---|---|
| `EOF` | 节点质量差，不支持 Antigravity 的请求 | 换节点 + 开 TUN 模式，重试 |
| `invalid_grant` / `Bad Request` | 客户端里这个账号的 OAuth 授权过期了 | 点 `Continue with different account`，重新登录该账号 |
| `context deadline exceeded` | 请求超时 | 直接重试，或换个节点 |
| 其它 `Unexpected issue` | 一律先当网络问题 | 换节点、开 TUN 模式，重试 |

---

## 问题 6：Gemini 提示「发生错误」/「你所在的国家和地区不可用」

**常见提示**：

- `gemini 发生错误 请稍后再试`
- `gemini please try again later / error status unavailable`
- `gemini something went wrong try again later`
- `你所在的國家/地區目前不支援 gemini`
- `你所在的国家和地区不可用`

**两个原因，逐个排**：

1. **年龄**：工作账号访问 Gemini 建议年满 18 岁 → [查 Google 账号信息](https://myaccount.google.com/personal-info)，未验证就走问题 4 的年龄验证。
2. **地区**：所在国家/地区不在 [Gemini 支持列表](https://support.google.com/gemini/answer/13575153) → [查账号地区](https://policies.google.com/terms) → 不一致就[申请改地区](https://policies.google.com/country-association-form)。

改完地区要等 Google 处理，别立刻重试。另外出口 IP 地区和账号地区长期不一致，也会被判异常，尽量让两者对齐。

---

## 速查：按这个顺序排

1. 账号地区在不在支持列表里？→ 不在，改地区（一年一次）
2. 年龄验证做了没？→ 没做，走自拍验证
3. 代理是不是 TUN 全局？→ 不是，先开
4. 卡 `Awaiting Authentication`？→ 上 Antigravity Tools 接 OAuth
5. 报 `invalid_grant`？→ 换账号重登，别反复点
6. 报 `EOF` / 超时？→ 换节点，重试
7. 只有 Gemini 单独挂？→ 单独查 Gemini 的地区和年龄，跟客户端登录分开排

---

## 附：顺手一个用法（跟排障无关）

Gemini 里可以建个固定 Gem 当「每日整理器」：[gemini.google.com/gems/create](https://gemini.google.com/gems/create)

- Name：`每天工作`
- Instructions：内容是「你是内容整理师，我把每天散步时口述的笔记发给你，里面可能有重复和啰嗦，请按时间线重新整理，方便日后按时间线回查」。

适合每天把手机录音转文字的结果丢进去，攒成可检索的时间线。

---

## 免责

- 以上均为个人与社区经验，Google 的地区政策、年龄核验规则、客户端界面都可能变，以官方 FAQ 和页面实际提示为准。
- 改账号地区属于影响账号全局状态的操作，请自行判断风险；本仓库不提供账号、代理或代注册服务。
