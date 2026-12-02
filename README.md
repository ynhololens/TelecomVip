# TelecomVIP

<p>
  <img src="https://img.shields.io/badge/Platform-Android%208.1%2B-green" alt="Android 8.1+">
  <img src="https://img.shields.io/badge/Framework-Modern%20Xposed%20(API%20101--102)%20%7C%20LSPosed%2093%2B-blue" alt="Modern Xposed & LSPosed">
  <img src="https://img.shields.io/badge/Package-com.telecomvip.module-blueviolet" alt="Package">
  <img src="https://img.shields.io/badge/Version-99.99.999-red" alt="Version">
  <img src="https://img.shields.io/badge/License-GPL--3.0-orange" alt="GPL-3.0">
</p>

**TelecomVIP** 是基于开源项目 [TeleVip Next](https://github.com/doandat943/TeleVip-Next-LSPosed) 的定制版 Telegram Xposed 模块，为官方及第三方 Telegram 客户端提供隐私控制、防撤回与编辑历史、媒体保存解锁、下载加速和界面定制能力。

> 本仓库为个人定制分支，**已移除所有在线更新检查逻辑**，模块不会发起任何更新请求。

---

## 与上游 TeleVip Next 的差异

| 项目 | 上游 TeleVip Next | TelecomVIP（本仓库） |
|---|---|---|
| 应用名 | TeleVip Next | **TelecomVIP** |
| 包名 | `com.magiii.televipnext` | **`com.telecomvip.module`** |
| 版本号 | 1.3.x | **99.99.999 (999999)** |
| 更新检查 | 自动检查 GitHub Release 并下载安装 | **已完全禁用（入口 no-op）** |
| 设置页入口 | TeleVip Next | TelecomVIP |

移除的更新逻辑包括：Telegram 前台恢复时的自动检查、打开设置页时的检查、"检查更新"按钮、更新横幅与安装弹窗。设置页中的"检查更新"行点击后不再有任何网络请求。

## 安装 APK

预构建的 debug 签名 APK 位于本仓库：

```
apk/TelecomVIP-99.99.999-debug.apk
```

或直接下载：

```
https://github.com/ynhololens/TelecomVip/raw/999/apk/TelecomVIP-99.99.999-debug.apk
```

安装步骤：

1. 安装 **LSPosed / Vector**（Modern Xposed API 101–102 或 Legacy API 93+）。
2. 安装 TelecomVIP APK。
   - 若之前装过上游 `com.magiii.televipnext` 或旧版 `com.my.televip`，请先卸载，避免重复 hook。
3. LSPosed 管理器 → 模块 → 启用 **TelecomVIP**。
4. 在模块作用域中勾选你的 Telegram 客户端，force-stop 并重新打开 Telegram。
5. 打开 Telegram **设置**，进入 **TelecomVIP** 配置各项功能。

## 功能总览

### 🔒 隐私与幽灵模式
- 私聊 / 群组频道独立隐藏"已读"
- 发送后才标记已读
- 隐藏"正在输入…"
- 隐藏 Story 浏览状态
- 隐藏手机号（关闭 / 隐藏 / 剧透遮挡）
- 隐藏在线状态

### 💬 消息
- **防撤回**：按私聊 / 群组 / 频道三个作用域保留被删除的消息，红色标注，支持本地单条删除与批量清除
- 时间戳旁显示消息 ID
- 本地保存消息编辑历史，可查看历史版本

### ⚡ 连接与速度
- 下载加速（关闭 / 快速 / 极速）
- 上传加速

### 📸 媒体与 Story
- 禁用 Story
- 保存私密 / 阅后即焚媒体
- 阻止媒体删除
- 保存受保护的 Story
- 语音消息保存为音乐文件

### 🎨 界面定制
- 隐藏置顶消息横幅 / 底部标签 / 新建聊天按钮 / 赞助广告 / 代理赞助频道
- 禁用频道与个人页侧滑返回
- 始终显示代理 / 下载按钮
- 时间显示秒、取消数字缩写（5.3K → 5300）
- 显示用户 ID 与 DC 信息
- Liquid Glass 毛玻璃效果调节（Android 13+）
- 应用内语言切换（42 种语言）与 RTL 支持

### 🛠 其他
- 解除内容保存限制（noforwards）
- 复制消息来源标注
- 本地 Telegram Premium 解锁
- 修复 TL Scheme 解析错误

## 支持的客户端（18 个）

Telegram、Telegram Web、Telegram Beta、Plus Messenger、Nagram、Nagram XF、Nekogram、Cherrygram、exteraGram、Mercurygram、iMe、iMe Web、Forkgram、Nicegram、X Plus、Telegraph、Momogram、Turrit。

内置运行时 DEX `AutoMappingResolver`：对全混淆、半混淆及 repack 客户端自动扫描生成类 / 方法 / 字段映射并缓存，客户端更新后无需等待硬编码 mapping 表。

## 从源码构建

```bash
# 环境要求：JDK 17，Android SDK（platforms;android-36）
./gradlew assembleDebug
```

| 配置 | 值 |
|---|---|
| Gradle | 8.13 |
| Android Gradle Plugin | 8.13.2 |
| compileSdk / targetSdk | 36 |
| minSdk | 27 (Android 8.1) |
| Java | 17 |
| Xposed API | `de.robv.android.xposed:api:82` + `io.github.libxposed:api:102.0.0`（compileOnly） |

产物输出至 `app/build/outputs/apk/debug/`，debug 签名可直接安装。

## 项目结构

```
app/src/main/java/com/magiii/televipnext/
├── MainHook / ModernMainHook / HookEntry   # 双 API 入口 + 统一初始化
├── xposed/                                 # Legacy / Modern 后端适配层
├── obfuscate/                              # 静态 mapping + DEX 自动映射
├── virtuals/                               # Telegram 类的反射影子封装
├── features/                               # 各功能 hook（懒加载）
├── Configs/                                # 开关与配置中心
├── settings/                               # 设置页注入与 UI
└── updater/                                # 已禁用的更新模块（保留代码，入口 no-op）
```

## ⚠️ 免责声明

本模块仅供学习研究使用。修改客户端行为可能违反 Telegram 服务条款，使用风险自负。

## 📄 许可证

本项目基于上游 TeleVip Next，遵循 **GNU General Public License v3.0**，见 [LICENSE](LICENSE)。

## 🙏 致谢

- 上游项目：[TeleVip Next](https://github.com/doandat943/TeleVip-Next-LSPosed)（@doandat943），最初由 [@mustafa1dev](https://github.com/mustafa1dev) 开发
- 部分实现基于 [Re-Telegram](https://github.com/Sakion-Team/Re-Telegram)
