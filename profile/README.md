# ipp-agent

自用的小工具集合：Android 原生 App + 一个 PWA。共同点是**本地优先**——数据只存设备上，没有账号、没有后端、没有统计脚本，能离线跑就离线跑。

发布方式统一：在本地打好 `v*` 标签并推送，GitHub Actions 自动构建、用组织签名密钥签名、创建 Release 并挂上 APK。

## 项目

| 项目 | 说明 | 形态 | 获取 |
| --- | --- | --- | --- |
| [lunar-calendar](https://github.com/ipp-agent/lunar-calendar) | 拾光：离线农历日历，节气/节日/生日/纪念日/待办，双桌面小组件，5 套主题，不申请网络权限 | Android · Kotlin / Compose | [Releases](https://github.com/ipp-agent/lunar-calendar/releases) |
| [SwipeTool](https://github.com/ipp-agent/SwipeTool) | 走着瞧：无障碍手势滑动工具，随机起点/长度/时长/弯曲，可录制轨迹回放，支持悬浮球与平板双半区 | Android · Java | [Releases](https://github.com/ipp-agent/SwipeTool/releases) |
| [app-killer](https://github.com/ipp-agent/app-killer) | 进程猎手：借 Shizuku 强制停止后台进程，支持定时关闭，无网络权限 | Android · Kotlin / Compose | [Releases](https://github.com/ipp-agent/app-killer/releases) |
| [float-timer](https://github.com/ipp-agent/float-timer) | FloatTimer：悬浮窗计时器，倒计时/秒表/番茄钟，绝对时间戳计时不漂移 | Android · Kotlin | [Releases](https://github.com/ipp-agent/float-timer/releases) |
| [parcelhub-android](https://github.com/ipp-agent/parcelhub-android) | 包裹管家：快递聚合追踪，后台定时检查 + 状态通知 + 桌面小组件 | Android · Kotlin | [Releases](https://github.com/ipp-agent/parcelhub-android/releases) |
| [express-app](https://github.com/ipp-agent/express-app) | 包裹管家 Web 版：单号查询、轨迹分组、备注、离线可用 | PWA · 原生 JS | [在线使用](https://ipp-agent.github.io/express-app/) |

## 约定

- **本地优先**：数据放设备本地（SharedPreferences / localStorage），卸载即清空。
- **不需要账号**：没有登录、没有云同步。
- **发版靠标签**：`git tag -a v1.2.3 && git push origin v1.2.3`，CI 自动出签名包。
- MIT License。