# 阿柴记事本

Android 优先的离线日常清单。写下任务，做完划掉。大任务可以在原地拆成小步骤。

- 添加、改名、删除和撤销都在同一张清单。添加框支持回车连续输入。
- 小步骤全部勾完后自动划掉主任务。未完成的旧任务收在「之前的任务」，可以带到今天或移除。
- 独立的 5 分钟和 25 分钟计时可暂停、继续或结束。切换到后台时，剩余时间按设备时间计算。
- 「焦糖纸本」界面内置霞鹜文楷和阿柴贴纸。减少动态效果和深色模式跟随设备设置。

## Android 安装

打开 [GitHub 构建记录](https://github.com/fbychilde-del/medication-log/actions/workflows/yibu-android.yml)，选择 `yibu-android-mvp` 构建分支最近一次成功运行，下载 `yibu-debug-apk`，解压后在 Android 手机上打开 `yibu-debug.apk`。系统可能会要求允许当前文件管理器安装应用。

桌面应用名称为「阿柴记事本」，版本为 `2.0.1`，应用 ID 是 `app.yibu.research`。Android 只有在签名匹配时才允许覆盖安装。GitHub 托管运行器生成的调试签名可能与手上的旧包不同。

## 本地运行

需要 Node.js 22 或更高版本和 pnpm 11.25.0。本项目使用 Vite 和 Capacitor。

```sh
pnpm install --frozen-lockfile
pnpm test
pnpm dev
```

要检查 PWA 安装和离线加载，运行 `pnpm build` 和 `pnpm preview`。PWA 需要 HTTPS 或 localhost。原生 Android 包自带网页、字体和图片资源。

## 本地编译 APK

设置 Java 21 和 Android SDK Platform 36，并安装 Build Tools 36.0.0。

```powershell
pnpm install --frozen-lockfile
pnpm android:prepare
cd android
.\gradlew.bat assembleDebug
```

APK 输出到 `android/app/build/outputs/apk/debug/app-debug.apk`。Linux 使用 `./gradlew assembleDebug`。GitHub Actions 在现有构建分支上解压 `yibu-source.zip`，运行测试并上传 APK 与 SHA-256 校验文件。

## 本地数据

清单和计时存在当前安装的 IndexedDB 中。不同设备和浏览器各自保存。升级继续使用原本的数据库和记录格式，新增日期与子步骤字段。卸载或清理应用数据会清空本机记录。

霞鹜文楷按 SIL 开放字体许可证发布，许可证见 `public/licenses/LXGW-WenKai-GB-Lite-OFL.txt`。
