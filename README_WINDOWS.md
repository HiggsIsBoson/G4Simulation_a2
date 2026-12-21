# G4Simulation_a2 を Windows で動かす

Windows 11 x64 上で、このリポジトリのシミュレーションをビルドし、QtのGUIで検出器を表示して、結果を `.root` に保存します。MSYS2 UCRT64、Geant4 11.4.2、Qt 6を使用します。作業環境は `C:\Users\Public\G4-a2-ucrt` にまとめます。

シミュレーション全体の説明は [README.md](README.md)、WSLを使う場合の導入手順は [README_WSL.md](README_WSL.md) を参照してください。

Geant4 11.4 の公式なWindows検証はMSVCが対象です。本手順では、UCRT64のGCC 16.2.0でQt対応版をビルドし、GUIの動作と、Mode 3の10イベント実行による `.root` の生成を確認しました。[Geant4 11.4の対応環境](https://www.geant4.org/download/release-notes/notes-v11.4.0.html)

## 初回セットアップ

### 1. MSYS2を展開する

通常の **PowerShell** で、作業フォルダを作ってMSYS2のアーカイブを展開します。この例では設定やビルド結果を一つのフォルダに置くので、既存のMinGWと別々に使えます。既に利用できるUCRT64環境がある場合は、作業フォルダを作り、普段使っているUCRT64のBashを開いて手順3に進めます。[MSYS2のアーカイブ配布](https://repo.msys2.org/distrib/) · [UCRT64の環境](https://www.msys2.org/docs/environments/)

```powershell
$work = Join-Path $env:PUBLIC 'G4-a2-ucrt'
New-Item -ItemType Directory -Path $work -Force | Out-Null
Set-Location -LiteralPath $work

curl.exe -fL --retry 2 -o msys2.tar.xz 'https://repo.msys2.org/distrib/msys2-x86_64-latest.tar.xz'
tar.exe -xf .\msys2.tar.xz
```

### 2. UCRT64のBashを開く

**PowerShell** で、展開したMSYS2からUCRT64のBashを起動します。新しい端末を使うときもここから始めます。[MSYS2の端末起動方法](https://www.msys2.org/docs/terminals/)

```powershell
Set-Location -LiteralPath 'C:\Users\Public\G4-a2-ucrt'
.\msys64\msys2_shell.cmd -defterm -here -no-start -ucrt64
```

プロンプトに `UCRT64` と表示されたら、以下の `bash` のコマンドはその端末で実行します。Bashを開いている端末では、コピーに `Ctrl+Shift+C`、貼り付けに `Ctrl+Shift+V` を使うことが多いです。ショートカットは端末によって異なります。`Ctrl+C` は実行中のコマンドを止めることがあります。

### 3. コンパイラとQt 6を入れる

まずMSYS2を更新します。更新が途中でシェルを閉じるよう案内したら、手順2で開き直し、同じ更新コマンドをもう一度実行します。[MSYS2の更新手順](https://www.msys2.org/docs/updating/)

```bash
pacman -Syu
```

Git、ダウンロード用のcurl、編集用のnano、ビルド用のGCC・CMake・Ninja、GUI用のQt 6を入れます。`--needed` を指定しているので、既に揃っているパッケージは再インストールされません。[MSYS2でのCMake](https://www.msys2.org/docs/cmake/) · [UCRT64用Qt 6](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-qt6-base)

```bash
pacman -S --needed git curl nano mingw-w64-ucrt-x86_64-gcc \
  mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja \
  mingw-w64-ucrt-x86_64-qt6-base
```

作業フォルダに移動し、使うコンパイラとビルドツールの場所を確認します。`g++`、`cmake`、`ninja` は `/ucrt64/bin/` のものを使います。

```bash
cd /c/Users/Public/G4-a2-ucrt
command -v g++ cmake ninja
g++ --version
```

### 4. Geant4をダウンロードして、Windows向けの補正を入れる

Geant4 11.4.2 のソースをダウンロードし、MSYS2で扱えるよう、リリースノートへのリンク `CHANGELOG` を除いて展開します。[Geant4 11.4.2の配布](https://www.geant4.org/download/11.4.2.html) · [MSYS2のリンク処理](https://www.msys2.org/docs/symlinks/#known-issues)

```bash
curl -fL --retry 2 -o geant4-11.4.2.tar.gz \
  https://github.com/Geant4/geant4/archive/refs/tags/v11.4.2.tar.gz
tar --exclude='geant4-11.4.2/CHANGELOG' -xzf geant4-11.4.2.tar.gz
ls geant4-11.4.2/CMakeLists.txt
```

LENDのコードが使う数学定数 `M_PI` と `M_SQRT2` をUCRT64のビルドでも使えるようにします。展開したGeant4のヘッダーを `nano` で開きます。[MinGW-w64の数学定数の定義](https://github.com/mingw-w64/mingw-w64/blob/master/mingw-w64-headers/crt/math.h)

```bash
nano geant4-11.4.2/source/processes/hadronic/models/lend/include/MCGIDI.hpp
```

`#include "math.h"` のすぐ下に、次の6行を一度だけ追加します。`Ctrl+O`、`Enter` で保存し、`Ctrl+X` で閉じます。

```cpp
#ifndef M_PI
#define M_PI 3.14159265358979323846
#endif
#ifndef M_SQRT2
#define M_SQRT2 1.41421356237309504880
#endif
```

### 5. Qtを有効にしてGeant4をビルドする

Geant4のインストール先とUCRT64のQtの場所を指定し、CMakeでQtを有効にします。このMinGW構成では、CLHEPの乱数関数をDLLのインポートライブラリに含めるため、リンカーに `--export-all-symbols` を指定します。[Geant4の可視化設定](https://geant4.web.cern.ch/documentation/dev/bfad_html/ForApplicationDevelopers/GettingStarted/visualization.html) · [GNUリンカーのWindows向け仕様](https://sourceware.org/binutils/docs/ld/WIN32.html)

```bash
g4_prefix="$(cygpath -m "$PWD/install-geant4")"
qt_prefix="$(cygpath -m /ucrt64)"

cmake -S geant4-11.4.2 -B build-geant4 -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS=-DWIN32 \
  '-DCMAKE_SHARED_LINKER_FLAGS=-Wl,--export-all-symbols' \
  -DGEANT4_USE_QT=ON "-DCMAKE_PREFIX_PATH=$qt_prefix" \
  "-DCMAKE_INSTALL_PREFIX=$g4_prefix" \
  -DGEANT4_INSTALL_DATA=ON "-DGEANT4_INSTALL_DATADIR=$g4_prefix/data"
```

Geant4本体をビルドします。この工程で物理データもダウンロードされるため、時間がかかります。

```bash
cmake --build build-geant4 --parallel 4
```

ビルド完了後、ライブラリと物理データを作業フォルダ内の `install-geant4` に入れます。最後に `Geant4Config.cmake` の場所が表示されれば、次へ進めます。

```bash
cmake --install build-geant4
find install-geant4 -name Geant4Config.cmake
```

### 6. 実行用の環境を設定し、公式例題B1を試す

Geant4のDLLと物理データの場所を、いま開いているBashに設定します。端末を開き直したときも、この環境設定を行います。

```bash
cd /c/Users/Public/G4-a2-ucrt
export PATH="$PWD/install-geant4/bin:$PATH"
export GEANT4_DATA_DIR="$(cygpath -m "$PWD/install-geant4/data")"
```

公式例題B1をビルドし、10イベントだけ実行します。最後の集計に10イベントが表示されれば、Geant4の環境が動いています。[公式例題B1](https://github.com/Geant4/geant4/tree/v11.4.2/examples/basic/B1)

```bash
g4_prefix="$(cygpath -m "$PWD/install-geant4")"
qt_prefix="$(cygpath -m /ucrt64)"
cmake -S geant4-11.4.2/examples/basic/B1 -B build-b1 -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS=-DWIN32 \
  "-DCMAKE_PREFIX_PATH=$g4_prefix;$qt_prefix"
cmake --build build-b1

cd build-b1
printf '%s\n' '/run/initialize' '/run/beamOn 10' > b1-smoke.mac
./exampleB1.exe b1-smoke.mac
```

### 7. リポジトリを取得してアプリをビルドする

作業フォルダに戻り、このリポジトリの既定ブランチを `a2` に取得します。既に `a2` に取得している場合は、後述の更新手順を使います。

```bash
cd /c/Users/Public/G4-a2-ucrt
git clone https://github.com/HiggsIsBoson/G4Simulation_a2.git a2
```

アプリをGeant4とQtにリンクしてビルドします。出力先の実行ファイルは `a2/build-ucrt/nai_spectrum.exe` です。

```bash
g4_prefix="$(cygpath -m "$PWD/install-geant4")"
qt_prefix="$(cygpath -m /ucrt64)"
cmake -S a2 -B a2/build-ucrt -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS=-DWIN32 \
  "-DCMAKE_PREFIX_PATH=$g4_prefix;$qt_prefix"
cmake --build a2/build-ucrt --parallel 4
```

## 次回以降の起動

手順2と同じPowerShellコマンドでUCRT64のBashを開きます。Geant4の実行環境を設定して、アプリのビルドフォルダへ移動します。GUIの表示マクロや出力先は、このフォルダを起点に指定します。

```bash
cd /c/Users/Public/G4-a2-ucrt
export PATH="$PWD/install-geant4/bin:$PATH"
export GEANT4_DATA_DIR="$(cygpath -m "$PWD/install-geant4/data")"

cd a2/build-ucrt
mkdir -p outputs
```

## GUIで検出器と飛跡を見る

Mode 3の検出器を表示します。GUIからシミュレーションを実行した場合の出力名は `outputs/mode3-gui.root` です。[表示マクロ](macros/vis.mac)

```bash
./nai_spectrum.exe --mode 3 --p2 0.5 --out outputs/mode3-gui.root --ui ../macros/vis.mac
```

- 画面上でドラッグすると検出器を回転でき、ホイールで拡大・縮小できます。
- ウィンドウ下部のコマンド欄で、飛跡を描画対象に加えてから10イベントだけ実行できます。以下の2行を順に入力します。
- 操作が終わったらウィンドウを閉じます。

```text
/vis/scene/add/trajectories smooth
/run/beamOn 10
```

本番セットアップのMode 4は、専用マクロで開きます。このマクロは飛跡を粒子別に色分けします。コマンド欄で `/run/beamOn 20` を実行すると飛跡が表示されます。メニューに `Lead` が表示される環境では、鉛ブロックの表示を切り替えられます。[Mode 4の表示マクロ](macros/vis_mode4.mac)

```bash
./nai_spectrum.exe --mode 4 --p2 0.5 --out outputs/mode4-gui.root --ui ../macros/vis_mode4.mac
```

## バッチで実行し、イベント数を変える

バッチ実行では、`.mac` ファイルに書かれた設定を順に実行します。以下は付属のMode 3マクロを使う例です。現在のマクロは100,000イベントを実行し、`outputs/mode3-full.root` を出力します。[Mode 3のバッチマクロ](macros/batch_mode3.mac)

```bash
./nai_spectrum.exe --mode 3 --p2 0.5 --out outputs/mode3-full.root ../macros/batch_mode3.mac
```

試行回数を変えるときは、元のマクロをビルドフォルダにコピーし、そのコピーを編集します。

```bash
cp -i ../macros/batch_mode3.mac mode3-short.mac
nano mode3-short.mac
```

コピーの末尾にある `/run/beamOn 100000` を、たとえば `/run/beamOn 1000` に変更して保存します。`/run/initialize` など、ほかの行はそのままにします。マクロだけの変更なら実行ファイルの再ビルドは不要です。

```text
/run/beamOn 1000
```

編集したマクロを実行し、結果を別のファイル名で保存します。`Mode 3 Summary` の `Total events` が1000で、出力ファイルにサイズが付いていれば完了です。

```bash
./nai_spectrum.exe --mode 3 --p2 0.5 --out outputs/mode3-short.root mode3-short.mac
ls -lh outputs/mode3-short.root
```

実行時は `--mode` と対応するバッチマクロを揃えます。Mode 2〜4では `--p2` で2γを選ぶ確率を指定します。Mode 3と4では、シリカで停止した陽電子から生成する2γ・3γの分岐に適用されます。たとえば `0.5` はこの分岐を半々にし、`1.0` は2γ、`0.0` は3γを選びます。[モードの詳細](README.md#geant4を走らせる) · [粒子の生成コード](src/PrimaryGeneratorAction.cc) · [Mode 3・4の分岐処理](src/TrackingAction.cc)

| モード | シミュレーション | バッチマクロ |
| --- | --- | --- |
| 1 | Na-22由来の陽電子のプラスチック通過 | `batch_mode1.mac` |
| 2 | シリカの位置でγ線を生成し、NaIでの応答を調べる | `batch_mode2.mac` |
| 3 | 陽電子の通過・停止と、生成されたγ線のNaIへの入射を追う | `batch_mode3.mac` |
| 4 | Mode 3の流れを、鉛ブロックを含む本番セットアップで実行する | `batch_mode4.mac` |

## 出力されるROOTファイル

`--out` で指定した `.root` はROOT形式のバイナリファイルです。Geant4がファイルを直接生成します。データは `TTree` に、1イベントにつき1行で記録されます。各モードの主なエネルギー列の単位は `keV` です。[出力ファイルと列の定義](src/RunAction.cc) · [イベントごとの記録処理](src/EventAction.cc)

| モード | TTree名 | 主な列 |
| --- | --- | --- |
| 1 | `plastic` | `gen_E`（陽電子の初期運動エネルギー）、`edep`（プラスチックに付与したエネルギー）、`out_E`（通過後のエネルギー） |
| 2 | `nai` | `rawE`・`smE`（分解能を反映する前後のエネルギー集計）、`trE1`〜`trE3`（生成γ線のエネルギー）、`HitNaI`（NaIへの到達情報） |
| 3・4 | `chain` | `gen_E`、`plastic_edep`、`stop_silica`（シリカでの停止フラグ）、`n_gamma`（停止後に生成したγ線数）、`nai_edep`（NaIへのエネルギー付与）、`nai_edep_sm`（分解能反映後）、`nai_edep_ps`（ポジトロニウム由来の成分） |

新しい結果と見比べるときは、実行ごとに別の出力ファイル名を指定します。付属のROOT描画マクロ `analysis/plot_naiE.cc` を使う場合は、モードごとに期待するファイル名が決まっています。[描画マクロ](analysis/plot_naiE.cc)

## リポジトリが更新されたとき

UCRT64のBashで作業フォルダに移動し、リポジトリの更新を取り込みます。続いてアプリを再ビルドします。

```bash
cd /c/Users/Public/G4-a2-ucrt
git -C a2 pull --ff-only
cmake --build a2/build-ucrt --parallel 4
```

更新後は少ないイベント数から試します。対応するGeant4のバージョンが変わった場合は、更新後の [README.md](README.md) を確認してください。
