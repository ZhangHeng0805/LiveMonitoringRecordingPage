# LiveMonitoringRecordingPage

[LiveMonitoringRecording](https://github.com/ZhangHeng0805/LiveMonitoringRecording) 的纯静态前端：监控面板、直播历史、操作日志、设备监控等页面都在这一个仓库里。没有构建步骤，把文件丢到任意静态托管（GitHub Pages / Gitee Pages / 自己的服务器）就能用，数据由后端接口提供。

[在线演示](https://zhangheng0805.github.io/LiveMonitoringRecordingPage/)

![监控面板](img/preview-panel.png)

## 页面清单

| 页面 | 文件 | 说明 |
| --- | --- | --- |
| 监控面板 | `index.html` | 统计卡、直播 / 离线分区、房卡操作、浏览器与内网穿透组件 |
| 直播历史 | `history.html` | 场次汇总、按天分布、场次明细、告警记录，点行看在线人数与留存曲线 |
| 操作日志 | `operation-log.html` | 写操作接口的来源、参数、结果与耗时统计 |
| 设备监控 | `device-monitor.html` | CPU、内存、JVM 堆、磁盘剩余，5 秒实时刷新 |
| 访问日志可视化 | `client-info-report.html` | 访问来源、UA、接口调用分布 |
| 抖音作品解析 | `DouYinVideoPares.html` | 粘贴分享链接解析视频 / 图集 / 音频 |
| 录屏合集 | `LiveStreamingCollection.html` | 读取 `json/合集·*.json` 展示历史录屏，带月度统计和时长排行 |
| 跳转页 | `redirect/index.html` | 读 `redirect/json/config.json` 的 `redirectUrl` 自动跳转到当前后端 |

直播历史页：场次汇总、按天分布、场次明细和告警记录，点任意场次在右侧抽屉看在线人数与观众留存曲线。

![直播历史数据](img/preview-history.png)

## 后端地址怎么传

`mainURL.js` 按下面的优先级决定请求发往哪里：

1. `?root=<后端地址>`：最直接，支持明文 `http(s)://` 或 base64 编码
2. `?redirect=<配置地址>`：先拉这份 JSON，再取里面的 `redirectUrl`
3. 都不传：本地（`localhost` / `127.0.0.1` / 直接用后端托管）默认连 `http://localhost:8005/`；线上则自动拉 GitHub Pages 上的 `redirect/json/config.json`，结果在 localStorage 里缓存 10 分钟

```text
https://zhangheng0805.github.io/LiveMonitoringRecordingPage/?root=https://xxxx.cpolar.cn
https://zhangheng0805.github.io/LiveMonitoringRecordingPage/?redirect=redirect/json/config.json
```

> 旧参数 `?url=` 已经换成 `?root=`，两个不会同时生效。

## 鉴权

面板本身不需要登录，陌生人打开就能看房间列表和直播状态，但录制路径、Cookie、通知地址等隐私字段对匿名访问是脱敏的。真正要秘钥的是写操作：

- 公开接口：页面、`info/*`、埋点，不需要令牌
- 普通令牌：房间列表、刷新、链接解析、抖音作品解析，页面自动向 `action/token` 申请
- 秘钥令牌：新增 / 修改 / 删除房间、启停监听、录制、录制文件下载、回收站、退出程序，点按钮时弹「操作验证」，输入设备标识 ID 后勾选「记住秘钥」

跨站场景靠 `Authorization: Bearer` 鉴权，不依赖 Cookie，所以浏览器拦截第三方 Cookie 也不影响使用。

## 本地调试

页面是纯静态的，起个静态服务器，再把 `root` 指到本机后端即可：

```bash
python -m http.server 3000
# 打开 http://127.0.0.1:3000/index.html?root=http%3A%2F%2F127.0.0.1%3A8005%2F
```

也可以直接把本目录里的文件覆盖到后端 `resources` 下，用后端自带的端口访问。

## 部署

- 静态托管都行，GitHub Pages 直接开 Pages 用 `main` 分支根目录即可
- 后端已放开 CORS，前端跨域访问不用额外配置；要临时换后端地址，改 `redirect/json/config.json` 的 `redirectUrl` 就行（主项目的 cpolar 工具会自动写这个文件）
- 页面里引了百度统计脚本，不需要的话删掉各页面头部那段 `hm.js` 引入即可

## 目录结构

```text
index.html                    监控面板
history.html                  直播历史数据
operation-log.html            操作日志
device-monitor.html           设备监控
client-info-report.html       访问日志可视化
DouYinVideoPares.html         抖音作品解析
LiveStreamingCollection.html  录屏合集
js/                           各页面脚本（index / history / RoomAction / util / mainURL ...）
css/  fonts/                  Font Awesome 4.7、CodeMirror 样式与字体
img/                          图标与预览图
json/                         录屏合集数据（按年份拆分）
redirect/                     自动跳转页与后端地址配置
```

## 说明

- 依赖全部本地内置：Tailwind 3.4.17、Font Awesome 4.7、CodeMirror 都在 `js/`、`css/` 里，不依赖外网 CDN
- 页面按移动端做了响应式，手机浏览器也能操作
- 界面上的具体操作见主项目的 [README](https://github.com/ZhangHeng0805/LiveMonitoringRecording#控制台操作)