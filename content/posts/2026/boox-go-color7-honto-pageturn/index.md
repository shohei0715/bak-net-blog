---
title: "BOOX Go Color 7 (Gen II) の前面ボタンで honto のページをめくる（root なし）"
date: 2026-12-08T00:00:00+09:00
draft: false
slug: "boox-go-color7-honto-pageturn"
tags: ["BOOX", "Android", "honto", "adb", "Shizuku", "e-ink"]
---

> **【この記事は生成AIが書いてます】**

BOOX Go Color 7 (Gen II) には、ページ送り用の物理ボタンとして前面ボタン（スマートボタン）が2つあります。BOOX 純正のリーダーや Kindle アプリではこのボタンでページをめくれますが、**honto アプリでは反応しません**。

最初は「root を取るしかないか」と考えましたが、調べていくと **root なし・データ消去なし** で実現できたので、その過程とハマりどころをまとめます。

## 結論

- 前面ボタンは、カーネルから見ると普通の音量キー（`KEY_VOLUMEUP` / `KEY_VOLUMEDOWN`）
- BOOX のシステムがこれを先に横取りして、設定に応じて「音量」または「`PAGE_UP` / `PAGE_DOWN`」に変換している
- honto は `PAGE_UP` / `PAGE_DOWN` には反応しないが、**方向キーの左右（`DPAD_LEFT` / `DPAD_RIGHT`）には反応する**
- そこで、adb shell 権限で常駐するシェルスクリプトでボタンの生イベントを監視し、honto が前面のときだけ方向キーを送るようにした
- 再起動後の自動起動は Shizuku（フォーク版）＋自作の小さな連携アプリで実現

## 環境

- BOOX Go Color 7 (Gen II) / Android 13
- honto アプリ（`jp.co.dnp.eps.ebook_app.android`）
- 作業用の Mac（adb、Android SDK、JDK 17）

## うまくいかなかった方法

### 1. BOOX のアプリ別設定「ボタンのカスタマイズ」

BOOX には、アプリごとの最適化設定に「ボタンのカスタマイズ（音量ボタンでページめくり・一部アプリ対応）」があり、「ページ送り / 音量 / 画面の移動」から選べます。

honto 用に「ページ送り」を選んでも、めくれませんでした。logcat を見ると、BOOX のシステム（`PhoneWindowHelper` / `test_keymap` というタグ）がボタンを受け取り、仮想キー `KEYCODE_PAGE_UP`(92) / `KEYCODE_PAGE_DOWN`(93) を送っていました。**キーは送られているのに、honto がそれを無視している**わけです。

「画面の移動」も試しましたが、honto ではめくれませんでした。

### 2. ユーザー補助（Accessibility）サービスでキーを横取り

Key Mapper 系のアプリと同じ仕組みで、音量キーを受け取って画面端のタップに変換するアプリを自作しました。

- 設定 XML に `android:canRequestFilterKeyEvents="true"` が必要です（これが無いと、`flagRequestFilterKeyEvents` が知らないうちに無視されます）
- これを入れると、入力フィルタで `KeyboardInterceptor` が有効になるところまでは確認できました

しかし、**`onKeyEvent` は一度も呼ばれませんでした**。前面ボタンでも、`input keyevent` で送ったキーでも同じです。この BOOX のファームでは、ユーザー補助サービスにキーイベントが届かないようです。MobileRead でも「Key Mapper が BOOX の本体ボタンを検出しない」という報告があります。

### 3. root

BOOX は公式にはブートローダーアンロックを提供していません。アンロックするとデータも全部消えます。ページ送りボタンのためにそこまでするのは割に合わないので、やめました。

## 調査で分かったこと

### 前面ボタンの正体

```bash
adb shell getevent -lt
```

を実行しながらボタンを押すと、次のように出ます。

```
/dev/input/event4: EV_KEY  KEY_VOLUMEDOWN  DOWN
/dev/input/event4: EV_KEY  KEY_VOLUMEDOWN  UP
/dev/input/event4: EV_KEY  KEY_VOLUMEUP    DOWN
/dev/input/event4: EV_KEY  KEY_VOLUMEUP    UP
```

デバイス名は `gpio-keys` でした。**下ボタンが `KEY_VOLUMEUP`、上ボタンが `KEY_VOLUMEDOWN`** です。

### honto が反応するキー

honto で本を開いた状態で、`adb shell input keyevent` を1つずつ送り、前後のスクリーンショットを比べました。

| キー | honto の反応 |
|---|---|
| `KEYCODE_PAGE_DOWN` / `KEYCODE_PAGE_UP` | 反応なし |
| `KEYCODE_DPAD_LEFT` | 次ページ（縦書きの本で確認） |
| `KEYCODE_DPAD_RIGHT` | 前ページ |
| `KEYCODE_DPAD_DOWN` / `KEYCODE_SPACE` | 反応なし |
| 画面左端のタップ | 次ページ |

## 解決策：adb shell 権限の常駐スクリプト

この方法では、`adb shell`（shell ユーザー）に次の権限があることを使います。

- `/dev/input/eventX` を読める（`getevent` が使える）
- 任意のアプリにキーを送れる（`input keyevent`）

なので、端末の中で shell 権限のスクリプトを常駐させ、「前面ボタンが押された」かつ「前面が honto」のときだけ方向キーを送ります。

```sh
#!/system/bin/sh
# /data/local/tmp/pt.sh
# 前面ボタン(gpio-keys=音量キー)を、honto 前面時のみ DPAD 左右キーに変換して注入する。
# VOLUMEUP(下ボタン)=次ページ, VOLUMEDOWN(上ボタン)=前ページ

DEV=/dev/input/event4
TARGET=jp.co.dnp.eps.ebook_app.android

# 二重起動防止（mkdir は原子的）。前回起動時のロックが残っていたら、PID が生きているか確認する
LOCK=/data/local/tmp/pt.lock
if ! mkdir "$LOCK" 2>/dev/null; then
  old=$(cat "$LOCK/pid" 2>/dev/null)
  if [ -n "$old" ] && kill -0 "$old" 2>/dev/null && grep -q pt.sh "/proc/$old/cmdline" 2>/dev/null; then
    echo "already running (pid $old)"; exit 0
  fi
  rm -rf "$LOCK"; mkdir "$LOCK" || exit 1
fi
echo $$ > "$LOCK/pid"

echo "pt.sh start $(date) pid $$"
getevent -l "$DEV" | while read -r a b c d; do
  line="$a $b $c $d"
  case "$line" in
    *KEY_VOLUMEUP*DOWN*)   key=KEYCODE_DPAD_LEFT ;;
    *KEY_VOLUMEDOWN*DOWN*) key=KEYCODE_DPAD_RIGHT ;;
    *) continue ;;
  esac
  case "$(dumpsys window | grep mCurrentFocus)" in
    *"$TARGET"*) input keyevent "$key"; echo "$(date +%T) $key" ;;
  esac
done
```

起動は PC から次のようにします。

```bash
adb push pt.sh /data/local/tmp/pt.sh
adb shell "nohup sh /data/local/tmp/pt.sh >/data/local/tmp/pt.log 2>&1 &"
```

`nohup ... &` で起動すると、親プロセスが init に付け替わるので、USB を抜いても動き続けます。

BOOX 側の honto 用「ボタンのカスタマイズ」は「ページ送り」にしておきます。「音量」のままだと音量バーも出てしまいます。「ページ送り」なら BOOX が送る `PAGE_UP/DOWN` を honto が無視するので、方向キーとぶつかりません。

実際にこの方法で使ってみて、1回押すと1ページずつ、問題なくめくれています。

## 再起動後の自動起動：Shizuku（フォーク版）＋連携アプリ

このスクリプトは adb 権限で動いているので、端末を再起動すると止まります。PC なしで自動起動させるために、[Shizuku](https://github.com/RikkaApps/Shizuku) を使いました。

本家の Shizuku は、root なしだと再起動のたびに手動で開始する必要があります。そこで、ワイヤレスデバッグ経由で「起動時に自動開始」できるフォーク版 [thedjchi/Shizuku](https://github.com/thedjchi/Shizuku) を使いました（作者は現在メンテナンスを休止中です）。

### 流れ

1. 再起動 → Wi-Fi 接続 → Shizuku が自動で開始（shell 権限の `shizuku_server` が立ち上がる）
2. Shizuku は開始時に、許可済みのアプリへ binder を配る（このとき、アプリのプロセスも起こされる）
3. 自作の連携アプリが binder を受け取り、Shizuku 経由で shell 権限で `pt.sh` を起動する

### 連携アプリ（要点だけ）

Shizuku の API ライブラリ（`dev.rikka.shizuku:api` / `provider` 13.1.5）を使います。

```xml
<!-- AndroidManifest.xml: Shizuku が binder を渡してくるためのプロバイダ -->
<provider
    android:name="rikka.shizuku.ShizukuProvider"
    android:authorities="${applicationId}.shizuku"
    android:enabled="true"
    android:exported="true"
    android:multiprocess="false"
    android:permission="android.permission.INTERACT_ACROSS_USERS_FULL" />
```

```java
public class App extends Application {
    static final String CMD =
            "ps -A -o ARGS | grep -q '[g]etevent -l /dev/input/event4' && echo already || "
          + "{ nohup sh /data/local/tmp/pt.sh >/data/local/tmp/pt.log 2>&1 & echo started; }";

    @Override
    public void onCreate() {
        super.onCreate();
        Shizuku.addBinderReceivedListenerSticky(() -> {
            if (Shizuku.checkSelfPermission() == PackageManager.PERMISSION_GRANTED) {
                new Thread(App::startPt).start();
            }
        });
    }

    static String startPt() throws Exception {
        // Shizuku.newProcess は API 13 で非公開になったのでリフレクションで呼ぶ
        Method m = Shizuku.class.getDeclaredMethod(
                "newProcess", String[].class, String[].class, String.class);
        m.setAccessible(true);
        Process p = (Process) m.invoke(null,
                new Object[]{new String[]{"sh", "-c", CMD}, null, null});
        p.waitFor();
        // ...
    }
}
```

ほかに、Shizuku の許可を求めるためのランチャー画面（`MainActivity`）と、念のため `BOOT_COMPLETED` を受けるだけのレシーバーを入れています。

### セットアップ

```bash
# Shizuku（フォーク版）に、バックグラウンドでワイヤレスデバッグを切り替える権限を付与
adb shell pm grant moe.shizuku.privileged.api android.permission.WRITE_SECURE_SETTINGS
```

そのあと端末で次の操作をします。

1. Shizuku でワイヤレスデバッグのペアリング →「開始」
2. Shizuku の設定で「起動時に開始」とウォッチドッグを ON
3. 連携アプリを開いて、Shizuku の許可を「許可」

再起動して、Wi-Fi につながった後に前面ボタンでめくれれば成功です。

## ハマりどころ

### BOOX の「自動凍結」

BOOX のランチャー（`com.onyx`）は、新しく入れたアプリを自動で凍結（無効化）します。ログには `ApplicationFreezeHelper: setApplicationEnabledSettingAsUser ... enable: false` と出ます。ユーザー補助サービスも、凍結されると設定から外されます。

アプリ一覧でアイコンを長押しして、**自動凍結を OFF** にする必要があります。Shizuku と連携アプリの両方とも OFF にしてください。

### 開発者オプションが開けない

BOOX では他のアプリ（Shizuku など）から開発者オプションを開こうとしても開けませんでした。設定アプリの検索で「ワイヤレス デバッグ」を探すと、直接開けます。

### Shizuku のペアリング通知が見えない

Shizuku のペアリングは通知にコードを入力する方式です。ところが、USB でつないだ状態では通知が見つからず、ペアリングできませんでした。**USB を抜いた状態でやったら、すんなりペアリングできました。** 原因は確定できていません。

なお、thedjchi 版には「ユーザー補助でペアリングコードを自動で読み取る」機能もありますが、TV 端末専用で、この端末では「テレビ機器のみでサポート」と表示されて使えませんでした。

### スクリプトの二重起動

再起動後、なぜか `pt.sh` が2つ同時に起動していて、1回押すと2ページ進む状態になりました。原因は特定できていませんが、上のスクリプトのように `mkdir` を使ったロックで二重起動を防ぐことで解決しました。

### 小ネタ

- `pkill -f pt.sh` を `adb shell "..."` の中で使うと、コマンドラインに `pt.sh` を含む adb shell 自身も終了してしまいます。止めるときは `adb shell pkill getevent` を使います（`getevent` が終わると、パイプでつながった while ループも終わります）
- Mac に adb が2つある（Homebrew 版と Android SDK 版など）と、両方のサーバーが USB デバイスを取り合って `Could not open interface: e00002c5` が出ます。`pkill -9 adb` してから片方だけ使えば直ります

## 注意

- 自動起動には、再起動時に Wi-Fi につながっている必要があります
- 動作を確認したのは**縦書きの本**だけです。横書きの本では、方向キーの左右の意味が逆になる可能性があります（未確認）
- BOOX や honto のアップデートで動かなくなる可能性があります
- USB デバッグとワイヤレスデバッグを ON にしたまま使うことになります。信頼できないネットワークでは注意してください

## 参考

- [Shizuku（本家）](https://github.com/RikkaApps/Shizuku)
- [thedjchi/Shizuku（起動時の自動開始に対応したフォーク）](https://github.com/thedjchi/Shizuku)
- [BOOX Help Center: Smart Button per-app setting disappeared on Boox Go Color 7 (Firmware v4.1)](https://help.boox.com/hc/en-us/community/posts/42836998387988--Smart-Button-per-app-setting-disappeared-on-Boox-Go-Color-7-Firmware-v4-1)
- [MobileRead Forums](https://www.mobileread.com/forums/)（BOOX の Leaf 2 で Key Mapper が本体ボタンを検出しない、という投稿がありました）
