# 抖音自律（DouyinFocus）

一个 LSPosed / Xposed 自律模块：屏蔽抖音首页及朋友等被动推送信息流，避免无止境刷手机；主动搜索、私信聊天与个人主页均不受影响。

An LSPosed / Xposed self-discipline module for Douyin. Blocks passive recommendation and friends feeds to stop endless scrolling, while keeping active search, DMs, and profiles unaffected.

- 源码仓库 / Source Code: https://github.com/HackwoodL/douyin-focus
- 英文说明 / English README: https://github.com/HackwoodL/douyin-focus/blob/main/README_EN.md

<p align="center">
  <img src="https://raw.githubusercontent.com/HackwoodL/douyin-focus/main/docs/screenshots/blackout.png" width="240" alt="首页极简纯黑遮罩" />
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/HackwoodL/douyin-focus/main/docs/screenshots/cooldown.png" width="240" alt="2 小时冷静期锁定" />
</p>

## 功能 / Features

- **纯黑遮罩与零漏音 / Pure-Black Shield & Zero-Leak Mute**：本地屏蔽推荐、朋友、直播、热点、商城等被动流，可选热切换放行「关注」页（默认关闭）；`TTPlayer` JNI + `TTVideoEngine` + `AudioTrack` 三层静音杜绝冷启动漏音，放风自动续播。
- **限时放风 / 永久屏蔽 / Timed Breaks & Permanent Block**：默认单次 15 分钟（自定义默认上限 30 分钟），结束后强制黑屏 2 小时，支持提前结束；亦可开启独立「永久屏蔽模式」立即锁定并移除放风入口。
- **可选约束与底栏精简 / Optional Limits & Bottom-Bar Cleanup**：支持每日配额上限、时段宵禁，以及独立隐藏底部「朋友 / 商城 / `+` / 消息」标签（默认全部关闭，永远保留首页与我，隐藏当前所在标签自动切回首页）。
- **原生体验 / Native Experience**：Material 3 界面、中英切换，配置免重启热同步生效。

## 使用 / Usage

1. 安装本模块并在 LSPosed 启用，作用域仅勾选 **抖音（`com.ss.android.ugc.aweme`）**。
2. 彻底退出并重启抖音即可生效。

## 兼容性与声明 / Notes

- 支持 Android 8.1 至 17、LSPosed v1.9 至 v2.x，已在抖音 `41.3.0` 实测通过。
- 第三方个人开源工具（GPL-3.0），与字节跳动 / 抖音官方无任何关联；零联网、零数据收集，仅供个人数字健康使用。
