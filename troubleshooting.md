[使用指南](./README.md) · [我的订阅](https://fast.yunyousihaijichang.top/#/subscriptions) · [提交工单](https://fast.yunyousihaijichang.top/#/tickets)

# 云游四海常见问题排查

先判断问题出在哪一步。**还没有线路列表**，从订阅导入开始。**有线路但连接慢**，从延迟和超时开始。**订单或额度异常**，先查会员中心。

## 导入和更新

<details open>
<summary><strong>点一键导入，浏览器没有反应</strong></summary>

1. 打开客户端一次，确认能正常进入首页。回到[会员中心](https://fast.yunyousihaijichang.top/#/dashboard?from=home)核对当前订阅。
2. 选择「复制订阅链接」。请勿复制浏览器地址栏里的会员页面地址。
3. 按客户端手动导入。[Clash Verge Rev](./clash-verge.md) 打开订阅页，[FlClash](./flclash.md) 在配置页添加链接，[Hiddify](./hiddify.md) 在首页点加号后选择剪贴板。
4. 如果提示地址无效，重新复制并立即粘贴。不要把地址提交给第三方检测网站。

</details>

<details>
<summary><strong>选错订阅或列表为空</strong></summary>

多份订阅分别计算用量。查看「我的订阅」中的套餐名称、剩余流量和到期日。确认当前客户端选中的是对应配置，再更新一次。如果需要重新导入，先保留原来能使用的配置。

</details>

<details>
<summary><strong>新线路或新流量额度没有显示</strong></summary>

先对照「我的订阅」。会员页正确时，更新客户端里的对应配置，再确认是否切换到了新配置。会员页本身也有差异时，在工单中说明套餐及查看时间。更新配置不会清空当月已用流量。

</details>

## 连接和延迟

<details>
<summary><strong>只有一条线路超时，或者延迟忽高忽低</strong></summary>

在同一网络和相同测试地址下轮流测两条同地区线路。记录五次的有效值和超时次数，再试用常用应用。可参考[六条线路实测和比较方法](./latency.md)。

</details>

<details>
<summary><strong>所有线路显示 Timeout</strong></summary>

断开客户端后先确认本机网络可用。检查订阅有效期、剩余流量和所选配置。移动设备可分别用 Wi-Fi 和移动数据试同一条线路。若多个网络都超时，记录发生时间和具体提示。

</details>

<details>
<summary><strong>已连接，浏览器或个别应用仍然打不开</strong></summary>

电脑上核对「系统代理」与应用本身的网络设置。手机上检查是否有另一个 VPN 应用正在连接。分别测一个常用网页和目标应用，记录只有某个应用失败，还是所有应用都受影响。

</details>

## 付款和开通

<details>
<summary><strong>已经支付，会员中心找不到订阅</strong></summary>

先核对登录账号，查看「我的订单」和「我的订阅」，并检查是否续到了已有订阅。付款已扣款、订单状态仍有异常时，请通过会员中心提交工单，避免重复支付。

</details>

## 提交工单时写什么

可以复制下面的格式，填入与问题有关的几项。截图请遮住账号、订阅地址、二维码及付款信息。

- 设备、系统和客户端版本
- 问题出现时间和时区
- 使用 Wi-Fi 还是移动网络
- 线路名称、成功次数与耗时
- 具体错误提示和已经尝试的步骤

[前往会员工单](https://fast.yunyousihaijichang.top/#/tickets) · [返回使用指南](./README.md)
