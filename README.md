<a href="https://xn--9kqx5revt9va.com/"><img src="./yunyou.jpg" width="100%" alt="云游四海 · 多地区网络加速 · 访问云游四海.com"></a>

<p align="center">
  <a href="https://xn--9kqx5revt9va.com/"><strong>云游四海.com</strong></a> &nbsp;·&nbsp; <a href="https://xn--9kqx5revt9va.com/#apps">客户端</a> &nbsp;·&nbsp; <a href="https://fast.yunyousihaijichang.top/#/dashboard?from=home">会员中心</a> &nbsp;·&nbsp; <a href="https://xn--9kqx5revt9va.com/#help">帮助</a>
</p>

## 云游四海机场使用指南

云游四海提供香港、日本和洛杉矶等地区的网络加速线路。轻享版[每月 ¥8.80](https://xn--9kqx5revt9va.com/#plans)，含 **150 GB** 流量，最多 **5 台设备**同时在线。

**已有订阅**　登录[会员中心](https://fast.yunyousihaijichang.top/#/dashboard?from=home)，选择要导入的订阅。Windows 和 macOS 可用 Clash Verge Rev，Android 可用 FlClash。iPhone 和 iPad 用户可用 Hiddify 导入订阅，首次连接时按系统提示添加 VPN 配置。

**免费试用 3 天**　[注册账号](https://fast.yunyousihaijichang.top/#/register)后，在「购买订阅」中绑定 Telegram 小助手即可领取。试用共 **10 GB**，限 1 台设备，领取后 72 小时内有效。[查看领取步骤 →](https://xn--9kqx5revt9va.com/#trial)

### 按设备查看图文教程

- **Windows 和 macOS**　[Clash Verge Rev](./clash-verge.md)
- **Android**　[FlClash](./flclash.md)
- **iPhone、iPad 和 Linux**　[Hiddify](./hiddify.md)

[六条线路实测](./latency.md)　·　[常见问题排查](./troubleshooting.md)　·　[更新记录](./CHANGELOG.md)

### 快速操作

在会员中心找到「客户端下载与一键导入」，展开下方对应设备的教程。

<details>
<summary><strong>Windows · Clash Verge Rev</strong></summary>

1. 在下载页选择 Windows，安装并打开 Clash Verge Rev。
2. 回到会员中心，点「一键导入」。如果浏览器没有唤起客户端，点「复制订阅链接」，在客户端的「订阅」页粘贴并导入。
3. 确认新订阅已选中，在「代理」中选择线路，打开「系统代理」。浏览器能正常访问需要使用的网页后，再测试常用应用。

</details>

<details>
<summary><strong>macOS · Clash Verge Rev</strong></summary>

1. 打开苹果菜单中的「关于本机」，根据芯片选择 Apple 芯片版或 Intel 版。打开下载的 DMG，把客户端拖入「应用程序」。
2. 启动客户端，在会员中心导入订阅。手动导入时，将复制的链接粘贴到客户端「订阅」页。
3. 在「代理」中选择线路，打开「系统代理」。若线路列表为空，先回到「订阅」确认导入的是当前可用的订阅。

</details>

<details>
<summary><strong>iPhone 和 iPad · Hiddify 与 VPN 配置</strong></summary>

1. 在官网选择 iOS / iPad，前往 App Store 安装 Hiddify。应用是否可用取决于所在地区。
2. 在 Safari 打开会员中心，复制订阅链接。切换到 Hiddify，点击添加配置，选择从剪贴板导入。
3. 选中刚添加的配置并连接，按系统提示确认本人发起的 VPN 配置请求。若导入后列表为空，重新复制完整链接再试。

</details>

<details>
<summary><strong>Android · FlClash</strong></summary>

1. 在官网下载页确认设备架构适配后，安装并打开 FlClash。
2. 在会员中心复制订阅链接。回到客户端的配置页，点添加，选择链接导入，粘贴后保存。
3. 选中配置和线路，回到首页启动连接。首次使用时，核对系统提示中的应用名称后再确认连接。

</details>

<details>
<summary><strong>Linux 桌面 · Hiddify</strong></summary>

1. 在官网下载页选择 Linux，进入 Hiddify 官方发布页，按发行版和处理器架构选择安装包。
2. 打开 Hiddify，添加配置，粘贴从会员中心复制的订阅地址。
3. 选择线路并连接。若浏览器仍不能访问页面，查看系统网络设置与应用自身的代理设置是否一致。

</details>

## 线路与连接排查

[12 月 30 日延迟报告](./latency.md)　香港、日本、洛杉矶各 2 条线路，每条 5 次。可查看全部 30 次实测值和复测方法。

<a href="https://xn--9kqx5revt9va.com/#routes"><img src="./regions.png" width="100%" alt="查看线路地图 · 香港、日本、洛杉矶"></a>

可以在[线路地图](https://xn--9kqx5revt9va.com/#routes)查看香港、日本和洛杉矶的线路。测试时先固定设备和网络，每次只换一条线路。

<details>
<summary><strong>怎样比较延迟？出现 Timeout 怎么办？</strong></summary>

- 在同一客户端使用相同的测试地址，依次对每条线路测三次。把结果从小到大排列，取中间值。例如 82、240、89 毫秒的中间值是 **89 毫秒**。
- 单独记录超时次数。如果三次中有两次超时，就算另一次很快，也建议先换线。延迟只反映响应速度，下载或视频表现还要用实际应用确认。
- 只有一条线路超时，先换同地区的另一条。全部超时，先断开客户端，确认设备本身能上网，再检查订阅是否到期、流量是否用完。
- 在同一设备上分别用 Wi-Fi 和移动网络复测。如需反馈，请记录网络类型、线路名称、具体时间和错误提示。

</details>

<details>
<summary><strong>订阅已更新，为什么还看到旧线路或旧额度？</strong></summary>

1. 登录[我的订阅](https://fast.yunyousihaijichang.top/#/subscriptions)，确认套餐名称、到期时间和剩余流量。多份订阅的用量要分别查看。
2. 打开客户端的「订阅」或「配置」，找到对应条目，点击更新或刷新。这里更新的是线路和订阅信息，不会重置已用流量。
3. 若客户端仍显示旧值，回到会员中心，核对选择的订阅后重新导入。先保留原配置，等新配置可以正常连接后再整理。
4. 如果会员中心显示的额度本身有误，请通过工单反馈，无需重新购买。

</details>

<details>
<summary><strong>导入失败、支付后没看到订阅，如何处理？</strong></summary>

- **导入失败**　请复制「订阅链接」，不要复制浏览器地址栏的网页地址。若一键导入无响应，可改用客户端内的手动导入。
- **已付款但看不到订阅**　先确认登录账号与下单账号一致，再查看「我的订单」和「我的订阅」。如已扣款仍未开通，请提交工单，避免重复付款。
- **需要帮助**　在[帮助中心](https://xn--9kqx5revt9va.com/#help)查看常见问题，或通过[会员工单](https://fast.yunyousihaijichang.top/#/tickets)说明情况。请勿在公开讨论中发布订单信息、订阅链接或二维码。

</details>

## 套餐价格与流量

| 套餐 | 每月流量 | 同时在线 | 月付 |
| :--- | ---: | ---: | ---: |
| **轻享版** | 150 GB | 5 台 | ¥8.80 |
| **畅享版** | 300 GB | 8 台 | ¥15.90 |
| **尊享版** | 600 GB | 10 台 | ¥28.80 |

每月 1 日重置流量。[查看季付、半年付和年付价格 →](https://xn--9kqx5revt9va.com/#plans)

<details>
<summary><strong>偶尔使用？查看一次性流量包</strong></summary>

一次购买，按实际用量扣除。流量不按月重置，用完为止。

| 套餐 | 总流量 | 一次性价格 |
| :--- | ---: | ---: |
| 钻石 | 1,000 GB | ¥50 |
| 大师 | 2,000 GB | ¥100 |
| 王者 | 5,000 GB | ¥188 |

在[套餐价格](https://xn--9kqx5revt9va.com/#plans)中选择「一次性」即可查看。

</details>

---

<p align="center">可点页面上方的 Star 收藏使用指南　<a href="https://xn--9kqx5revt9va.com/"><strong>云游四海.com ↗</strong></a></p>
