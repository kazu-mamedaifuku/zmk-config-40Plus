# 40Plus

[English](#english) | [日本語](#日本語)

<a id="english"></a>
## English

**40Plus** is a compact, single-piece Bluetooth keyboard built around the Seeed Studio XIAO nRF52840 BLE and ZMK firmware.

The design has **39 main typing keys plus one dedicated tactile switch for Bluetooth management**: 40 physical switches in total. The 40th switch is not a conventional keyboard key switch. It activates a Bluetooth control layer while held.

> This README describes the configuration files supplied for the project. Firmware build success and behavior on the latest physical unit have not been independently verified.

## Hardware

| Item | Specification |
| --- | --- |
| Controller | Seeed Studio XIAO nRF52840 BLE |
| Main keys | 39 keyboard switches |
| Service switch | 1 tactile switch for Bluetooth layer access |
| Total switch positions | 40 |
| Electrical matrix | 5 rows × 8 columns |
| Logical layout | 4 rows × 10 positions |
| Scan direction | `col2row` |
| Firmware | ZMK |

### Matrix and pins

| Row | XIAO pin | MCU GPIO | Column | XIAO pin | MCU GPIO |
| --- | --- | --- | --- | --- | --- |
| 0 | D0 | P0.02 | 0 | D5 | P0.05 |
| 1 | D1 | P0.03 | 1 | D6 | P1.11 |
| 2 | D2 | P0.28 | 2 | D7 | P1.12 |
| 3 | D3 | P0.29 | 3 | D8 | P1.13 |
| 4 | D4 | P0.04 | 4 | D9 | P1.14 |
| | | | 5 | D10 | P1.15 |
| | | | 6 | NFC1 | P0.09 |
| | | | 7 | NFC2 | P0.10 |

The shield overlay maps 40 logical positions in row-major order to the 5×8 scan matrix. The dedicated Bluetooth tactile switch is **position 39 (zero-based), `RC(4,7)`**.

- `CONFIG_NFCT_PINS_AS_GPIOS=y` enables the NFC pins as GPIOs.
- The overlay specifies `diode-direction = "col2row"` with active-high columns and pulled-down rows.
- For a diode-equipped matrix, the documented direction is **Column → Switch → Diode → Row**, with the diode cathode/marked end toward Row.

## Prebuilt firmware (no local build required)

A ready-to-flash firmware file can be downloaded from the [GitHub Releases page](../../releases) **once a verified release is published**.

1. Download the `.uf2` file for **40Plus / Seeed Studio XIAO nRF52840 BLE** from the release assets.
2. Put the XIAO into UF2 bootloader mode (typically by double-pressing its reset switch).
3. Copy the `.uf2` file to the bootloader drive and wait for the device to restart.
4. Test key input, Bluetooth pairing, the dedicated Bluetooth tactile switch, and layer switching.

Only flash firmware intended for this board and shield. **No prebuilt firmware release has been verified as published in this README.** If no release is available, use the GitHub Actions build artifact after confirming the build succeeded.

## Firmware and build

The repository uses the following configuration:

| Component | Setting |
| --- | --- |
| Build board | `seeeduino_xiao_ble` |
| Build shields | `40Plus rgbled_adapter` |
| ZMK revision in `config/west.yml` | `v0.3` |
| RGB widget module | `caksoylar/zmk-rgbled-widget`, revision `v0.3` |
| Keyboard name | `40Plus` |
| Build matrix | `build.yaml` |
| GitHub Actions workflow | `.github/workflows/build.yml` |

### Build and flash

1. Commit and push configuration changes to GitHub.
2. Open the repository's **Actions** tab and inspect the build workflow.
3. Confirm the build succeeded and download its firmware artifact.
4. Put the XIAO BLE into its UF2 bootloader mode, then copy the **correct 40Plus UF2** to the bootloader drive.
5. Test typing, Bluetooth pairing, the dedicated tactile switch, and RGB indications.

Do not flash an artifact from a different board or shield. Check the workflow logs if `v0.3` dependencies or Kconfig options fail to resolve.

## Keymap

![40Plus ZMK Keymap](images/40Plus-Keymap.svg)

The current `config/40Plus.keymap` defines **five layers**:

| Layer | Name | Purpose |
| --- | --- | --- |
| 0 | `default_layer` | Typing |
| 1 | `function_layer` | Function keys |
| 2 | `number_layer` | Numbers and symbols |
| 3 | `navigation_layer` | Navigation and mouse movement |
| 4 | `bt_select_layer` | Bluetooth profiles and reset |

Notable default-layer bindings:

- `&mo 2`: momentarily activates the number layer.
- `&lt 3 SPACE`: Space on tap, navigation layer on hold.
- `&lt 2 ENTER`: Enter on tap, number layer on hold.
- `&mt LSHFT Z` and `&mt RSHFT SLASH`: mod-tap keys.
- **Dedicated tactile switch:** `&mo 4`, momentarily activates the Bluetooth layer.

### Combos

Key positions are zero-based:

| Positions | Action |
| --- | --- |
| 32 + 33 | `LANG2` |
| 33 + 34 | `LANG1` |
| 31 + 32 | Left Alt |
| 35 + 34 | Momentary function layer (Layer 1) |

The first three combos explicitly use a 50 ms timeout. The fourth uses the firmware's default combo timeout.

### Bluetooth controls

**Hold the dedicated tactile switch** (40th switch) to access Layer 4, then press:

| Main key | Action |
| --- | --- |
| Q / W / E / R / T | Select Bluetooth profile 0 / 1 / 2 / 3 / 4 |
| Y | Next profile |
| U | Previous profile |
| I | Clear selected profile's pairing information |
| O | Clear all pairing information |
| P | System reset |

**Caution:** Clearing pairing information requires pairing the affected host(s) again.

### Keymap Editor layout

`config/40Plus.json` defines a 40-position visual layout for Keymap Editor. The JSON labels are for display; the actual behavior comes from `40Plus.keymap`. Keep the order of JSON positions and keymap bindings aligned when editing. The `BT SEL` visual label is placed separately at the left of the bottom row.

## Onboard RGB LED

The configuration enables the XIAO BLE onboard RGB LED via `zmk-rgbled-widget` and `rgbled_adapter`.

| Feature | Configured value |
| --- | --- |
| RGB widget | `CONFIG_RGBLED_WIDGET=y` |
| Battery reporting | `CONFIG_ZMK_BATTERY_REPORTING=y` |
| Battery report interval | 60 seconds |
| LED interval | 500 ms |
| Battery high threshold | 80% |
| Battery low threshold | 30% |
| Battery critical threshold | 10% |
| Layer-change indicator | `CONFIG_RGBLED_WIDGET_SHOW_LAYER_CHANGE=y` |
| Pointing behaviors | `CONFIG_ZMK_POINTING=y` |

The comments in `40Plus.conf` describe intended indicators: Bluetooth connected (blue), advertising (yellow), disconnected (red); battery high (green), medium (yellow), low (red); and cyan blinks for layer changes. **Actual indication behavior depends on the widget implementation and should be verified on hardware.** The older commented-out 20%/5% thresholds are not active.

## Repository structure

```text
.github/workflows/build.yml GitHub Actions firmware build
config/40Plus.conf ZMK feature settings
config/40Plus.keymap Key bindings, layers, combos
config/40Plus.json Keymap Editor visual layout
config/west.yml ZMK and module revisions
config/boards/shields/40Plus/ Custom shield and matrix definition
zephyr/module.yml Zephyr module metadata
build.yaml Board/shield build matrix
README.md Project documentation
```

## Troubleshooting

- **No key input:** Check the row/column wiring, `col2row` setting, diode orientation, solder joints, and switch continuity.
- **Bluetooth layer unavailable:** Check the dedicated tactile switch at `RC(4,7)` and its connection to the matrix.
- **Unexpected Bluetooth device name:** Confirm `CONFIG_ZMK_KEYBOARD_NAME="40Plus"`, the flashed UF2, and host-side saved pairing records before considering any reset.
- **RGB indication missing:** Check `CONFIG_RGBLED_WIDGET`, the `rgbled_adapter` shield, the widget revision, and the GitHub Actions log.
- **Keymap Editor mismatch:** Compare `40Plus.json` position order with the bindings in `40Plus.keymap`; display labels do not override bindings.

## Notes

This README replaces the historical development notes as the concise project reference. The configuration files remain the source of truth for firmware behavior. Git history can retain prior documentation without keeping old memo files in the repository root.

## License

The original 40Plus firmware configuration, keymap, shield definitions, and related code in this repository are licensed under the **MIT License**. See LICENSE (English, legally authoritative) and 日本語参考訳.

Copyright (c) 2026 Kz.

This project uses ZMK Firmware), which is also licensed under the MIT License. ZMK copyright notices, including `Copyright (c) 2024 The ZMK Contributors` where applicable, belong to their respective copyright holders. The `zmk-rgbled-widget` module and other third-party components remain subject to their respective licenses.

Hardware design files (PCB, case, and other mechanical designs) are **not covered by this code license unless explicitly stated**; their licensing is determined separately.

---

<a id="日本語"></a>
## 日本語

**40Plus**は、Seeed Studio XIAO nRF52840 BLEとZMKを使用するコンパクトなBluetoothキーボードです。**メイン39キー＋Bluetooth操作専用タクトスイッチ1個**の計40スイッチ構成です。40番目は通常のキースイッチではなく、押している間Bluetooth操作レイヤーを有効にします。

> 以下は提供された設定ファイルと設計者の説明を基にした仕様です。最新ビルドの成功と実機の全機能は独立検証していません。

### ハードウェア

| 項目 | 仕様 |
|---|---|
| コントローラー | Seeed Studio XIAO nRF52840 BLE |
| メインキー | 39キー |
| Bluetooth専用スイッチ | タクトスイッチ1個 |
| 合計 | 40スイッチ |
| 電気マトリクス | 5行×8列 |
| 論理レイアウト | 4行×10位置 |
| スキャン方向 | `col2row` |

#### GPIO配線

| Row | XIAO | GPIO | Column | XIAO | GPIO |
|---|---|---|---|---|---|
| 0 | D0 | P0.02 | 0 | D5 | P0.05 |
| 1 | D1 | P0.03 | 1 | D6 | P1.11 |
| 2 | D2 | P0.28 | 2 | D7 | P1.12 |
| 3 | D3 | P0.29 | 3 | D8 | P1.13 |
| 4 | D4 | P0.04 | 4 | D9 | P1.14 |
| | | | 5 | D10 | P1.15 |
| | | | 6 | NFC1 | P0.09 |
| | | | 7 | NFC2 | P0.10 |

- 40番目のタクトスイッチは論理位置39（0始まり）、マトリクス位置`RC(4,7)`。
- NFC端子は`CONFIG_NFCT_PINS_AS_GPIOS=y`でGPIOとして利用します。
- `40Plus.overlay`はアクティブHighの列出力、プルダウン付き行入力を定義しています。
- ダイオード実装時の想定方向は **Column → Switch → Diode → Row**（カソードの線側がRow）。

### ビルド済みファームウェア（ローカルビルド不要）

動作確認済みのファームウェアが公開されたら、[GitHub Releases](../../releases)からダウンロードできます。

1. ReleaseのAssetsから、**40Plus / Seeed Studio XIAO nRF52840 BLE**用の`.uf2`をダウンロードします。
2. XIAOをUF2ブートローダーモードにします（通常はリセットスイッチを素早く2回押します）。
3. 表示されたブートローダードライブに`.uf2`をコピーし、再起動を待ちます。
4. キー入力、Bluetoothペアリング、専用BTタクトスイッチ、レイヤー切替を確認します。

**現時点でReleaseの公開済み・動作確認済みUF2は、このREADMEでは保証していません。** Releaseがない場合は、GitHub Actionsのビルド成功を確認して成果物を利用してください。異なるボード・シールド用のUF2は書き込まないでください。

### ファームウェアとビルド

| 項目 | 設定 |
|---|---|
| ボード | `seeeduino_xiao_ble` |
| シールド | `40Plus rgbled_adapter` |
| ZMK | `v0.3`（`config/west.yml`の指定） |
| RGB LEDモジュール | `caksoylar/zmk-rgbled-widget`、`v0.3` |
| キーボード名 | `40Plus` |

1. 設定変更をGitHubにコミット・プッシュします。
2. **Actions**でビルドの成功を確認します。
3. 40Plus用のUF2成果物をダウンロードします。
4. XIAO BLEをUF2ブートローダーモードにし、正しいUF2を書き込みます。
5. キー入力、Bluetooth、タクトスイッチ、RGB LEDを確認します。

ビルド対象は`build.yaml`、ワークフローは`.github/workflows/build.yml`を参照してください。

### キーマップ

![40Plusのキーマップ](images/40Plus-Keymap.svg)

`config/40Plus.keymap`は5レイヤー構成です。

| Layer | 名前 | 用途 |
|---|---|---|
| 0 | `default_layer` | 通常入力 |
| 1 | `function_layer` | F1～F12など |
| 2 | `number_layer` | 数字・記号 |
| 3 | `navigation_layer` | カーソル移動・マウス移動 |
| 4 | `bt_select_layer` | Bluetooth管理 |

通常レイヤーでは、`&mo 2`が数字レイヤー、`&lt 3 SPACE`がSpace／ナビゲーション、`&lt 2 ENTER`がEnter／数字レイヤー、`&mo 4`が専用タクトスイッチに割り当てられています。`&mt LSHFT Z`と`&mt RSHFT SLASH`はMod-Tapです。

#### コンボ（位置番号は0始まり）

| 位置 | 動作 |
|---|---|
| 32 + 33 | `LANG2` |
| 33 + 34 | `LANG1` |
| 31 + 32 | 左Alt |
| 35 + 34 | Layer 1を押している間有効 |

最初の3コンボはタイムアウト50ms、4つ目は明示指定なしです。

#### Bluetooth操作

**40番目のタクトスイッチを押しながら**以下のメインキーを押します。

| キー | 動作 |
|---|---|
| Q / W / E / R / T | プロファイル0 / 1 / 2 / 3 / 4を選択 |
| Y | 次のプロファイル |
| U | 前のプロファイル |
| I | 現在のプロファイルのペアリング情報を消去 |
| O | すべてのペアリング情報を消去 |
| P | システムリセット |

**注意：** ペアリング情報を消去すると、対象ホストとの再ペアリングが必要です。

#### Keymap Editor

`config/40Plus.json`は40位置の表示レイアウトを定義します。ラベルは表示用で、実際の動作は`40Plus.keymap`のbindingsが優先されます。JSONとキーマップの位置順序を一致させてください。`BT SEL`は下段左側に独立して表示されます。

### オンボードRGB LED

| 設定 | 値 |
|---|---|
| RGB widget | `CONFIG_RGBLED_WIDGET=y` |
| バッテリー報告 | `CONFIG_ZMK_BATTERY_REPORTING=y` |
| バッテリー報告間隔 | 60秒 |
| LED間隔 | 500ms |
| High / Low / Critical | 80% / 30% / 10% |
| レイヤー変更表示 | `CONFIG_RGBLED_WIDGET_SHOW_LAYER_CHANGE=y` |
| ポインティング機能 | `CONFIG_ZMK_POINTING=y` |

設定ファイルのコメントでは、Bluetooth接続済み=青、広告中=黄、未接続=赤、バッテリー高=緑・中=黄・低=赤、レイヤー変更時=シアン点滅を意図しています。**実際の色・点滅回数はモジュールと実機で要確認です。** コメントアウトされた古い20%/5%しきい値は使われません。

### リポジトリ構成

```text
.github/workflows/build.yml GitHub Actions
config/40Plus.conf ZMK設定
config/40Plus.keymap キー割り当て・レイヤー・コンボ
config/40Plus.json Keymap Editor表示
config/west.yml ZMK・モジュールのバージョン
config/boards/shields/40Plus/ シールド・マトリクス定義
zephyr/module.yml Zephyrモジュール定義
build.yaml ビルド対象
README.md プロジェクト概要
LICENSE MIT License原文
LICENSE-ja.md MIT License日本語参考訳
```

### トラブルシューティング

- **キーが反応しない：** GPIO配線、`col2row`、ダイオードの向き、はんだ、スイッチを確認。
- **Bluetooth操作レイヤーに入れない：** `RC(4,7)`のタクトスイッチと配線を確認。
- **Bluetooth名が異なる：** `CONFIG_ZMK_KEYBOARD_NAME="40Plus"`、書き込んだUF2、ホスト側の登録情報を確認。
- **RGB LEDが動かない：** `CONFIG_RGBLED_WIDGET`、`rgbled_adapter`、モジュールのrevision、Actionsログを確認。
- **Keymap Editorの表示が違う：** JSONの位置順とkeymapのbindings順を比較。ラベルは動作定義ではありません。

### ライセンス

40Plus独自のファームウェア設定、キーマップ、シールド定義および関連コードは**MIT License**で公開します。正式な条件はLICENSE（英語原文）を参照してください。日本語参考訳も用意しています。

Copyright (c) 2026 Kz

本プロジェクトはMIT LicenseのZMK Firmwareを利用します。ZMK側の著作権表示（該当する場合の`Copyright](https://github.com/zmkfirmware/zmk)を利用します。ZMK側の著作権表示（該当する場合の`Copyright) (c) 2024 The ZMK Contributors`など）は各権利者に帰属します。`zmk-rgbled-widget`などの外部コンポーネントにも各自のライセンスが適用されます。

PCB・ケースなどのハードウェア設計データには、明示的に指定しない限り本コード用MIT Licenseは適用されず、別途ライセンスを定めます。
