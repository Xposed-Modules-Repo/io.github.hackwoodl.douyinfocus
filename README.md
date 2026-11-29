# 抖音自律（DouyinFocus）

一个 LSPosed / Xposed 自律模块：屏蔽抖音首页的被动推送信息流，避免无止境刷手机；主动搜索、私信聊天与个人主页均不受影响。

An LSPosed / Xposed self-discipline module for Douyin. Blocks passive recommendation feeds to stop endless scrolling, while keeping active search, DMs, and profiles unaffected.

- 源码仓库 / Source Code: https://github.com/HackwoodL/douyin-focus
- 英文说明 / English README: https://github.com/HackwoodL/douyin-focus/blob/main/README_EN.md

<p align="center">
  <img src="https://raw.githubusercontent.com/HackwoodL/douyin-focus/main/docs/screenshots/blackout.png" width="240" alt="首页极简纯黑遮罩" />
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/HackwoodL/douyin-focus/main/docs/screenshots/cooldown.png" width="240" alt="2 小时冷静期锁定" />
</p>

## 功能 / Features

- **纯黑静音 / Pure-Black Mute**：屏蔽首页推送流并彻底静音，纯本地遮挡。
- **限时放风 / Timed Breaks**：默认单次 15 分钟（自定义默认上限 30 分钟），结束后强制黑屏 2 小时，支持提前结束。
- **可选约束 / Optional Limits**：支持每日配额上限与时段宵禁（默认关闭）。
- **原生体验 / Native Experience**：Material 3 界面、中英切换，配置免重启热同步生效。

## 使用 / Usage

1. 安装本模块并在 LSPosed 启用，作用域仅勾选 **抖音（`com.ss.android.ugc.aweme`）**。
2. 彻底退出并重启抖音即可生效。

## 兼容性与声明 / Notes

- 支持 Android 8.1 至 17、LSPosed v1.9 至 v2.x，已在抖音 `41.3.0` 实测通过。
- 第三方个人开源工具（GPL-3.0），与字节跳动 / 抖音官方无任何关联；零联网、零数据收集，仅供个人数字健康使用。
