# 小黑盒单表情遮挡｜给接手 AI 的操作指南

[下载 Android 安装包（1.1）](./EmojiShade-1.1.apk?raw=true) · [查看 Markdown 原文](./README.md?raw=true)

适用版本为「表情遮挡」1.1，面向 Android 14 及以上。**转发这一份 Markdown 原文件就够了。** 文末内含完整应用源码、目标表情的数值特征和本机编译脚本，无需再索要图片。本文不含原表情图、账号、设备标识或签名私钥。

## 发给 AI 的话

> 我看到小黑盒的一个 CUBE 表情会感到生理不适。请帮我只遮住它，在原位置显示文字 `[cube_鬼斩客]`。请不要给我展示这个图，也不要让我主动去找它做测试。
>
> 请保留官方小黑盒、登录状态、草稿和其他表情。先确认我的设备是否适用，再按本文验证安装包或用附录源码构建独立工具。希望能从下拉快捷面板开关，最近任务里不留工具卡片。请先说明权限和效果限制，征得我同意再安装，由我自己开启无障碍服务。最后分别告诉我做了哪些、测了哪些、还有哪些没验证。

## 先判断能否满足需求

- **必须提前说明**。这是在画面显示后识别并盖上文字，可能闪现、漏掉或遮错，尤其在滚动和切换页面时。如果对方完全不能接受闪现，请停在说明阶段，不要让对方打开表情面板验证。工具不能保证零暴露。
- **适用设备**。Android 14（API 34）及以上，需要系统支持窗口取图、无障碍服务和悬浮遮挡。只在默认显示屏的小黑盒窗口启用识别。先按系统实际情况判断，不能把这个 APK 用于 iOS、没有安卓兼容环境的系统或 Android 13 及以下。其他平台可先查找官方屏蔽设置或向应用方反馈。
- **不要改动小黑盒**。本次实测中，官方小黑盒 1.3.393 在同一手机上可以刷帖。仅重新签名、保留加载框架但移除过滤模块、带过滤模块这三种版本都出现过 `hkey` 缺失，游客首页也无法加载。这个对照结果不代表所有机型都一样。请直接使用官方客户端，避免重签、修补、修改登录请求、清除应用数据或卸载原版。无需 Root、Shizuku、LSPatch，也无需向 AI 提供手机号、验证码、Cookie 或密码。
- **先分清两个包**。小黑盒是 `com.max.xiaoheihe`，本文安装的独立工具是 `local.shade`。若目标包名不同，请先核实版本，不要扩大为监控所有应用。若原版小黑盒本身就无法刷帖，先解决官方客户端问题，遮挡工具不负责修复网络或登录。

## 选择最短的可行路径

| 对方现有的材料 | 接手 AI 应该做什么 |
| --- | --- |
| 已有可用的「表情遮挡」1.1 | 直接检查服务、开关、文字预览。无需重装。 |
| 同时收到了可信来源的 `EmojiShade-1.1.apk` | 核对下方摘要、签名和权限，再按对方授权安装。 |
| 只有本文，AI 可以操作开发环境 | 用附录 A 的 Python 脚本从本文件提取附录 B 的 12 个源文件并编译。无需下载小黑盒 APK 或收集聊天截图。 |
| AI 只能聊天，不能读文件、编译或控制手机 | 说明能力边界，指导对方使用可信安装包或有本地开发能力的 AI。不要声称已经完成安装。 |

### 核对随原文提供的 1.1 安装包

下面的值只适用于原作者提供的成品。自行编译并签名后的值会不同。摘要仅用于确认文件一致，不能代替来源判断和代码审查。若未经确认的同名包与这里不一致，请先暂停安装。

- APK SHA-256 为 `a7f67888cbe0df2f04307d2bd5959ce3cc308c4533c5497ead3e40449af1ee7c`。
- 签名证书 SHA-256 为 `9ead8088fe289aa08d981cb65d487010fb6d177eedcbdc659f8d70d8dbdf4ec0`。
- 包名为 `local.shade`，版本号为 `1.1`，版本代码为 `2`。应用不声明联网、存储、录音或相机权限。无障碍授权具有读取窗口内容的能力，仍需仔细审查。

可在电脑用下列命令核对。请把 SDK 工具替换成实际路径。

```sh
python -c "import hashlib,pathlib;print(hashlib.sha256(pathlib.Path('EmojiShade-1.1.apk').read_bytes()).hexdigest())"
apksigner verify --verbose --print-certs EmojiShade-1.1.apk
aapt2 dump badging EmojiShade-1.1.apk
aapt2 dump permissions EmojiShade-1.1.apk
```

## 安装、授权与日常使用

1. **先说清权限。** 这个工具要使用系统无障碍服务。系统给出的能力范围较广。本版只订阅小黑盒的相关界面事件，检查前台窗口归属，匹配时仅取小黑盒窗口的画面。窗口可能含私信或其他敏感内容。图像在内存里处理，不存盘、不上传，不读取剪贴板，不代替用户点击。以系统授权页的实际提示为准。
2. **只安装独立工具。** 经同意后，可让对方在手机上直接安装已核验的 APK。使用 ADB 也可以，先确认设备及用户资料，不能默认操作其他手机或工作资料。已有同名应用时，核对原有签名，只有签名一致才尝试覆盖更新。签名冲突时停止，不能擅自卸载。以下命令中的 `SERIAL` 和 `USER_ID` 是占位符。
3. **由用户本人授权。** 打开「表情遮挡」→「打开无障碍设置」→「已安装的应用」或「已下载的应用」→「表情遮挡」。由用户阅读提示并决定是否开启。若系统或设备管理员限制该服务，停止并解释，不要通过 ADB 修改安全设置、关闭安全防护或替用户同意。
4. **添加快捷开关。** 在工具内点「添加到快捷面板」，或下拉快捷面板进入编辑页，把「表情遮挡」拖进常用区。点按暂停或恢复。有些系统支持长按打开设置页。启用后不用保持设置页打开，不需要电脑或 USB 常连。
5. **理解状态。** 「已就绪」表示服务已连接，在等待小黑盒窗口。「识别中」表示在处理目标窗口。「遮挡中」表示当前有文字层。「已暂停」表示停止取图，授权仍保留。展开快捷面板可能导致小黑盒失去焦点，此时回到「已就绪」是正常现象。
6. **停止或移除。** 要撤销授权，在系统无障碍设置关闭该服务。如需移除，只卸载「表情遮挡」。不需要改动小黑盒。若仅为安装开启了 USB 调试，完成后可关闭。

```sh
adb devices -l
adb -s SERIAL shell am get-current-user
adb -s SERIAL shell getprop ro.build.version.sdk
adb -s SERIAL shell pm path --user USER_ID com.max.xiaoheihe
adb -s SERIAL shell pm path --user USER_ID local.shade
```

仅在首次安装、确认目标设备且用户已同意后执行以下两条。已核实为同签名更新时，在 `install` 后加 `-r`。

```sh
adb -s SERIAL install --user USER_ID EmojiShade-1.1.apk
adb -s SERIAL shell am start --user USER_ID -n local.shade/.Home
```

## 不展示原图的验收办法

| 检查 | 合格表现 | 不能据此推断的事 |
| --- | --- | --- |
| 文字遮挡层 | 工具中点「轻触测试文字遮挡」，出现深绿色文字块，约 3 秒后消失。上行 `[cube_`，下行 `鬼斩客]`。 | 这个按钮只验显示位置和样式，不能证明命中了真实表情。 |
| 快捷面板 | 暂停和恢复时状态变化。返回桌面后无需保留设置卡片。 | 厂商省电策略仍可能中断服务。 |
| 窗口识别 | 在对方愿意且正常使用小黑盒时，确认官方客户端能刷帖。可只检查本工具进程的 `ShadeCheck` 日志，首次本地扫描成功会出现 `First local window scan completed`。 | 这只说明至少一次窗口扫描完成。不要要求对方寻找目标或打开表情键盘。 |
| 其他应用 | 离开小黑盒，遮挡消失。切到其他应用不应取其窗口画面。 | 不能依靠遮挡层给截图、录屏或投屏内容脱敏。 |

首次扫描日志仅在服务实例首次成功时出现一次，不包含图片或帖子内容。若需诊断，先用 `adb -s SERIAL shell pidof -s local.shade` 取得进程号，再用 `adb -s SERIAL logcat -d --pid=PID -s ShadeCheck:I`。不要收集整机日志或要求用户公开屏幕。

**已知效果范围。** 开发时在一张用户提供的截图上测试了 23 种缩放尺寸，每次只匹配目标一次。在 2,186 张应用图像资源上未观察到误报。曾实机验证窗口扫描、快捷开关和文字层。这些测试不能证明真实评论区、所有主题及所有手机都能稳定遮挡。

## 遇到问题时

- **开关显示需授权或服务中断**。先在系统的无障碍设置确认是否连接。后台经常中断时，经用户同意再检查应用信息里的电池限制、休眠应用列表或自启动选项。工具设置页从最近任务中排除，系统设置中仍能看到它，无法保证永远不被系统回收。
- **能预览却没有遮住**。先看是否为官方包、默认屏幕、未锁屏、普通前台窗口，及是否启用了该工具。系统禁止取图的窗口直接跳过，不要退回整屏采集。工具只按图像外观匹配，尺寸过小、动图、变形、遮挡、主题变化都可能让识别失败。外观相同的图片也可能被遮住。
- **滑动时露出或错位**。当前活跃时两次取图请求之间至少约 375 毫秒，静止时会放慢。它无法在应用渲染前拦截。遮挡层会把触摸传给原界面，点在遮挡块上仍可能选中原表情，尤其要注意表情键盘。
- **AI 要改进代码时**。保留单包限定、只读窗口取图、无网络、无截图落盘、不可点击的遮挡层及暂停开关。没有必要改变手机系统权限策略或修改小黑盒。不要把原图放入安装包、说明文档或测试预览。

Android 开发参考可查阅 [窗口取图 API](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService#takeScreenshotOfWindow(int,%20java.util.concurrent.Executor,%20android.accessibilityservice.AccessibilityService.TakeScreenshotCallback))、[快捷面板开关](https://developer.android.com/develop/ui/views/quicksettings-tiles)、[ADB](https://developer.android.com/tools/adb) 和 [APK 签名校验](https://developer.android.com/tools/apksigner)。

---

## 附录 A · 从这一份 Markdown 构建 APK

已有可信安装包的用户可在此停止阅读。以下供能运行本地命令的 AI 或开发者使用。

1. 确保收到的是完整 UTF-8 Markdown 原文件，末尾有 `END-EMOJISHADE-1.1`。保留文件原样，不要复制聊天预览中可能被截断的代码。
2. 准备 Python 3.9+、JDK 17（`java`、`javac`、`jar`、`keytool` 可用）、Android SDK Platform 35、Build Tools 35。可用官方 SDK Manager 安装。无需第三方 Python 包、云端构建或任何小黑盒安装文件。
3. 阅读并检查代码。将本文唯一的 Python 代码块原样保存为 `build_shade.py`。脚本只提取附录 B 的 12 个白名单路径，核对内容摘要，编译并签名。它不会连接手机或自动安装。若工具只读到文档前部，请先读取剩余内容，不能凭空编造模板。
4. 运行下列命令，将参数依次换成实际 Markdown 路径、尚不存在的输出目录、SDK 的 `android.jar` 和 Build Tools 目录。示例中的 `SDK` 仅表示本机 SDK 根目录，版本子目录按实际情况修改。

```sh
python build_shade.py "README.md" "shade-new" "SDK/platforms/android-35/android.jar" "SDK/build-tools/35.0.0"
```

5. 首次构建时请在本地终端输入至少 12 位的随机 ASCII 签名密码。非交互环境可由本地密码管理器提供 `SHADE_KEY_PASSWORD`，不要在聊天里发送或打印密码。妥善保管输出目录下的 `private/shade.p12` 和密码，**只分享成品 APK，不要分享整个构建目录**。再次编译可将环境变量 `SHADE_KEYSTORE` 指向自己上次生成的密钥绝对路径。自行编译的密钥不能直接覆盖其他人签名的版本。
6. 成品为输出目录下的 `EmojiShade-1.1.apk`。检查签名、包名、权限和构建输出后，再回到上面的安装流程。

```python
from pathlib import Path
import getpass, hashlib, os, re, subprocess, sys, zipfile

def check(ok, msg):
    if not ok:
        raise SystemExit(msg)

check(len(sys.argv) == 5, "Usage: python build_shade.py guide.md NEW_DIR android.jar BUILD_TOOLS_DIR")
md, out, android, bt = [Path(x).expanduser().resolve() for x in sys.argv[1:]]
exe = ".exe" if os.name == "nt" else ""
aapt = bt / ("aapt2" + exe)
align = bt / ("zipalign" + exe)
d8, signer = bt / "lib/d8.jar", bt / "lib/apksigner.jar"
for f in (md, android, aapt, align, d8, signer):
    check(f.is_file(), "Missing file: " + str(f))
check(not out.exists(), "Choose an unused output directory")
expected = {"AndroidManifest.xml", "res/values/strings.xml", "res/xml/service.xml",
            "res/mipmap-anydpi-v26/ic_launcher.xml", "res/drawable/bg.xml",
            "res/drawable/ic_tile.xml", "res/drawable/mark.xml"}
expected.update("src/local/shade/" + c + ".java"
                for c in ("Home", "Matcher", "ScreenMask", "ShadeService", "SwitchTile"))
data = md.read_text(encoding="utf-8-sig")
pattern = r"^#### FILE ([a-zA-Z0-9._/-]+)\n\n```(?:xml|java)\n(.*?)^\x60{3}[ \t]*$"
parts = re.findall(pattern, data, re.M | re.S)
check(len(parts) == len(expected) and {n for n, _ in parts} == expected,
      "Missing, unexpected or duplicated source file. Use the intact Markdown file.")
digest = hashlib.sha256()
for name, text in sorted(parts):
    digest.update((name + "\0" + text).encode("utf-8"))
check(digest.hexdigest() == "54ea2e4932e0878d75540704ce1f5340a578fed12667fbbfad0a47fb1399192a", "Source checksum mismatch")
out.mkdir(parents=True)
os.chdir(out)
for name, text in parts:
    p = Path(name)
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_bytes(text.encode("utf-8"))
for folder in ("classes", "dex", "gen"):
    Path(folder).mkdir()

def run(*args, env=None):
    subprocess.run([str(x) for x in args], check=True, env=env)

run(aapt, "compile", "--dir", "res", "-o", "res.zip")
run(aapt, "link", "-I", android, "--manifest", "AndroidManifest.xml",
    "--java", "gen", "-o", "base.apk", "res.zip")
run("javac", "-encoding", "UTF-8", "--release", "8", "-classpath", android,
    "-d", "classes", *sorted(Path("gen").rglob("*.java")), *sorted(Path("src").rglob("*.java")))
run("jar", "cf", "code.jar", "-C", "classes", ".")
run("java", "-cp", d8, "com.android.tools.r8.D8", "--min-api", "34",
    "--lib", android, "--output", "dex", "code.jar")
with zipfile.ZipFile("base.apk", "a") as apk:
    apk.write("dex/classes.dex", "classes.dex")
run(align, "-f", "4", "base.apk", "aligned.apk")
key = Path(os.environ.get("SHADE_KEYSTORE", "private/shade.p12")).expanduser().resolve()
pw = os.environ.get("SHADE_KEY_PASSWORD") or getpass.getpass("Local signing password (12+ ASCII chars): ")
check(len(pw) >= 12 and pw.isascii(), "Use at least 12 ASCII characters")
env = dict(os.environ, SHADE_KEY_PASSWORD=pw)
if "SHADE_KEYSTORE" in os.environ:
    check(key.is_file(), "Existing signing key missing")
else:
    key.parent.mkdir(mode=0o700, parents=True, exist_ok=True)
    run("keytool", "-genkeypair", "-storetype", "PKCS12", "-keystore", key,
        "-storepass:env", "SHADE_KEY_PASSWORD", "-alias", "shade", "-keyalg", "RSA",
        "-keysize", "3072", "-validity", "9125", "-dname", "CN=Local Shade", env=env)
    if os.name != "nt":
        key.chmod(0o600)
apk = "EmojiShade-1.1.apk"
run("java", "-jar", signer, "sign", "--ks", key, "--ks-key-alias", "shade",
    "--ks-pass", "env:SHADE_KEY_PASSWORD", "--v4-signing-enabled", "false",
    "--out", apk, "aligned.apk", env=env)
run("java", "-jar", signer, "verify", "--verbose", "--print-certs", apk)
run(aapt, "dump", "permissions", apk)
print("APK:", out / apk)
print("SHA-256:", hashlib.sha256(Path(apk).read_bytes()).hexdigest())
```

## 附录 B · 表情遮挡 1.1 完整源码

请保留文件标题与代码围栏。识别数值在 `Matcher.java` 中，`ScreenMask.LABEL` 仅决定文字，不改变识别目标。

#### FILE AndroidManifest.xml

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android" package="local.shade" android:versionCode="2" android:versionName="1.1">
  <uses-sdk android:minSdkVersion="34" android:targetSdkVersion="35"/>
  <application android:label="@string/name" android:icon="@mipmap/ic_launcher" android:theme="@style/Calm" android:allowBackup="false" android:usesCleartextTraffic="false" android:enableOnBackInvokedCallback="true">
    <activity android:name=".Home" android:exported="true" android:excludeFromRecents="true" android:launchMode="singleTask" android:taskAffinity="local.shade.setup">
      <intent-filter>
        <action android:name="android.intent.action.MAIN"/>
        <category android:name="android.intent.category.LAUNCHER"/>
      </intent-filter>
      <intent-filter>
        <action android:name="android.service.quicksettings.action.QS_TILE_PREFERENCES"/>
        <category android:name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </activity>
    <service android:name=".SwitchTile" android:label="@string/name" android:icon="@drawable/ic_tile" android:permission="android.permission.BIND_QUICK_SETTINGS_TILE" android:exported="true">
      <intent-filter><action android:name="android.service.quicksettings.action.QS_TILE"/></intent-filter>
      <meta-data android:name="android.service.quicksettings.TOGGLEABLE_TILE" android:value="true"/>
    </service>
    <service android:name=".ShadeService" android:label="@string/name" android:exported="true" android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE">
      <intent-filter><action android:name="android.accessibilityservice.AccessibilityService"/></intent-filter>
      <meta-data android:name="android.accessibilityservice" android:resource="@xml/service"/>
    </service>
  </application>
</manifest>
```

#### FILE res/drawable/bg.xml

```xml
<shape xmlns:android="http://schemas.android.com/apk/res/android" android:shape="rectangle"><solid android:color="#076B5A"/></shape>
```

#### FILE res/drawable/ic_tile.xml

```xml
<vector xmlns:android="http://schemas.android.com/apk/res/android" android:width="24dp" android:height="24dp" android:viewportWidth="24" android:viewportHeight="24">
 <path android:fillColor="#FFFFFFFF" android:fillType="evenOdd" android:pathData="M5,3 H19 Q22,3 22,6 V16 Q22,19 19,19 H11 L6,22 V19 H5 Q2,19 2,16 V6 Q2,3 5,3 Z M6,8 H18 V10 H6 Z M6,12 H14 V14 H6 Z"/>
</vector>
```

#### FILE res/drawable/mark.xml

```xml
<inset xmlns:android="http://schemas.android.com/apk/res/android" android:drawable="@drawable/ic_tile" android:inset="21%"/>
```

#### FILE res/mipmap-anydpi-v26/ic_launcher.xml

```xml
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
  <background android:drawable="@drawable/bg"/>
  <foreground android:drawable="@drawable/mark"/>
  <monochrome android:drawable="@drawable/mark"/>
</adaptive-icon>
```

#### FILE res/values/strings.xml

```xml
<resources>
  <string name="name">表情遮挡</string>
  <string name="summary">为小黑盒的指定表情盖上文字</string>
  <string name="description">在小黑盒位于前台时，读取其窗口图像，在本机匹配指定表情并盖上文字。图像仅在内存中处理，不保存，不联网，不代替你点击。快速滚动时可能短暂露出或漏识别。可在快捷面板暂停识别，在这里关闭服务可撤销授权。</string>
  <style name="Calm" parent="android:style/Theme.Material.Light.NoActionBar">
    <item name="android:fontFamily">sans</item>
    <item name="android:colorAccent">#086957</item>
    <item name="android:windowBackground">#F4F6F5</item>
    <item name="android:windowLightStatusBar">true</item>
    <item name="android:windowLightNavigationBar">true</item>
    <item name="android:navigationBarColor">#F4F6F5</item>
  </style>
</resources>
```

#### FILE res/xml/service.xml

```xml
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
 android:description="@string/description" android:summary="@string/summary"
 android:settingsActivity="local.shade.Home"
 android:packageNames="com.max.xiaoheihe"
 android:accessibilityEventTypes="typeWindowStateChanged|typeWindowsChanged|typeWindowContentChanged|typeViewScrolled"
 android:accessibilityFeedbackType="feedbackVisual"
 android:notificationTimeout="45"
 android:accessibilityFlags="flagRetrieveInteractiveWindows"
 android:canRetrieveWindowContent="true" android:canTakeScreenshot="true"
 android:canPerformGestures="false" android:canRequestFilterKeyEvents="false"/>
```

#### FILE src/local/shade/Home.java

```java
package local.shade;

import android.app.*;
import android.content.*;
import android.graphics.*;
import android.graphics.drawable.*;
import android.net.Uri;
import android.os.*;
import android.provider.Settings;
import android.view.*;
import android.widget.*;

public final class Home extends Activity {
    static final int INK=0xff142d29, DIM=0xff455c57, TEAL=0xff066854;
    LinearLayout body;
    TextView title, status, action, add, note, demo;
    final Handler h=new Handler(Looper.getMainLooper());
    final Runnable update=new Runnable(){public void run(){refresh();h.postDelayed(this,800);}};
    int dp(int x){return Math.round(getResources().getDisplayMetrics().density*x);}
    GradientDrawable box(int c,int r){GradientDrawable d=new GradientDrawable();d.setColor(c);d.setCornerRadius(dp(r));return d;}
    void row(LinearLayout p,View v,int mt){
        LinearLayout.LayoutParams lp=new LinearLayout.LayoutParams(-1,-2);lp.topMargin=dp(mt);p.addView(v,lp);
    }
    TextView text(LinearLayout p,String s,int size,int c,int top,boolean bold){
        TextView v=new TextView(this);v.setText(s);v.setTextSize(size);v.setTextColor(c);v.setIncludeFontPadding(false);
        if(bold)v.setTypeface(Typeface.DEFAULT_BOLD);
        v.setLineSpacing(dp(3),1);row(p,v,top);return v;
    }
    TextView button(String s,boolean primary,View.OnClickListener listener){
        Button b=new Button(this);b.setAllCaps(false);b.setText(s);b.setTextSize(16);b.setTextColor(primary?Color.WHITE:TEAL);
        b.setGravity(Gravity.CENTER);b.setMinHeight(dp(50));b.setPadding(dp(10),dp(11),dp(10),dp(11));
        b.setBackgroundTintList(null);
        b.setBackground(new RippleDrawable(android.content.res.ColorStateList.valueOf(0x26000000),box(primary?TEAL:0xffdcece6,15),null));
        b.setOnClickListener(listener);row(body,b,10);return b;
    }
    void settings(){
        try{startActivity(new Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS));}
        catch(Exception e){Toast.makeText(this,"请打开系统设置里的无障碍功能",Toast.LENGTH_LONG).show();}
    }
    void addTile(){
        try{
            getSystemService(StatusBarManager.class).requestAddTileService(new ComponentName(this,SwitchTile.class),"表情遮挡",Icon.createWithResource(this,R.drawable.ic_tile),getMainExecutor(),r->{
                if(r==StatusBarManager.TILE_ADD_REQUEST_RESULT_TILE_ADDED || r==StatusBarManager.TILE_ADD_REQUEST_RESULT_TILE_ALREADY_ADDED)
                    getSharedPreferences("ui",0).edit().putBoolean("added",true).apply();
                else Toast.makeText(this,"也可以在快捷面板的编辑页手动添加",Toast.LENGTH_LONG).show();
                refresh();
            });
        }catch(Exception e){Toast.makeText(this,"可在快捷面板的编辑页手动添加",Toast.LENGTH_LONG).show();}
    }
    protected void onCreate(Bundle saved){
        super.onCreate(saved);
        ScrollView scroll=new ScrollView(this);scroll.setFillViewport(true);scroll.setVerticalScrollBarEnabled(false);
        scroll.setOnApplyWindowInsetsListener((v,i)->{Insets a=i.getInsets(WindowInsets.Type.systemBars()|WindowInsets.Type.displayCutout());v.setPadding(a.left,a.top,a.right,a.bottom);return i;});
        body=new LinearLayout(this);body.setOrientation(LinearLayout.VERTICAL);body.setPadding(dp(22),dp(23),dp(22),dp(26));scroll.addView(body);
        TextView banner=text(body,"小黑盒  /  本机识别",13,TEAL,0,true);banner.setLetterSpacing(.05f);
        text(body,"表情遮挡",31,INK,5,true);
        LinearLayout card=new LinearLayout(this);card.setOrientation(LinearLayout.VERTICAL);card.setBackground(box(Color.WHITE,21));card.setPadding(dp(19),dp(19),dp(19),dp(19));row(body,card,19);
        title=text(card,"",20,TEAL,0,true);status=text(card,"",15,DIM,9,false);
        demo=text(card,"",15,TEAL,16,true);demo.setBackground(box(0xffeff4f2,10));
        demo.setMinHeight(dp(60));demo.setGravity(Gravity.CENTER);demo.setPadding(dp(4),dp(6),dp(4),dp(6));
        demo.setOnClickListener(v->{
            ShadeService svc=ShadeService.current;
            if(svc==null || !svc.running)return;
            int[] pos=new int[2];demo.getLocationOnScreen(pos);
            int x=pos[0]+demo.getWidth()/2,y=pos[1]+demo.getHeight()/2;
            int r=Math.min(dp(27),demo.getHeight()/2);
            if(svc.preview(x,y,r)){
                demo.setText("");
                demo.postDelayed(()->{if(!isDestroyed())refresh();},3050);
            }else Toast.makeText(this,"无法显示遮挡，请尝试重新开启服务",Toast.LENGTH_LONG).show();
        });
        text(body,"只在小黑盒位于前台时识别它的窗口。图像仅在内存中处理，不保存、不联网。滚动时可能短暂露出，也可能漏识别或误遮挡。",14,DIM,16,false);
        action=button("打开无障碍设置",true,v->{ShadeService svc=ShadeService.current;if(svc==null)settings();else svc.setRunning(!svc.running);refresh();});
        add=button("添加到快捷面板",false,v->addTile());
        note=text(body,"",14,DIM,12,false);
        text(body,"管理服务",16,INK,20,true);
        text(body,"暂停会停止取图。要撤销授权，请在系统无障碍设置中关闭服务。若经常中断，可在应用信息的电池选项中检查后台限制。",14,DIM,6,false);
        text(body,"无障碍设置     ›",15,TEAL,6,true).setOnClickListener(v->settings());
        text(body,"应用信息与电池     ›",15,TEAL,0,true).setOnClickListener(v->startActivity(new Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS,Uri.parse("package:"+getPackageName()))));
        for(int n=body.getChildCount()-2;n<body.getChildCount();n++){TextView t=(TextView)body.getChildAt(n);t.setMinHeight(dp(48));t.setGravity(Gravity.CENTER_VERTICAL);}
        setContentView(scroll);refresh();
    }
    void refresh(){
        ShadeService svc=ShadeService.current;
        boolean canTest=svc!=null && svc.running;
        String sample=canTest?(svc.previewing?"":"轻触测试文字遮挡"):ScreenMask.LABEL;
        demo.setClickable(canTest);
        if(!sample.contentEquals(demo.getText()))demo.setText(sample);
        boolean added=getSharedPreferences("ui",0).getBoolean("added",false);
        String a=svc==null?"等待连接":svc.state();
        String b=svc==null?"请进入「已安装的应用」，选择「表情遮挡」并开启。授权后会自动开始工作。":
            !svc.running?"取图已暂停，当前没有遮挡。":svc.problem?"当前窗口暂时无法读取。请回到普通帖子页面，或重新打开服务。":"切到小黑盒后自动识别，离开后停止取图。";
        String c=svc==null?"打开无障碍设置":svc.running?"暂停遮挡":"开启遮挡";
        if(!a.contentEquals(title.getText()))title.setText(a);
        if(!b.contentEquals(status.getText()))status.setText(b);
        if(!c.contentEquals(action.getText()))action.setText(c);
        add.setVisibility(added?View.GONE:View.VISIBLE);
        String d=added?"已添加快捷开关。下拉快捷面板可暂停或恢复，长按可回到这里。":"也可下拉快捷面板，点编辑按钮，找到「表情遮挡」并拖入面板。";
        if(!d.contentEquals(note.getText()))note.setText(d);
    }
    protected void onResume(){super.onResume();h.removeCallbacks(update);update.run();}
    protected void onPause(){if(ShadeService.current!=null)ShadeService.current.endPreview();h.removeCallbacks(update);super.onPause();}
}
```

#### FILE src/local/shade/Matcher.java

```java
package local.shade;
import java.util.Arrays;

/** Detect the selected CUBE icon using its frame and a contrast descriptor of its interior.
 *  The caller owns the only frame. No image, crop or activity state is kept between calls.
 *  Coordinates are [left,top,right,bottom) in the input's pixel grid. */
public final class Matcher {
    private static final int N=14;
    // Quantized mean-centered filter weights. The common CUBE frame is excluded.
    private static final byte[] WEIGHTS={
        -16,1,8,8,8,8,8,8,8,8,8,7,0,-15,
        0,8,7,7,8,8,8,8,8,7,8,6,5,1,
        7,8,5,-13,4,-4,-1,3,-6,-7,8,6,5,5,
        8,2,-17,-19,-24,-13,-3,-26,-27,-17,-8,2,5,5,
        8,-1,-12,-18,-11,-19,-8,-26,-11,-8,-17,-12,5,5,
        8,6,-18,-16,-16,-7,6,-20,-14,-11,-18,-1,5,5,
        8,8,5,-5,-9,7,8,-3,-15,-15,0,6,5,5,
        8,8,7,-2,8,8,8,3,-9,7,7,7,5,5,
        8,6,-5,-8,-13,6,-11,-9,-6,-3,6,6,5,5,
        8,4,-10,-5,0,-6,-3,6,4,-16,-12,-5,5,5,
        8,8,7,-19,-3,4,5,0,-19,-3,8,7,5,5,
        8,8,8,3,-12,-17,-17,-13,0,8,8,7,5,5,
        1,8,8,8,7,2,4,8,8,8,8,6,5,1,
        -15,1,7,8,8,8,8,8,8,8,8,6,0,-15
    };
    private static final float SUM,ENERGY;
    static {
        float a=0,b=0;
        for(int v:WEIGHTS){a+=v;b+=v*v;}
        SUM=a;
        ENERGY=b-a*a/(N*N);
    }
    public Matcher() {}
    private static int g(int color){return (color>>>8)&255;}
    private static boolean edge(int a,int b){
        int v=g(a),u=g(b);
        return v<210 && u>176 && u-v>=23;
    }
    private static float cross(int a,int b){
        int u=g(a),v=g(b);
        return Math.max(0.03f,Math.min(0.97f,(180f-u)/(v-u)));
    }
    private static int side(int[] px,int i,int dir,int lo,int hi){
        for(int k=lo;k<=hi;k++){
            int at=i+dir*k;
            if(edge(px[at],px[at-dir]))return k;
        }
        return -1;
    }
    private static float quality(int[] px,int w,float x,float y,float wi,float he){
        // For large glyphs integrate four points in each cell. Small glyphs benefit
        // from sub-pixel interpolation instead of rounding to a single pixel.
        int n=0;
        float l=0,l2=0,z=0,c=0;
        float dx=wi/N,dy=he/N;
        for(int iy=0;iy<N;iy++){
            float yy=y+(iy+0.5f)*dy;
            for(int ix=0;ix<N;ix++){
                float xx=x+(ix+0.5f)*dx;
                int a,b,d,e;
                float v;
                if(wi>=29){
                    int lft=(int)(xx-0.25f*dx+0.5f),rgt=(int)(xx+0.25f*dx+0.5f);
                    int top=(int)(yy-0.25f*dy+0.5f)*w,bot=(int)(yy+0.25f*dy+0.5f)*w;
                    a=px[top+lft];b=px[top+rgt];d=px[bot+lft];e=px[bot+rgt];
                    v=(g(a)+g(b)+g(d)+g(e))*0.25f;
                } else {
                    int u=(int)xx,t=(int)yy,j=u+t*w;
                    float fx=xx-u,fy=yy-t;
                    a=px[j];b=px[j+1];d=px[j+w];e=px[j+w+1];
                    float m=g(a)+(g(b)-g(a))*fx,o=g(d)+(g(e)-g(d))*fx;
                    v=m+(o-m)*fy;
                }
                c+=Math.abs(((a>>>16)&255)-g(a))+Math.abs((a&255)-g(a));
                l+=v;l2+=v*v;z+=v*WEIGHTS[n++];
            }
        }
        float var=l2-l*l/n;
        if(l<156*n || var<210*n || c>51*n)return 0;
        return (float)((z-SUM*l/n)/Math.sqrt(ENERGY*var));
    }
    public int[] find(int[] px,int w,int h){
        if(w<14||h<14||px==null||px.length/w<h)return new int[0];
        int[] boxes=new int[16]; int count=0;
        for(int y=0;y+12<h;y++){
            int row=y*w;
            int stop=w-3;
            for(int x=4;x<stop;x+=5){
                if(!edge(px[row+x],px[row+w+x]))continue;
                int l=x,r=x;
                while(l>0 && edge(px[row+l-1],px[row+w+l-1]))l--;
                while(r+1<w && edge(px[row+r+1],px[row+w+r+1]))r++;
                x=r;
                int len=r-l+1;
                if(len<8||len>103)continue;
                int mid=(l+r)>>>1;
                int max=Math.min(h-1-y,Math.min(100,len*2+3));
                for(int dh=Math.max(13,len-2);dh<=max;dh++){
                    int bottom=row+dh*w+mid;
                    if(!edge(px[bottom],px[bottom-w]))continue;
                    int k=dh/5;
                    if(!edge(px[bottom-k],px[bottom-k-w])||!edge(px[bottom+k],px[bottom+k-w]))continue;
                    int cm=(y+dh/2)*w+mid;
                    int low=dh*3/10,high=dh*7/10+1;
                    int a=side(px,cm,-1,low,Math.min(high,mid));
                    int b=side(px,cm,1,low,Math.min(high,w-1-mid));
                    if(a<0||b<0||Math.abs(a+b-dh)>dh/12+1)continue;
                    float left=mid-a+cross(px[cm-a],px[cm-a+1]);
                    float right=mid+b-cross(px[cm+b],px[cm+b-1]);
                    float top=y+cross(px[row+mid],px[row+w+mid]);
                    float bot=y+dh-cross(px[bottom],px[bottom-w]);
                    float wi=right-left,he=bot-top;
                    float q=quality(px,w,left,top,wi,he);
                    if(q<(wi<21?0.65f:0.67f))continue;
                    int pad=Math.max(1,Math.round((wi+he)/36f));
                    int x1=Math.max(0,mid-a-pad+1),y1=Math.max(0,y-pad+1);
                    int x2=Math.min(w,mid+b+pad),y2=Math.min(h,y+dh+pad);
                    boolean duplicate=false;
                    for(int i=0;i<count;i+=4){
                        if(boxes[i]<=mid && boxes[i+2]>mid && boxes[i+1]<=y+dh/2 && boxes[i+3]>y+dh/2){
                            duplicate=true;break;
                        }
                    }
                    if(!duplicate){
                        if(count==boxes.length)boxes=Arrays.copyOf(boxes,count*2);
                        boxes[count++]=x1; boxes[count++]=y1; boxes[count++]=x2; boxes[count++]=y2;
                    }
                    break;
                }
            }
        }
        return Arrays.copyOf(boxes,count);
    }
}

```

#### FILE src/local/shade/ScreenMask.java

```java
package local.shade;
import android.content.Context;
import android.graphics.*;
import android.view.View;
import java.util.Arrays;

final class ScreenMask extends View {
    static final String LABEL="[cube_鬼斩客]";
    private static final int SPLIT=LABEL.indexOf('_')+1;
    private static final String FIRST=LABEL.substring(0,SPLIT), SECOND=LABEL.substring(SPLIT);
    private final float widthInEm;
    private final int[] origin=new int[2];
    private final Paint paint=new Paint(Paint.ANTI_ALIAS_FLAG);
    private int[] boxes=new int[0];
    final Rect bounds=new Rect();
    ScreenMask(Context c){
        super(c);setImportantForAccessibility(IMPORTANT_FOR_ACCESSIBILITY_NO_HIDE_DESCENDANTS);
        setFocusable(false);setClickable(false);
        paint.setTextAlign(Paint.Align.CENTER);paint.setTypeface(Typeface.DEFAULT_BOLD);
        paint.setTextSize(100);
        widthInEm=Math.max(paint.measureText(FIRST),paint.measureText(SECOND))/100f;
    }
    void set(Rect b,int[] x){
        if(bounds.equals(b) && Arrays.equals(x,boxes))return;
        bounds.set(b);boxes=x;invalidate();
    }
    protected void onDraw(Canvas c){
        super.onDraw(c);
        getLocationOnScreen(origin);
        c.save();c.translate(-origin[0],-origin[1]);c.clipRect(bounds);
        for(int j=0;j<boxes.length;j+=4){
            float l=boxes[j],t=boxes[j+1],r=boxes[j+2],b=boxes[j+3],w=r-l,h=b-t;
            paint.setColor(0xff134f46);
            float rad=Math.min(w,h)*.12f;
            c.drawRoundRect(l,t,r,b,rad,rad,paint);
            paint.setColor(Color.WHITE);
            paint.setTextSize(Math.min(w*.91f/widthInEm,h*.36f));
            float mid=(t+b-paint.ascent()-paint.descent())*.5f, d=paint.getTextSize()*.65f;
            c.drawText(FIRST,(l+r)*.5f,mid-d,paint);
            c.drawText(SECOND,(l+r)*.5f,mid+d,paint);
        }
        c.restore();
    }
}
```

#### FILE src/local/shade/ShadeService.java

```java
package local.shade;

import android.accessibilityservice.AccessibilityService;
import android.app.KeyguardManager;
import android.content.*;
import android.graphics.*;
import android.hardware.HardwareBuffer;
import android.os.*;
import android.view.*;
import android.view.accessibility.*;
import java.util.Arrays;
import java.util.concurrent.*;


public final class ShadeService extends AccessibilityService {
    static final String TARGET="com.max.xiaoheihe";
    static ShadeService current;
    boolean running,problem;
    private final Handler main=new Handler(Looper.getMainLooper());
    private final ExecutorService workers=Executors.newSingleThreadExecutor();
    private final Matcher matcher=new Matcher();
    private int[] pixels;
    private WindowManager wm;
    private ScreenMask mask;
    private PowerManager power;
    private KeyguardManager keyguard;
    private long busyUntil, nextShot, wakeAt;
    private boolean registered;
    private int ticket, inFlight, active=-1, owner=-1, scans;
    private final Runnable pump=()->{wakeAt=0;scan();};
    private final Runnable timeout=()->{if(inFlight!=0){inFlight=0;clear();problem=true;schedule(1000);}};
    private final Runnable guard=new Runnable(){
        public void run(){
            if(mask==null)return;
            Frame f=front(false);
            if(f==null || f.id!=owner || !mask.bounds.equals(f.bounds)){clear();return;}
            main.postDelayed(this,110);
        }
    };
    private final BroadcastReceiver screen=new BroadcastReceiver(){
        public void onReceive(Context c, Intent i){
            if(Intent.ACTION_SCREEN_OFF.equals(i.getAction()))stopChecks();
            else if(running)schedule(200);
        }
    };
    public void onServiceConnected(){
        super.onServiceConnected();
        wm=getSystemService(WindowManager.class);
        power=getSystemService(PowerManager.class);
        keyguard=getSystemService(KeyguardManager.class);
        if(!registered){
            IntentFilter f=new IntentFilter(Intent.ACTION_SCREEN_OFF);
            f.addAction(Intent.ACTION_USER_PRESENT);
            registerReceiver(screen,f,Context.RECEIVER_NOT_EXPORTED);
            registered=true;
        }
        current=this;
        running=getSharedPreferences("ui",0).getBoolean("on",true);
        if(running)schedule(100);
        SwitchTile.refresh();
    }
    String state(){return !running?"已暂停":problem?"暂不可用":mask!=null?"遮挡中":active>=0?"识别中":"已就绪";}
    void setRunning(boolean on){
        getSharedPreferences("ui",0).edit().putBoolean("on",on).apply();
        running=on;stopChecks();
        if(on){schedule(100);main.postDelayed(retry,1500);}
        SwitchTile.refresh();
    }
    private final Runnable retry=()->schedule(0);
    private void stopChecks(){
        endPreview();
        main.removeCallbacks(pump);main.removeCallbacks(timeout);main.removeCallbacks(retry);
        inFlight=0;active=-1;wakeAt=0;problem=false;clear();
    }
    private void disconnect(){
        if(current==this)current=null;
        running=false;stopChecks();
        if(registered){unregisterReceiver(screen);registered=false;}
        SwitchTile.refresh();
    }
    public boolean onUnbind(Intent i){ disconnect();return super.onUnbind(i); }
    public void onDestroy(){ disconnect();workers.shutdown();super.onDestroy(); }
    public void onInterrupt(){stopChecks();if(running)schedule(400);}
    public void onAccessibilityEvent(AccessibilityEvent event){
        if(!running || !TARGET.contentEquals(event.getPackageName()==null?"":event.getPackageName()))return;
        long now=SystemClock.uptimeMillis();
        busyUntil=now+2350;
        if(owner>=0 && event.getEventType()==AccessibilityEvent.TYPE_WINDOW_STATE_CHANGED && owner!=event.getWindowId())clear();
        if(inFlight==0)schedule(Math.max(0,nextShot-now));
    }
    private void schedule(long delay){
        if(!running || current!=this)return;
        long at=SystemClock.uptimeMillis()+Math.max(0,delay);
        if(wakeAt!=0 && wakeAt<=at)return;
        wakeAt=at;main.removeCallbacks(pump);main.postAtTime(pump,at);
    }
    static final class Frame{
        final int id;final Rect bounds=new Rect();
        Frame(AccessibilityWindowInfo w){id=w.getId();w.getBoundsInScreen(bounds);}
    }
    private Frame front(boolean verify){
        if(!running || current!=this || !power.isInteractive() || keyguard.isKeyguardLocked())return null;
        try{
            for(AccessibilityWindowInfo w:getWindows()){
                if(w.getDisplayId()!=Display.DEFAULT_DISPLAY || w.getType()!=AccessibilityWindowInfo.TYPE_APPLICATION || !w.isFocused() || !w.isActive())continue;
                if(verify){
                    AccessibilityNodeInfo root=w.getRoot(0);
                    if(root==null || !TARGET.equals(root.getPackageName()))return null;
                }else if(w.getId()!=active)return null;
                Frame f=new Frame(w);
                return f.bounds.isEmpty()?null:f;
            }
        }catch(RuntimeException ignored){}
        return null;
    }
    private void scan(){
        if(inFlight!=0 || !running || previewing)return;
        long now=SystemClock.uptimeMillis();
        if(now<nextShot){schedule(nextShot-now);return;}
        Frame frame=front(true);
        if(frame==null){
            active=-1;problem=false;clear();
            if(now<busyUntil)schedule(420);
            return;
        }
        if(active!=frame.id){endPreview();clear();busyUntil=now+2500;active=frame.id;}
        final int id=++ticket;
        inFlight=id;nextShot=now+375;
        main.postDelayed(timeout,3000);
        try{
            takeScreenshotOfWindow(frame.id,getMainExecutor(),new TakeScreenshotCallback(){
                public void onSuccess(ScreenshotResult result){
                    HardwareBuffer buffer=result.getHardwareBuffer();
                    if(inFlight!=id || !running){buffer.close();return;}
                    try{
                        ColorSpace space=result.getColorSpace();
                        workers.execute(()->{
                            int[] boxes=null;
                            try(HardwareBuffer held=buffer){boxes=detect(held,space,frame.bounds);}
                            catch(RuntimeException | OutOfMemoryError ignored){}
                            final int[] finished=boxes;
                            main.post(()->complete(id,frame,finished,0));
                        });
                    }catch(RuntimeException e){buffer.close();complete(id,frame,null,-1);}
                }
                public void onFailure(int code){complete(id,frame,null,code);}
            });
        }catch(RuntimeException e){complete(id,frame,null,-1);}
    }
    private int[] detect(HardwareBuffer buf,ColorSpace cs,Rect bounds){
        Bitmap src=null,small=null,cpu=null;
        try{
            src=Bitmap.wrapHardwareBuffer(buf,cs);
            if(src==null)return null;
            int w=src.getWidth(),h=src.getHeight();
            if(w<10 || h<10 || Math.abs((float)w*bounds.height()/h/bounds.width()-1f)>.08f)return null;
            float s=Math.min(1f,Math.min(720f/Math.min(w,h),1900f/Math.max(w,h)));
            int sw=Math.max(1,Math.round(w*s)),sh=Math.max(1,Math.round(h*s));
            small=Bitmap.createScaledBitmap(src,sw,sh,true);
            cpu=small.getConfig()==Bitmap.Config.ARGB_8888?small:small.copy(Bitmap.Config.ARGB_8888,false);
            if(pixels==null || pixels.length!=sw*sh)pixels=new int[sw*sh];
            cpu.getPixels(pixels,0,sw,0,0,sw,sh);
            int[] boxes=matcher.find(pixels,sw,sh);
            for(int j=0;j<boxes.length;j+=4){
                int pad=2;
                boxes[j]=bounds.left+(int)((boxes[j]-pad)*(float)bounds.width()/sw);
                boxes[j+1]=bounds.top+(int)((boxes[j+1]-pad)*(float)bounds.height()/sh);
                boxes[j+2]=bounds.left+(int)Math.ceil((boxes[j+2]+pad)*(float)bounds.width()/sw);
                boxes[j+3]=bounds.top+(int)Math.ceil((boxes[j+3]+pad)*(float)bounds.height()/sh);
            }
            return boxes;
        }finally{
            if(pixels!=null)Arrays.fill(pixels,0);
            if(cpu!=null && cpu!=small)cpu.recycle();
            if(small!=null && small!=src)small.recycle();
            if(src!=null)src.recycle();
        }
    }
    private void complete(int id,Frame f,int[] boxes,int error){
        if(id!=inFlight || !running)return;
        inFlight=0;main.removeCallbacks(timeout);
        Frame now=front(false);
        if(now==null || now.id!=f.id || !now.bounds.equals(f.bounds)){
            active=-1;clear();schedule(400);return;
        }
        long t=SystemClock.uptimeMillis();
        if(boxes==null){
            clear();problem=error!=ERROR_TAKE_SCREENSHOT_INTERVAL_TIME_SHORT;
            nextShot=t+(problem?1600:390);
            schedule(nextShot-t);return;
        }
        problem=false;
        if(scans++==0)android.util.Log.i("ShadeCheck","First local window scan completed");

        if(boxes.length==0)clear();else drawMask(f,boxes);
        long gap=t<busyUntil?0:mask!=null?550:t<busyUntil+12000?1050:2700;
        schedule(Math.max(nextShot-t,gap));
    }
    boolean previewing;
    private final Runnable previewEnd=this::endPreview;
    boolean preview(int x,int y,int r){
        if(!running || current!=this || active>=0 || r<1)return false;
        clear();
        if(!attach())return false;
        previewing=true;
        mask.set(new Rect(x-r,y-r,x+r,y+r),new int[]{x-r,y-r,x+r,y+r});
        main.removeCallbacks(previewEnd);
        main.postDelayed(previewEnd,3000);
        return true;
    }
    void endPreview(){
        if(previewing){previewing=false;main.removeCallbacks(previewEnd);clear();}
    }
    private void drawMask(Frame f,int[] boxes){
        endPreview();
        if(owner!=f.id)clear();
        if(mask==null){
            if(!attach()){problem=true;return;}
            owner=f.id;
            main.postDelayed(guard,110);
        }
        mask.set(f.bounds,boxes);
    }
    private boolean attach(){
            WindowManager.LayoutParams lp=new WindowManager.LayoutParams(-1,-1,
                WindowManager.LayoutParams.TYPE_ACCESSIBILITY_OVERLAY,
                WindowManager.LayoutParams.FLAG_NOT_TOUCHABLE|WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE|
                WindowManager.LayoutParams.FLAG_LAYOUT_IN_SCREEN,
                PixelFormat.TRANSLUCENT);
            lp.gravity=Gravity.TOP|Gravity.LEFT;lp.setFitInsetsTypes(0);
            lp.layoutInDisplayCutoutMode=WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS;
            ScreenMask view=new ScreenMask(this);
            try{wm.addView(view,lp);}catch(RuntimeException e){return false;}
            mask=view;return true;
    }
    private void clear(){
        main.removeCallbacks(guard);
        if(mask!=null){try{wm.removeViewImmediate(mask);}catch(RuntimeException ignored){} mask=null;}
        owner=-1;
    }
}
```

#### FILE src/local/shade/SwitchTile.java

```java
package local.shade;

import android.app.*;
import android.content.*;
import android.service.quicksettings.*;
import android.os.*;

public final class SwitchTile extends TileService {
    static SwitchTile open;
    private final Handler ui = new Handler(Looper.getMainLooper());
    private final Runnable pulse = new Runnable(){
        public void run(){ if(open==SwitchTile.this){ show();ui.postDelayed(this,1200); } }
    };
    private String last="";
    public void onTileAdded(){ getSharedPreferences("ui",0).edit().putBoolean("added",true).apply(); }
    public void onTileRemoved(){ getSharedPreferences("ui",0).edit().putBoolean("added",false).apply(); }
    public void onStartListening(){ open=this;last="";ui.removeCallbacks(pulse);pulse.run(); }
    public void onStopListening(){ if(open==this)open=null;ui.removeCallbacks(pulse); }
    public void onDestroy(){ onStopListening();super.onDestroy(); }
    static void refresh(){ if(open!=null)open.show(); }
    private void show(){
        Tile tile=getQsTile();
        if(tile==null)return;
        ShadeService svc=ShadeService.current;
        boolean on=svc!=null && svc.running;
        String label=svc==null?"需开启无障碍":svc.state();
        if(last.equals(label))return;
        tile.setLabel("表情遮挡");tile.setSubtitle(label);
        tile.setState(on?Tile.STATE_ACTIVE:Tile.STATE_INACTIVE);
        tile.setContentDescription("表情遮挡，"+label);
        tile.setStateDescription(label);
        tile.updateTile();last=label;
    }
    public void onClick(){
        if(isLocked()){unlockAndRun(this::toggle);return;}
        toggle();
    }
    private void toggle(){
        ShadeService svc=ShadeService.current;
        if(svc==null){
            Intent i=new Intent(this,Home.class).addFlags(Intent.FLAG_ACTIVITY_NEW_TASK|Intent.FLAG_ACTIVITY_CLEAR_TOP);
            startActivityAndCollapse(PendingIntent.getActivity(this,11,i,PendingIntent.FLAG_UPDATE_CURRENT|PendingIntent.FLAG_IMMUTABLE));
        } else {
            svc.setRunning(!svc.running);
            show();
        }
    }
}
```

---

END-EMOJISHADE-1.1
