# NFSHP2 Added Cars Mod

**Add cars to *Need for Speed: Hot Pursuit 2* (PC) without replacing any car of the game.** Up to 218 more in Car Select, on top of the original ones.

> **v0.9.9.9:** first public release. Feedback and bug reports are welcome.

> [!IMPORTANT]
> **This mod contains no cars.** It shows cars that you have added yourself. See [Add a car](#add-a-car).

[English](#english) ・ [日本語](#日本語) ・ [繁體中文](#繁體中文)

## ⬇️ [Download the latest release](https://github.com/m002017jp/NFSHP2-AddedCars-Mod/releases/latest)

Pick **ONE** of three packages. They contain the same `addcars.dll`; only the mod host differs. Do not mix their files.

| Package | Mod host | For |
|---|---|---|
| **Standard** | `d3d8.dll`, Windows' own Direct3D 8 | most players |
| **DXVK** | `d3d8.dll` + DXVK 3.1.1 (included) | PCs that need DXVK to run the game. Needs Vulkan 1.3 |
| **ASI** | `scripts\NFSHP2-host.asi` for the Ultimate ASI Loader | players who already use ASI mods |

Using other NFSHP2 mods too? Take the package with the same name. [Weather](https://github.com/m002017jp/NFSHP2-Weather-Mod) 0.9.6.1, [Car Slots](https://github.com/m002017jp/NFSHP2-CarSlots-Mod) 1.0.1.0, and [Track Slots](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod) 1.0.0.0 have the same mod host as this version, so the order does not matter. With older versions of them, or with PS2 Physics 0.9.9.0 or PS2 AI 0.9.9.0, copy this package last, so that the newer mod host stays.

---

## English

### What it does

The game reads more than its 38 cars from `Cars\Cars.ini`, but it cannot use them: Car Select has a fixed list, and so has the race. This mod opens both for `[car38]` to `[car255]`.

- **In Car Select:** every added car is listed behind the original cars of its class. The original cars and their order stay as they are.
- **In the race:** added cars are unlocked, and rivals drive them too. The police do as well if the car has a police paint job.
- **Its own look and sound:** each car can have its own name, maker, numbers, badge, logotype, dashboard, horn, and engine sound.
- **New kinds of traffic cars** can be added as well.
- **Your saved game keeps its original format.**
- The mod changes no game file. You add your cars to `Cars\` yourself.

Not included:

- Multiplayer is not supported. Turn the mod off and use the original `Cars.ini`.
- Tournament and the career events offer only the original cars.
- Races with an added car count for your money and your totals, but there is no list of records for the car itself.
- After a restart of the game, Car Select does not open on the added car you drove last.

**Added Cars or Car Slots?** Added Cars gives you more cars to choose from. [Car Slots](https://github.com/m002017jp/NFSHP2-CarSlots-Mod) puts more cars into one race.

### Requirements

- *Need for Speed: Hot Pursuit 2*, PC, **`nfshp2.exe` v2.42 No-CD fixed ONLY**. On any other version the mod stays off.
- Windows 10 / 11
- At least one car to add

### Install

1. Close the game and open the folder with `nfshp2.exe`.
2. **Standard / DXVK:** if there is a `d3d8.dll` from another wrapper (dgVoodoo, DXVK), rename it to `d3d8.dll.bak`. Copy `d3d8.dll` and the `Mod` folder from the zip.
   **ASI:** delete a `d3d8.dll` that is a mod host (Standard or DXVK package of this mod, Weather, Car Slots, or Track Slots). Copy `scripts` and `Mod`. No ASI loader yet? Also copy `ASI Loader\dinput.dll` next to `nfshp2.exe`.
3. [Add a car](#add-a-car), then start the game: Quick Race → Single Challenge → Car Select.

`readme.txt` in each zip has the full guide, including how to uninstall.

### Add a car

Most cars you can download are made to replace one of the game's cars. This example adds such a car, made for the 911 Turbo (folder `911t`), as a new one:

1. Make a backup copy of `Cars\Cars.ini`.
2. Copy the folder `Cars\911t` and name the copy `mycar`. Use letters and digits, 11 characters or fewer.
3. Copy the car's files into `Cars\mycar`, not into `Cars\911t`. At least `car.viv`, `skin.viv`, `car.ini`, and `vehicle.ini` must be there in the end. Files of the download for other folders (`FrontEnd`, `audio`) belong to the original car. Do not copy them.
4. Open `Cars\Cars.ini` in Notepad and add this at the end. The first new number is 38, because the game counts from 0:

```ini
[car38]
name=mycar
mfrname=kTxtPORSCHE
displayname=My Car
class=3
traffic=false
price=10000
nfsprice=20000
stat0to60ID=4.5
statTSID=180
statTSKPHID=290
statHPID=400
```

5. The next car is `[car39]`, and so on up to `[car255]`. **Do not skip a number:** the game stops reading at the first gap.

| Key | Meaning |
|---|---|
| `name` | the folder of the car |
| `mfrname` | the maker: a word from the list below, or any text |
| `displayname` | the name of the car, any text |
| `class` | 1 (fastest) to 5 (slowest), see below |
| `price`, `nfsprice` | any number above 0. The car is unlocked anyway |
| `stat0to60ID` | 0–60 mph in seconds |
| `statTSID`, `statTSKPHID` | top speed in mph and in km/h |
| `statHPID` | horsepower |

The four `stat` values are text for Car Select only. How the car drives is in its `car.ini`.

**Maker words**, each with its own badge in the list: `kTxtASTONMARTIN`, `kTxtBMW`, `kTxtCHEVROLET`, `kTxtDODGE`, `kTxtFERRARI`, `kTxtFORD`, `kTxtHOLDEN`, `kTxtJAGUAR`, `kTxtLAMBORGHINI`, `kTxtLOTUS`, `kTxtMCLAREN`, `kTxtMERCEDESBENZ`, `kTxtOPEL`, `kTxtPORSCHE`, `kTxtVAUXHALL`. With any other text the car shows the Porsche badge, unless it has a `Badge.png`.

**The class** decides where the car is listed, and who you race against: random rivals come from the class of your own car.

| Class | Original cars to compare with |
|---|---|
| 1 | McLaren F1, Ferrari F50, Mercedes CLK-GTR |
| 2 | Porsche Carrera GT, Lamborghini Murciélago, Aston Martin Vanquish |
| 3 | Porsche 911 Turbo, Dodge Viper GTS, Chevrolet Corvette Z06 |
| 4 | BMW M5, BMW Z8, Jaguar XKR |
| 5 | Lotus Elise, Opel Speedster, Ford Crown Victoria |

### Optional files

They go into the folder of the car. It works without them too.

| File | What it is | Without it |
|---|---|---|
| `Logotype.png` | picture of the name at the top left of Car Select, 256 × 128 pixels with transparency | none |
| `Badge.png` | badge in the list, 128 × 128 pixels with transparency | badge of `mfrname` |
| `Dash.ini`, `DashKMH.png`, `DashMPH.png` | dashboard of the bumper view: a dashboard layout of the game and two pictures, 256 × 128 pixels with transparency | dashboard of the 911 Turbo |
| `Horn.bnk` | horn, a sound bank as in the game's `hornz.viv` | `horntype` in `car.ini` |
| `Engine.viv`, `EngineOpp.bnk` | engine sound for you and for rivals, in the format of the game's `careng.viv` and `oppbnk.viv` | `enginetype` in `car.ini` |

The horn and the engine sound also work in the folder of an original car.

### Police cars

If `vehicle.ini` has a `[skincop]` section and `skin.viv` has that paint job, the police can use the car, and you can choose it in Be the Cop.

### Traffic cars

The game has three complete traffic cars that it never uses: an ambulance (`tamblnce`), a fire truck (`tfiretrk`), and a school bus (`tschlbus`). To see them on the road, add them with the next free numbers:

```ini
[car39]
name=tamblnce
mfrname=kTxtBMW
displayname=kTxtZ8
class=4
traffic=true
```

One race uses at most 14 kinds of traffic cars, drawn anew every time.

### Settings — `Mod\addcars\NFSHP2-addcars.ini`

The settings are explained in English, Japanese, and Chinese. The file is read when the game starts.

| Setting | Default | |
|---|---|---|
| `Enabled` | 1 | 0 = off. Take the added sections out of `Cars.ini` first, or the game crashes at the start of a race |
| `TrafficKinds` | 14 | kinds of traffic cars in one race, 1 to 40 |

### Known issues

- A car is missing from the list: check that the numbers in `Cars.ini` have no gap, that `class` is 1 to 5, and that the four files are in its folder. To see the reason, set `Log=1` in `Mod\NFSHP2-host.ini`, start the game, open Car Select, and look for `is not offered` in the log.
- The mod cannot repair a car. One that crashes the game when it replaces an original car also does so when it is added.
- Names show letters of Western European languages only.
- The more cars in `Cars.ini`, the longer the game takes to start.
- Please do not share cars that contain data from commercial games.

### Before you remove the mod

Put your backup of `Cars\Cars.ini` back first, or delete the added sections. Without this mod the game crashes at the start of a race if they are still there.

### Bug reports

While you play, no log is written to your disk: it stays in memory and is saved only when the game crashes with an error window. In the DXVK package, DXVK's own log is off as well. For any other problem, set `Log=1` in `Mod\NFSHP2-host.ini` and play until it happens again. Then open an [Issue](https://github.com/m002017jp/NFSHP2-AddedCars-Mod/issues), say which car it was, and attach `Mod\NFSHP2-mods.log` (ASI: `scripts\NFSHP2-mods.log`). The log can contain folder names of your PC, so look through it before you post it.

---

## 日本語

*Need for Speed: Hot Pursuit 2*（PC 版）に、**元の車と入れ替えずに車を追加**します。Car Select に最大 218 台を追加できます。**車は同梱していません。**

- 追加した車はすべて、同じクラスの元の車の後ろに並びます。元の車とその順番は変わりません。
- 追加した車は解放済みで、対戦相手も使います。警察用の塗装がある車は警察も使い、Be the Cop でも選べます。
- 車ごとに名前、メーカー、性能の数字、バッジ、ロゴ、メーター、ホーン、エンジン音を付けられます。
- 一般車の種類も増やせます。
- セーブデータの形式は変わりません。ゲームのファイルも変更しません。
- マルチプレイには対応していません。Tournament とキャリアのイベントで選べるのは元の車だけです。追加した車だけの記録は残りません（賞金と合計には入ります）。ゲームを再起動すると、最後に使った追加車は選ばれた状態になりません。

**Added Cars と Car Slots の違い：** Added Cars は選べる車を増やします。[Car Slots](https://github.com/m002017jp/NFSHP2-CarSlots-Mod) は 1 レースに出る台数を増やします。

**必要なもの：** `nfshp2.exe` **v2.42 No-CD fixed のみ**、Windows 10 / 11、追加する車 1 台以上。

**パッケージ：** 標準版（Standard）はほとんどの方向け、DXVK 版は Vulkan 1.3 が必要、ASI 版は Ultimate ASI Loader 用です。**1 つだけ**選び、混ぜないでください。ほかの NFSHP2 MOD とは同じ名前のパッケージで併用してください。Weather 0.9.6.1、Car Slots 1.0.1.0、Track Slots 1.0.0.0 は MOD ホストが同じなので、順番は関係ありません。それより古いバージョンや、PS2 Physics 0.9.9.0、PS2 AI 0.9.9.0 と使う場合は、このパッケージを最後にコピーしてください。

**インストール：** ゲームを閉じ、標準版・DXVK 版は `d3d8.dll` と `Mod`、ASI 版は `scripts` と `Mod` を `nfshp2.exe` のフォルダーにコピーします。

**車の追加：** 911 Turbo（`911t`）用に作られた車の例です。

1. `Cars\Cars.ini` のバックアップを取ります。
2. `Cars\911t` フォルダーをコピーし、`mycar` という名前にします（半角英数字で 11 文字以内）。
3. 車のファイルを `Cars\911t` ではなく `Cars\mycar` にコピーします。`car.viv`、`skin.viv`、`car.ini`、`vehicle.ini` が必要です。ほかのフォルダー用のファイル（`FrontEnd`、`audio`）はコピーしないでください。
4. `Cars\Cars.ini` の最後に `[car38]` を追加します（[書き方の例](#add-a-car)）。`name` はフォルダー名、`mfrname` と `displayname` はメーカーと車名、`class` は 1（最速）～5（最も遅い）です。ランダムの対戦相手は同じクラスから選ばれます。
5. 次の車は `[car39]` です。番号を飛ばすと、その後ろの車は読み込まれません。

車名の画像、バッジ、メーター、音のファイルは[この表](#optional-files)にあります。なくても車は使えます。詳しい説明は zip 内の `readme.txt` にあります。

**使われていない一般車：** ゲームには救急車（`tamblnce`）、消防車（`tfiretrk`）、スクールバス（`tschlbus`）が入っています。[この例](#traffic-cars)のように追加すると道路に出ます。1 レースで使う一般車は最大 14 種類で、レースごとに選び直します（ini の `TrafficKinds` で 40 まで）。

**MOD を外す前に：** `Cars\Cars.ini` をバックアップに戻すか、追加した部分を消してください。残したまま外すと、レースの開始時にゲームが落ちます。

**既知の問題：** 車そのものの不具合は直せません（元の車と入れ替えて落ちる車は、追加しても落ちます）／車名に日本語は使えません／`Cars.ini` の車が多いほど起動に時間がかかります。

**不具合の報告：** プレイ中、ログはディスクに書き込みません（DXVK 版の DXVK 自身のログも含む）。ログはエラーのウィンドウが出て落ちたときだけ保存されます。それ以外の場合は `Mod\NFSHP2-host.ini` を `Log=1` にし、もう一度起きるまで遊んでから、`Mod\NFSHP2-mods.log`（ASI 版は `scripts\NFSHP2-mods.log`）を [Issue](https://github.com/m002017jp/NFSHP2-AddedCars-Mod/issues) に添付し、どの車で起きたかを書いてください。ログには PC のフォルダー名が含まれることがあるので、公開する前に中身を確認してください。

---

## 繁體中文

替 *Need for Speed: Hot Pursuit 2*（PC 版）**加入新車，不用取代任何原廠車**。Car Select 最多可以多 218 台。**本 mod 不含任何車。**

- 加入的車全部排在同等級的原廠車後面，原廠車和它們的順序不變。
- 加入的車一律已解鎖，對手也會開。有警車塗裝的車，警察會開，Be the Cop 也可以選。
- 每台車可以有自己的車名、車廠、性能數字、廠徽、車名圖、儀表板、喇叭和引擎聲。
- 也可以加入新的一般車。
- 存檔格式不變，也不修改遊戲檔案。
- 不支援多人連線。Tournament 和生涯賽事只能選原廠車。加入的車沒有自己的紀錄（獎金和總計照算）。重新啟動遊戲後，不會停在上次開的新增車。

**Added Cars 和 Car Slots 的差別：** Added Cars 讓你有更多車可以選，[Car Slots](https://github.com/m002017jp/NFSHP2-CarSlots-Mod) 讓更多車同場比賽。

**需求：** 只支援 `nfshp2.exe` **v2.42 No-CD fixed**、Windows 10 / 11、至少一台要加入的車。

**套件：** 標準版（Standard）適合大多數玩家，DXVK 版需要 Vulkan 1.3，ASI 版給 Ultimate ASI Loader 使用。**只選一種**，不要混用。也在用其他 NFSHP2 mod 的話，請選同名套件。Weather 0.9.6.1、Car Slots 1.0.1.0 和 Track Slots 1.0.0.0 的 mod host 相同，順序沒有關係；更舊的版本，或 PS2 Physics 0.9.9.0、PS2 AI 0.9.9.0，請先複製它們，最後才複製本套件。

**安裝：** 關閉遊戲，標準版／DXVK 版把 `d3d8.dll` 與 `Mod`、ASI 版把 `scripts` 與 `Mod` 複製到 `nfshp2.exe` 所在的資料夾。

**加入一台車：** 以一台原本要取代 911 Turbo（`911t`）的車為例。

1. 先備份 `Cars\Cars.ini`。
2. 把 `Cars\911t` 資料夾複製一份，改名為 `mycar`（只用英文字母和數字，最多 11 個字元）。
3. 把那台車的檔案複製到 `Cars\mycar`，不是 `Cars\911t`。一定要有 `car.viv`、`skin.viv`、`car.ini` 和 `vehicle.ini`。給其他資料夾（`FrontEnd`、`audio`）的檔案不要複製。
4. 在 `Cars\Cars.ini` 最後加上 `[car38]`（[寫法範例](#add-a-car)）。`name` 是資料夾名稱，`mfrname` 和 `displayname` 是車廠和車名，`class` 是 1（最快）到 5（最慢）。隨機對手會從同一個等級抽。
5. 下一台是 `[car39]`。跳號的話，後面的車不會被讀取。

車名圖、廠徽、儀表板和聲音的檔案見[這張表](#optional-files)，沒有也能用。詳細說明見 zip 內的 `readme.txt`。

**沒用到的一般車：** 遊戲裡本來就有救護車（`tamblnce`）、消防車（`tfiretrk`）和校車（`tschlbus`）。照[這個範例](#traffic-cars)加進去，就會出現在路上。一場比賽最多用 14 種一般車，每場重新抽（ini 的 `TrafficKinds` 可以加到 40）。

**移除 mod 之前：** 請先換回備份的 `Cars\Cars.ini`，或刪除加入的段落。留著就移除的話，比賽一開始遊戲就會當掉。

**已知問題：** 本 mod 不能修好有問題的車（取代原廠車時會當掉的車，加進來一樣會當掉）／車名無法顯示中文／`Cars.ini` 裡的車越多，遊戲啟動越久。

**回報問題：** 遊玩時不會把 log 寫進硬碟（DXVK 版的 DXVK 自己的 log 也一樣）。只有遊戲跳出錯誤視窗當掉時才會存下 log。其他問題請先把 `Mod\NFSHP2-host.ini` 的 `Log` 設成 1，玩到問題再次出現，再到 [Issue](https://github.com/m002017jp/NFSHP2-AddedCars-Mod/issues) 附上 `Mod\NFSHP2-mods.log`（ASI 版是 `scripts\NFSHP2-mods.log`），並說明是哪一台車。log 可能含有你電腦的資料夾名稱，公開之前請先看過內容。

---

Fan-made mod by Mori. Freeware; the source code is not published. See [LICENSE.txt](LICENSE.txt). Not affiliated with or endorsed by Electronic Arts. *Need for Speed* and *Hot Pursuit* are trademarks of Electronic Arts Inc.
