# ame-airpods

Read AirPods head gestures and battery level over Bluetooth as JSON lines.

AirPods の頭の動き・電池を Bluetooth(AAP)で読む小さなコマンド(Linux)。

- 動くところ: Linux(glibc / musl)
- 1 つのことだけをして、標準入出力でやりとりします(Unix の考え方)。どのデスクトップ・スクリプト・バーからも使えます。[SeoritsuOS](https://github.com/TatsuyaM2667/SeoritsuOS)(旧名 ame-shell)から切り出したもので、SeoritsuOS は要りません。

## 使い方

```text
ame-airpods: AirPods と Apple のアクセサリの通信(AAP、Bluetooth の L2CAP)で話す。Linux のみ。

  ame-airpods find                      接続中の AirPods の「番地 名前」(無ければ終了コード 1)
  ame-airpods battery [-a 番地]          左・右・ケースの電池 {"left":{"level","charging"},"right":…,"case":…}
  ame-airpods head [-a 番地] [--yaw 度] [--pitch 度] [--invert-yaw] [--invert-pitch]
                                        頭の動きを 1 行 1 つの JSON で流し続ける(止めるまで):
    {"event":"status","status":"searching|connecting|running|no_device|failed|rejected","name":"…"}
    {"event":"angles","pitch":度,"yaw":度}   (10 回/秒まで)
    {"event":"gesture","gesture":"right|left|up|down"}   頭を振って戻した・向いて戻した

番地を省くと、接続中の Bluetooth の機器から AAP の UUID(74ec2172-…)を持つものを探す(bluetoothctl)。
head は AirPods が外れても探し直してつなぎ直す。SIGTERM / SIGINT で頭の向きの送信を止めてから終わる。
パケットの読み方と動きの見つけ方は src/lib/aap.zig。ame-shell の AirPods 操作と接続のカードもこれを使う。
```

## 入れ方

Arch Linux(AUR):

```sh
yay -S ame-airpods-git
```

ほかの OS(ソースから):

```sh
git clone https://github.com/TatsuyaM2667/ame-airpods.git && cd ame-airpods
zig build -Doptimize=ReleaseSafe   # zig-out/bin/ame-airpods
zig build test
zig build -Doptimize=ReleaseSafe --prefix ~/.local   # ~/.local/bin に入れる
```

- 作るのに要るもの: Zig 0.13
- 実行に要るもの: `bluetoothctl`(BlueZ)

## 部品として組み込む

コマンドとして呼ぶほかに、Zig 0.13 のプロジェクトの依存に入れて、一緒に作れます。

```sh
zig fetch --save git+https://github.com/TatsuyaM2667/ame-airpods
```

```zig
const dep = b.dependency("ame-airpods", .{ .target = target, .optimize = optimize });
b.installArtifact(dep.artifact("ame-airpods")); // コマンドを自分のものと一緒に入れる
exe.root_module.addImport("ame-airpods", dep.module("ame-airpods")); // 中の部品(aap・run)を @import("ame-airpods") で使う
```

## このリポジトリについて

正本は SeoritsuOS の `src/cmd/ame-airpods.zig` です。このリポジトリは `scripts/split-repos.sh` が生成して同期しています。直したいところがあれば SeoritsuOS の方へお願いします。

ライセンス: GPL-3.0(SeoritsuOS と同じ)
