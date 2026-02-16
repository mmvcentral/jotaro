# Translation Reference

This document contains translations of Japanese text found in the Jotaro MUGEN character files. Original Japanese/codex text is preserved here for reference.

**Note:** Command names in `jotaro.cmd` and their references in `jotaro.cns` must remain in their original encoding (Shift-JIS/CP932) for MUGEN to correctly match inputs. Only comment lines have been translated in the source files where possible.

**Removed Japanese files (content preserved below):**
- 注意書き等々.txt (Notes and Notices)
- 永久補正.txt (Permanent Correction)
- タンデム解析.txt (Tandem Analysis)
- スタンドコンボ優先順位.txt (Stand Combo Priority)
- 技表.txt (Skill List)

## Command Names (jotaro.cmd)

| Original (Japanese/Codex) | English Translation |
|--------------------------|---------------------|
| オラオラ | Ora Ora |
| スタープラチナ1 | Star Platinum 1 |
| スタープラチナ2 | Star Platinum 2 |
| スタープラチナ3 | Star Platinum 3 |
| スターフィンガー・ウ・ザ・ワールド | Star Finger - The World |
| オラオラオラ | Ora Ora Ora |
| スターフィンガー | Star Finger |
| バックドロップ | Back Drop |
| オラオラ1 | Ora Ora 1 |
| オラオラ2 | Ora Ora 2 |
| オラオラ3 | Ora Ora 3 |
| やれやれな | Yare Yare Daze |

## Section Headers (jotaro.cmd)

| Original | English |
|----------|---------|
| 必殺技系 | Special Move Commands |
| 技系 | Skill Commands |
| 二段跳び技 | Double Jump Skill |
| 二・三段の緊急技 | 2nd/3rd Emergency Recovery |
| 緊急とスタンドで出す技 | Skills with Emergency and Stand |
| スタンド参照（いずれない） | Stand Reference (if not applicable) |
| 緊急技参照（いずれない） | Emergency Skill Reference (if not applicable) |

## jotaro.def Palette Comments

| Original | English |
|----------|---------|
| スタンダードジョジョ | Standard JoJo |
| スタンダードジョジョ | Standard JoJo (pal2) |
| アニメ版ジョジョ | Anime Version JoJo |
| 上杉ジョジョ | Uesugi JoJo |
| 中杉ジョジョ | Nakasugi JoJo |
| 下杉ジョジョ | Shitasugi JoJo |
| 18歳版ジョジョ | 18-Year-Old Version JoJo |
| イージージョジョ1 | Easy JoJo 1 |
| イージージョジョ2 | Easy JoJo 2 |
| 47歳版ジョジョ | 47-Year-Old Version JoJo |
| 33歳版ジョジョ（レグは元にアク） | 33-Year-Old Version JoJo (Leg reverted to original) |
| 16歳版ジョジョ | 16-Year-Old Version JoJo |

## jotaro.cns Variable Comments

| Original | English |
|----------|---------|
| プレイヤーvar | Player Variables |
| Var(0) = 時間停止用変数 | Var(0) = Time stop variable |
| Var(1) = ターン順序 | Var(1) = Turn order |
| Var(2) = 時間停止時間 | Var(2) = Time stop duration |
| Var(3) = ジャンプ管理1（左右） | Var(3) = Jump management 1 (left/right) |
| Var(4) = ジャンプ管理2（上下） | Var(4) = Jump management 2 (up/down) |
| Var(5) = 強弱管理 | Var(5) = Strength management |
| Var(6) = 開始関連1 | Var(6) = Start related 1 |
| Var(7) = 開始関連2 | Var(7) = Start related 2 |
| Var(8) = 1:スタンド出現側、2:時間停止側 | Var(8) = 1: Stand appearance side, 2: Time stop side |
| Var(9) = スタンド出現側（連続キャンセル用） | Var(9) = Stand appearance side (combo cancel) |
| Var(11) = gethitvar(slidetime) | Var(11) = gethitvar(slidetime) |
| Var(12) = モード番号 | Var(12) = Mode number |
| Var(13) = 時間停止時ctrl変数 | Var(13) = Time stop ctrl variable |
| Var(14) = 時間停止時ターゲット用 | Var(14) = Time stop target |
| Var(15) = 時間停止時ターゲット総数 | Var(15) = Time stop target count |
| Var(16) = スタンドのtarget距離 | Var(16) = Stand target distance |
| Var(19-23) = 時間停止キャンセルフラグ1-5 | Var(19-23) = Time stop cancel flags 1-5 |
| Var(24) = pausetime用 | Var(24) = pausetime use |
| Var(25) = 同時入力（本入力） | Var(25) = Simultaneous input (main) |
| Var(26) = 同時入力（リプレイ） | Var(26) = Simultaneous input (replay) |
| Var(27) = 共通オブジェクト | Var(27) = Common object |
| Var(28) = ターンラウンド軸 | Var(28) = Turn round axis |
| Var(29) = 空条専用 | Var(29) = Jotaro exclusive |
| Var(30) = gametime | Var(30) = gametime |
| Var(31) = ダメージ | Var(31) = Damage |
| Var(32) = スタンドゲージ連続不可時間 | Var(32) = Stand gauge consecutive disable time |
| Var(33) = gethitvar(hitshaketime) | Var(33) = gethitvar(hitshaketime) |
| Var(34) = gethitvar(hittime) | Var(34) = gethitvar(hittime) |
| Var(35) = ラウンド先攻（本体helper） | Var(35) = Round first strike (main helper) |
| Var(36) = ラウンド先攻（スタンドhelper） | Var(36) = Round first strike (stand helper) |
| Var(37) = 時間停止開始 | Var(37) = Time stop start |
| Var(38) = 時間停止開始数 | Var(38) = Time stop start count |
| Var(39) = 時間停止最初不可時間 | Var(39) = Time stop initial disable time |
| Var(40) = 蹴り躱し最初不可時間 | Var(40) = Kick evade initial disable time |
| Var(41) = ターン指定 | Var(41) = Turn specification |
| Var(42) = コンボ数 | Var(42) = Combo count |
| Var(44) = KO時時経過 | Var(44) = KO time elapsed |
| Var(45) = ダメージによる攻撃軸 | Var(45) = Attack axis by damage |
| Var(46) = 相手ダメージによる攻撃軸 | Var(46) = Attack axis by opponent damage |
| Var(47) = Timeの余り | Var(47) = Time remainder |
| Var(48) = ターゲット軸On | Var(48) = Target axis On |
| Var(49) = スタンドモード | Var(49) = Stand mode |
| Var(50) = 蹴り躱し指定 | Var(50) = Kick evade specification |
| Var(51) = スタンド前後不可時間指定 | Var(51) = Stand forward/back disable time |
| Var(52) = モード番号 | Var(52) = Mode number |
| Var(53) = 2段ジャンプ指定 | Var(53) = Double jump specification |
| Var(54) = スタンドゲージ値 | Var(54) = Stand gauge value |
| Var(55) = "WINNER"表示ON/OFF | Var(55) = "WINNER" display ON/OFF |
| Var(56) = "to be continued"表示ON/OFF | Var(56) = "to be continued" display ON/OFF |
| Var(57) = ジョジョモードの名前番号 | Var(57) = JoJo mode name number |
| Var(58) = ターゲットターゲット指定 | Var(58) = Target specification |
| Var(59) = AI指定 | Var(59) = AI specification |
| fvar(0) = 攻撃軸軸 | fvar(0) = Attack axis |
| fvar(1) = 攻撃軸軸 | fvar(1) = Attack axis |
| fvar(2) = cornerpush | fvar(2) = cornerpush |
| fvar(3) = cornerpush弱い用 | fvar(3) = cornerpush weak use |
| fvar(9) = 空条オラオラX座標値 | fvar(9) = Jotaro Ora Ora X coordinate |
| fvar(10) = 空条オラオラY座標値 | fvar(10) = Jotaro Ora Ora Y coordinate |
| fvar(11) = 表示状態 | fvar(11) = Display state |
| fvar(12) = ラウンド先攻判定 | fvar(12) = Round first strike judgment |
| fvar(13) = オラオラ座標用 | fvar(13) = Ora Ora coordinate use |
| fvar(14) = 対DIO専用 | fvar(14) = Versus DIO exclusive |
| fvar(37) = AI用時間停止座標指定フラグ | fvar(37) = AI time stop coordinate flag |
| fvar(38) = バーチャルパッド指定 | fvar(38) = Virtual pad specification |
| fvar(39) = ゲームシステム番号 | fvar(39) = Game system number |

## Stand Variables (スタンドvar)

| Original | English |
|----------|---------|
| Var(0) = 時間停止用変数 | Var(0) = Time stop variable |
| Var(1) = ターン順序 | Var(1) = Turn order |
| Var(2) = 時間停止取消リプレイ | Var(2) = Time stop cancel replay |
| Var(3) = 時間停止特殊リプレイ | Var(3) = Time stop special replay |
| Var(4) = 時間停止リプレイ連続数 | Var(4) = Time stop replay consecutive count |
| Var(5) = 強弱管理 | Var(5) = Strength management |
| Var(6) = 時間停止経過時間 | Var(6) = Time stop elapsed time |
| Var(7) = 本体とのX左右 | Var(7) = X left/right with main body |
| Var(9) = 攻撃変更フラグ | Var(9) = Attack change flag |
| Var(13) = 時間停止攻撃数 | Var(13) = Time stop attack count |
| Var(14) = 時間停止経過左右指定 | Var(14) = Time stop elapsed left/right |
| Var(15) = 時間停止経過蹴り躱し | Var(15) = Time stop elapsed kick evade |

## config.txt Comments

| Original | English |
|----------|---------|
| WINNERの表示指定（var(55)の数値を変えてください） | WINNER display specification (change var(55) value) |
| 0…WINNER表示あり/"WINNER" ON | 0 = WINNER display on |
| 1…WINNER表示なし/"WINNER" OFF | 1 = WINNER display off |
| to be continuedの表示指定（var(56)の数値を変えてください） | to be continued display (change var(56) value) |
| 0…to be continued表示あり/"to be continued" ON | 0 = to be continued ON |
| 1…to be continued表示なし/"to be continued" OFF | 1 = to be continued OFF |
| スタンドゲージの表示X軸（var(0)の数値を変えてください） | Stand gauge display X axis (change var(0)) |
| +...Forward | + = Forward |
| -...Back | - = Back |
| スタンドゲージの表示Y軸（var(1)の数値を変えてください） | Stand gauge display Y axis (change var(1)) |
| +...Up | + = Up |
| -...Down | - = Down |
| メッセージアイコンの表示Y軸（var(3)の数値を変えてください） | Message icon Y axis (change var(3)) |

## jotaro_system.cns Section Headers

| Original | English |
|----------|---------|
| スタンドゲージ | Stand Gauge |
| config呼び出し | config call |
| メッセージアイコン（起動時） | Message Icon (startup) |
| メッセージアイコン（STAND ON） | Message Icon (STAND ON) |
| メッセージアイコン（DANGER） | Message Icon (DANGER) |
| メッセージアイコン（STAND CRUSH） | Message Icon (STAND CRUSH) |
| メッセージアイコン（FIRST STRIKE） | Message Icon (FIRST STRIKE) |
| メッセージアイコン（GUARD CANCEL） | Message Icon (GUARD CANCEL) |
| 共通アイコン | Common Icon |
| スタンドコンボオブジェクト | Stand Combo Object |
| 時間停止オブジェクト | Time Stop Object |
| 共通オブジェクト | Common Object |
| 共通オブジェクト（終了） | Common Object (end) |
| 技発生出（通常） | Skill activation (normal) |
| 技発生出（一の他） | Skill activation (other) |
| 技発生出（通常判定） | Skill activation (normal judgment) |
| 技発生出（強判定） | Skill activation (strong judgment) |
| 技発生出（弱判定） | Skill activation (weak judgment) |
| 技発生出（足払い） | Skill activation (foot sweep) |
| 技発生出（バグ回避） | Skill activation (bug avoidance) |
| 管理用変数使用 | Management variable use |

## CNS State Comments

| Original | English |
|----------|---------|
| 歩き | Walking |
| ジャンプ開始 | Jump Start |
| ジャンプ | Jump |
| 前蹴り上段（本体） | Forward kick high (main) |
| 前蹴り中段（本体） | Forward kick mid (main) |
| 前蹴り下段（本体） | Forward kick low (main) |
| 後蹴り下段（本体） | Back kick low (main) |
| 蹴り躱し上段（本体） | Kick evade high (main) |
| 蹴り躱し中段（本体） | Kick evade mid (main) |
| 蹴り躱し下段（本体） | Kick evade low (main) |
| しゃがみ蹴り上段（本体） | Crouch kick high (main) |
| しゃがみ蹴り中段（本体） | Crouch kick mid (main) |
| 後蹴りしゃがみ中段（本体） | Back kick crouch mid (main) |
| しゃがみ蹴り下段（本体） | Crouch kick low (main) |
| 後蹴りしゃがみ下段（本体） | Back kick crouch low (main) |
| ジャンプ蹴り上段（本体） | Jump kick high (main) |
| ジャンプ蹴り中段（本体） | Jump kick mid (main) |
| ジャンプ蹴り下段（本体） | Jump kick low (main) |
| 前蹴り上段（スタンド） | Forward kick high (Stand) |
| 前蹴り中段（スタンド） | Forward kick mid (Stand) |
| 前蹴り下段（スタンド） | Forward kick low (Stand) |
| スタンド出現 | Stand appearance |
| スタンド出現（空条） | Stand appearance (Jotaro) |
| キャンセル | Cancel |
| 投げ | Throw |
| スタンド召喚（空条） | Stand summon (Jotaro) |
| ロック前蹴り上段（本体） | Lock forward kick high (main) |
| ロック前蹴り中段（本体） | Lock forward kick mid (main) |
| ロック前蹴り下段（本体） | Lock forward kick low (main) |
| ロック蹴り躱し上段（本体） | Lock kick evade high (main) |
| ロック蹴り躱し中段（本体） | Lock kick evade mid (main) |
| ロック蹴り躱し下段（本体） | Lock kick evade low (main) |
| スタンド出現（空条） | Stand appearance (Jotaro) |
| スタンド出現（空条） | Stand appearance (Jotaro) |
| 蹴り躱し | Kick evade |
| アッパーカット | Upper cut |
| 確定 | Confirm |

## Japanese Documentation Files (Original Content)

### 注意書き等々.txt (Notes and Notices)

**1. はじめに (Introduction)**
Thank you for downloading. Please enjoy.
This character is Jotaro Kujo from "JoJo's Bizarre Adventure: Stardust Crusaders."
If you have any questions, please feel free to ask.

**2. 更新履歴 (Update History)**
- 2009/02/18: Initial release
- 2009/04/12: Star Finger addition
- 2009/07/27: Fixed bug where screen would freeze
- 2009/08/27: Added target display

**3. 基本仕様 (Basic Specifications)**
- 4 buttons: High, Mid, Low kick, Stand button
- When Stand is out, only one character can be displayed or used
- Canceling Stand button allows switching between main body and Stand modes
- Jotaro's attacks require holding forward to activate special attacks
- Power gauge affects damage; combo count affects power
- Single special moves cause guard crush; single moves are guard cancel
- config.txt allows Stand gauge and message positioning, "Winner" and "to be continued" display customization

**4. 各モードについて (About Each Mode)**

4-1. スタンドモード (Stand Mode)
- Uses Stand gauge
- Cannot run
- Cannot use kick evade
- Special moves and skills are available
- Single jump is disabled; double jump is available
- When hit, main body takes damage and Stand gauge decreases
- When Stand gauge reaches 0, becomes Stand Crash and cannot act until next round

4-2. 時間停止ゲージ (Time Stop Gauge - Yare Yare Daze)
- Holding special button and pressing button displays/completes gauge
- Holding special button depletes Stand gauge to 0
- Cancellable moves: Special moves, skills, single special moves, single combos
- When time stop ends, Stand automatically appears until Stand appears
- When time stop side and Stand button cancel = time stop end
- Special moves become time stop gauge

4-3. 連続キャンセル (Combo Cancel)
- When main body has Stand-out attack, Stand alone performs attack (combo) skill
- When command is input, main body and opponent enter target display and Stand begins attack
- This causes combo cancel (combo) skills to combo cancel

**5. 解像度について (About Resolution)**
CPS resolution is 384x224, but when displaying on screen it is scaled to 320x240.
However, in widescreen it becomes a different resolution.
xscale = 1 to xscale = .833, yscale = 1 to yscale = 1.07 for proper display.
(Position calculations are done accordingly)
Note: With DoubleRes=0, sprites may be thin, so use DoubleRes=4 when checking resolution.

**6. その他 (Other)**
- Due to specifications for other characters, there may be cases where main body display cannot be hidden in Stand mode.

**7. 次の予定 (Next Plans)**
- Final fix (please wait)
- Star Finger addition

**8. 謝辞 (Acknowledgments)**
- Please use with respect for the original work.

**9. クレジット (Credits)**
- bad darkness (Upper cut, used opponent target feature - thanks)
- Mouser (thanks)
- H"
- y.y (thanks for throw cancel feature)
- Various others
- CAPCOM
- Shueisha
- Araki Hirohiko
- elecbyte
- Thank you for downloading

**Initial Author: Warusaki3**

### 永久補正.txt (Permanent Correction)

- In 11-player mode, opponent's target display becomes 0
- When opponent is hit by something, all become target round and ROUND VICTORY appears
- In special moves (Star Finger, Ora Ora Ora, etc.), target display becomes permanent when target display is set
- Once time stop is activated, it activates at any time (even in combo)
- "Opponent's target display becomes 0" is the only condition; activation gauge is not linked

### タンデム解析.txt (Tandem Analysis)

**About usable attacks:**
All special moves and skills from Son (main body) that can be performed
Stand combo
Single special moves, combo (single attack)
Throw, jump attack, air attack are not usable

**About attack switching:**
When other button is Stand combo → execute Stand combo
When other button is not Stand combo → switch to normal attack
When Stand combo ends → other attacks become single attack
When switched attack → other attacks become single attack
The above does not apply; even if special move is performed, it is not counted

**About combo cancel:**
Single attack = all skill combo cancel
Stand combo = all skill combo cancel except end
Switched attack combo cancel range = other above
- When Star Finger's X-axis attack is Stand combo's middle (including end) → other Star Finger's X-axis attack = "combo cancel"
- When Star Finger's X-axis attack is Stand combo's end or Stand combo unrelated single attack → other Star Finger's X-axis attack = "combo cancel disabled"
- When Star Finger's X-axis attack is skill or switched attack → combo cancel range does not change
- "Combo cancel" switched attack = other skill or skill combo cancel
- "Combo cancel disabled" switched attack = other skill or skill does not combo cancel
- In opponent mode, all are "combo cancel"

**Character diagram (Diagram: → = execute, ↓ = combo cancel, () = Stand combo, [] = switched attack)**
Start 1st turn: High, High, Mid, 236 attack, High, Strong high, Strong mid, Strong high, Strong mid, Strong high, Mid, Low
Activation 1st turn: (High mid) ↓ 236 attack → [Mid] ↓ (Strong high strong mid high mid) → [Strong mid] → Low → Low
Start 2nd turn: Low, Mid, Low, Low, Mid, Low, Low, Low, Low, Mid, Low
Activation 2nd turn: Low → [Low] ↓ Low → [Low] → (Mid low) → Low → [Low] ↓ Low → [Low] ↓ (Mid low)

**About different Star Finger:**
Jotaro's Star Finger display is different from above
- Single attack = attack from previous button
  High = forward kick high
  Mid = forward kick mid
  Low = back kick low
- Single attack = all skill combo cancel
- Skills are same as above Star Finger
- This mode displays when Stand is displayed (page display axis is separate)

### スタンドコンボ優先順位.txt (Stand Combo Priority)

| Input | Result |
|-------|--------|
| High | High Low |
| High High | High High High |
| High High Mid | High High Mid Low |
| High Strong | High Strong Mid Low |
| Strong High | Strong High Strong Mid Strong High |
| Strong High Strong Mid | Strong High Strong Mid Low |
| Strong High Strong Mid Strong | Strong High Strong Mid Strong High |
| Strong High Strong Mid High Mid Strong | Strong High Strong Mid Strong High Strong Mid Strong Low |
| Mid | Mid Mid |
| Low | Low Mid Low |

### 技表.txt (Skill List)

**Main Body Mode:**
- 6+Mid: Ora Ora
- 6+Low: Star Platinum
- 3+Low: Star Finger (when available)
- 421+button: Back Drop
- 236+S: Stand thrust out (execute from Stand mode)

- 236+button+button: Ora Ora Ora
- 214+button+button: Star Platinum (when available, when mid with S for activation)
- 2 rotations+button+button: Yare Yare Daze (requires 2 gauges)
- 6 Mid High 6S: Star Finger - The World (requires 3 gauges)

**Stand Mode:**
- 6+Mid: Stand combo (B is always available, X is combo cancel disabled)
- 236+Mid: Ora Ora (空条用, combo for activation, taunt cancel in air)
- 214+Mid: Star Platinum (第四段で追加攻撃)
- 623+Mid: Star Finger (when available)
- 421+Mid: Back Drop

- 236+button+button: Ora Ora Ora (空条用, taunt cancel in air)
- 214+button+button: Star Platinum (when available, mid with S for activation & main body execute)
- 2 rotations+button+button: Yare Yare Daze (requires 2 gauges)
- 6 Mid High 6S: Star Finger - The World (requires 3 gauges)

**Notes:**
- Stand's Ora Ora is Star Platinum for combo cancel
- Stand thrust out is Star Platinum for combo cancel
- Cancel attack from forward Star Platinum is Star Finger for combo cancel
- Jotaro's special activation (後述, 前述, 技の元) are managed by stateno, so consider appropriately, but do not make excessive changes
- For display, config displays position
- Configurable: Stand gauge X axis, Y axis, message Y axis, WIN display setting, ToBeContinued display setting
- Using gauge at gauge max causes combo from skill 1 bar to not connect (11 bar combo)
