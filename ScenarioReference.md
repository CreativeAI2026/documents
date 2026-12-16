# 物語班リファレンス(events.json フォーマット)

物語班が手書きする `events.json` の **フォーマット** を定める。`portrait` の立ち絵キーや `itemKey` / `weaponKey` のキーの一覧は [`ScenarioCatalog.md`](./ScenarioCatalog.md) を見る。

機能ごとの使い方(手順・例・困ったとき)は、別ページにまとめている。

| ページ | 内容 |
| ------ | ---- |
| [`ItemUse.md`](./ItemUse.md) | アイテムを使う調べ方(`useItem`) |

---

## events.json フォーマット

```jsonc
{
  "events": [
    {
      "id": "station_awakening",   // シーン上のトリガーとこの id を対応させる
      "conditions": [              // すべて満たすと発火(AND)
        { "type": "progress", "value": 5 }             // 進行度がちょうど 5 のとき発火(== 判定)
      ],
      "steps": [
        // portrait を書かない line = 地の文(ナレーション)。立ち絵も名前欄も出ない
        { "kind": "line", "text": "雨音の向こうで、古いレコードが途切れ途切れに鳴っている。" },

        // speaker を書かなければ、立ち絵定義の表示名(アオイ / スミレ / ハリボテ / 蓄音機)がそのまま出る
        { "kind": "line", "portrait": "aoi_surprised", "text": "……知らない天井だ。ここは駅舎、なのか？" },
        { "kind": "line", "portrait": "haribote_normal",   "text": "覚醒ヲ確認。外傷ナシ。" },

        { "kind": "line", "text": "待合室の奥、壊れた照明の下で人影が動いた。" },

        // 正体を伏せる: 右の立ち絵を暗く沈め、名前も ？？？ に差し替える
        { "kind": "command", "command": "portrait.right.obscure" },
        { "kind": "line", "speaker": "？？？", "portrait": "sumire_fear",
          "text": "<whisper>あの……倒れていたあなたを運んだのは、その子です。</whisper>" },

        { "kind": "command", "command": "portrait.right.reveal" },   // 明かす
        { "kind": "line", "portrait": "sumire_wry_smile", "text": "ご、ごめんなさい。明るいところが少し苦手で……。" },

        { "kind": "battle" },                                    // 戦闘(敵はシーンのトリガーに配線。JSON に敵は書かない)

        { "kind": "command", "command": "portrait.left.jump" },  // アオイの立ち絵を跳ねさせる
        { "kind": "line", "portrait": "aoi_surprised",
          "text": "<wait=0.25><shake><shout>蓄音機までしゃべるのか……。</shout></shake>でも、敵意はなさそうだ。" },

        { "kind": "line", "portrait": "sumire_resolve", "text": "……助けてくれたのね。これで、身を守って。" },
        { "kind": "giveWeapon", "weaponKey": "scythe", "message": "錆びた鎌を手に入れた。" }, // 武器を渡す → WeaponManager。最初の1本なら武器切替UIが出る。渡すと入手演出(3Dモデル+文)が出る

        { "kind": "choice", "flag": "girl_choice", "options": [   // 選んだ値を flags["girl_choice"] に書く
            { "text": "一緒に行く",   "value": "together" },
            { "text": "ひとりで行く", "value": "alone" }
        ]},
        // 選択直後に同じflagを読む。選んだ枝だけ実行し、その後は共通のlineへ合流する
        { "kind": "branch", "flag": "girl_choice", "cases": {
            "together": [
              { "kind": "line", "portrait": "sumire_smile", "text": "一緒に行けるなら心強いです。" }
            ],
            "alone": [
              { "kind": "line", "portrait": "sumire_wry_smile", "text": "気をつけてくださいね。" }
            ]
        }},
        { "kind": "line", "portrait": "aoi_normal", "text": "…そうか。" }
      ],
      "nextProgress": 6            // 終了時に進行度を 6 へ。5 でなくなるので入り直しても二度と発火しない=1回きり
    },
    {
      "id": "robot_supply",
      "conditions": [
        { "type": "progress", "value": 7 }
      ],
      "steps": [
        // 場面転換: ウィンドウだけ引っ込めて間を置き、戻して地の文から入り直す
        { "kind": "command", "command": "window.hide" },
        { "kind": "command", "command": "wait", "arg": "0.45" },   // wait は arg(秒)が必須
        { "kind": "command", "command": "window.show" },
        { "kind": "line", "text": "少女と蓄音機が、ホーム脇の倉庫から旅支度を運んできた。" },

        { "kind": "line", "portrait": "haribote_normal", "text": "補給物資ヲ渡ス。受ケ取レ。" },
        { "kind": "giveItem", "itemKey": "apple", "message": "傷のあるりんごを手に入れた。" }, // itemKey で ItemData を引いて1個渡し、入手演出(絵+文)を出す
        { "kind": "giveItem", "itemKey": "umbrella" },   // message 省略 = 「傘を手に入れた。」を自動生成。1ステップ1個なので複数渡すなら並べる
        { "kind": "line", "portrait": "aoi_smile", "text": "助かるよ。" }
      ],
      "nextProgress": 8
    },
    {
      "id": "girl_reunion",
      "conditions": [
        { "type": "progress", "value": 8 },
        { "type": "flag", "key": "girl_choice", "value": "together" }   // 「一緒に行く」を選んだ人だけ発火
      ],
      "steps": [
        { "kind": "line", "portrait": "sumire_smile", "text": "ここまで<emphasis>一緒に</emphasis>来られたね。" }
      ],
      "nextProgress": 9            // 必須。進行度を 9 へ進め、8 でなくなるので二度と発火しない
    },
    {
      "id": "locked_door",
      "conditions": [
        { "type": "progress", "value": 10 },
        { "type": "hasItem", "itemKey": "mysterious_key" }   // 「謎の鍵」(大事なもの)を所持していれば発火
      ],
      "steps": [
        { "kind": "line", "portrait": "aoi_normal", "text": "この鍵で開きそうだ。" }
      ],
      "nextProgress": 11
    },
    {
      "id": "key_inventory_check",
      "conditions": [
        { "type": "progress", "value": 11 }
      ],
      "steps": [
        { "kind": "line", "text": "扉の先で、手元の荷物を確かめた。" },
        // conditionsのhasItemは「発火するか」。branchのhasItemは「会話内のどちらの枝を再生するか」
        { "kind": "branch", "hasItem": "card_key",
          "then": [
            { "kind": "line", "portrait": "aoi_normal", "text": "カードキーも手元にある。" }
          ],
          "else": [
            { "kind": "line", "portrait": "aoi_question", "text": "カードキーを探しておこう。" }
          ]
        },
        // 所持・未所持のどちらでも共通のlineへ合流し、イベントのnextProgressへ進む
        { "kind": "line", "text": "一行は荷物をまとめ、探索を続けた。" }
      ],
      "nextProgress": 12
    }
  ]
}
```

### フィールド

| フィールド | 必須 | 内容 |
| ---------- | ---- | ---- |
| `id` | ○ | イベント識別子。**物語班が命名する**(イベント内容がわかる snake_case = **小文字の英字・数字・`_` だけ**。例: `cave_encounter`。大文字や記号・日本語は取り込み時にエラー)。シーン上のトリガーとこの id を対応させる(座標は JSON に書かない)。**全イベントで一意**にする |
| `conditions[]` | ○ | 発火条件。すべて満たす(AND)と発火。`repeat` を省略したイベントは **`progress`(`value` でちょうど一致)を必ず1つ含む**。`repeat` を書いたイベントは `progress` を省略でき、`"min"` / `"max"` で「この進行度以上・以下・範囲」も書ける。`flag` / `hasItem` は分岐に任意で足す(下の「条件タイプ」参照) |
| `steps[]` | ○ | 会話ステップの並び。`line` / `choice` / `setFlag` / `giveItem` / `giveWeapon` / `useItem` / `battle` / `command` / `branch` |
| `repeat` | | 何回発火するか。省略 = **進行度で1回きり**(下の `nextProgress` で進めて一致しなくなる)。`"once"` = 見終えたら二度と発火しない(進行度は進めなくてよい)。`"always"` = 条件が揃うたびに何度でも発火する(進行度は進めない) |
| `activation` | | 発火のさせ方。省略 = `"auto"`(範囲に入ったら自動)。`"interact"` = プレイヤーが近づいて [E] を押したときだけ(置き物を調べる形)。`interact` のイベントは `EventInteractor` で置き、`battle` は書けない。**`useItem` を含むイベントは `"interact"` が必須** |
| `nextProgress` | 下記 | 終了時に進める進行度。`progress` の `value` **より大きく**する。`repeat` を省略した(進行度で1回きりの)イベントでは**必須**で、進行度が進んで `value` と一致しなくなるので二度と発火しない。`"once"` では任意、`"always"` では**書けない** |

### ステップの種類 (`steps[]` の `kind`)

| kind | フィールド | 動き |
| ---- | ---------- | ---- |
| `line` | `text`(必須) / `speaker` / `portrait` | 1行しゃべる。送り入力まで待つ |
| `choice` | `flag`(必須) / `options[]`(必須・**2〜3個**・`text` と `value`) | 選択肢を出し、選ばれた `value` を `flags[flag]` に書く |
| `setFlag` | `flag`(必須) / `value`(必須・空文字可) | `flags[flag]` に `value` を書く。`value` を空文字にするとフラグを空に戻す。画面には何も出ない |
| `giveItem` | `itemKey`(必須) / `message` | アイテムを1個渡し、**入手演出**(絵 + 文)を出す。1ステップ1個・複数渡すなら並べる |
| `giveWeapon` | `weaponKey`(必須) / `message` | 武器を渡し、**入手演出**(3Dモデル + 文)を出す |
| `useItem` | `accept[]`(必須) / `consume`(必須) / `wrong`(必須) / `prompt` / `used` / `onCancel` / `onWrong` / `speaker` / `portrait` | 持ち物から1つ選ばせ、正解なら次へ進む。間違いは `wrong` を出して選び直し。`activation` は `"interact"` 必須・`branch` の中には置けない。書き方は [`ItemUse.md`](./ItemUse.md) |
| `battle` | なし | 戦闘。敵は JSON に書かず `EventTrigger` に配線する |
| `command` | `command`(必須) / `arg` | 会話UIの**演出コマンド**を1つ実行する(下表) |
| `branch` | `flag` + `cases`、または `hasItem` + `then` / `else`（同時指定不可） | 一致する枝だけ実行して共通の続きへ合流。未一致・空の枝はスキップ。**分岐は1段まで**で、枝内は `line` / `giveItem` / `giveWeapon` / `command` のみ。枝内の `choice` / `branch` / `battle` / `useItem` は禁止。`nextProgress` はイベントに1つだけ |

> **`message` は省略可**。省略すると `giveItem` は `{アイテム名}を手に入れた。` を自動で組み立てる。`giveWeapon` は自動で組み立てないので、省略すると文なし(3Dモデルだけ)で表示される。
> `giveWeapon` の 3Dモデルは `WeaponData` にまだモデル参照が無いため、当面はダミーモデルで表示される。

> **`choice` の選択肢は 2個か3個**。
> **1つの `text` は全角19文字くらいで改行が入り、2行(≒38文字)を超えると文字が縮む**。長い選択肢は
> 要点だけを書き、詳しい説明は直前の `line` に置く。

### text の演出タグ (`line` の `text` / `message` で使える)

| タグ | 効果 |
| ---- | ---- |
| `<wait=0.5>` | その位置で文字の表示を 0.5 秒止める(0〜10秒) |
| `<shake>〜</shake>` | 小刻みに揺らす |
| `<whisper>〜</whisper>` | 85%サイズ＋薄い青灰色にする |
| `<shout>〜</shout>` | 115%サイズ＋太字にする |
| `<emphasis>〜</emphasis>` | 水色の太字で強調する |
| `<speed=2>〜</speed>` | 文字送りの速さを倍率で変える(2 で2倍速、0.5 で半分。0.1〜5)。`</speed>` で元の速さに戻る |
| `<auto=1.5>` | 行のどこかに書くと、表示しきってから 1.5 秒後に**送り入力なしで次へ進む**(0〜10秒)。送り入力を押せばすぐ進む。唸り声など「間を置いて続けたい声」用 |

- 上記以外の `<...>` は **TextMeshPro のタグとしてそのまま通す**(`<color=#FF0000>` など)。
- `portrait` を**書かない**と**地の文(ナレーション)**になる。立ち絵も名前欄も出ず、履歴では `NOTE` 扱いになる。
- `speaker` を `？？？` にすると**立ち絵を隠したまま**しゃべる(正体を伏せる演出)。

### 演出コマンド (`command` ステップの `command`)

| command | `arg` | 効果 |
| ------- | ----- | ---- |
| `window.hide` / `window.show` | — | 会話ウィンドウだけ隠す/戻す(立ち絵と背景を見せる) |
| `portrait.left.hide` / `portrait.right.hide` | — | 左/右の立ち絵を消す |
| `portrait.left.obscure` / `portrait.right.obscure` | — | 左/右の立ち絵を暗く伏せる(正体を隠す) |
| `portrait.left.reveal` / `portrait.right.reveal` | — | 伏せた立ち絵を戻す |
| `portrait.left.shake` / `portrait.right.shake` | — | 立ち絵を揺らす(動揺・被弾) |
| `portrait.left.jump` / `portrait.right.jump` | — | 立ち絵を跳ねさせる(驚き・喜び) |
| `wait` | **必須**(秒。0〜10) | その秒数だけ間を置く |
| `conversation.close` | — | 会話ウィンドウを閉じる(イベントは続く)。**イベントの最後と `battle` の直前は自動で閉じる**ので、そこには書かなくてよい |
| `portrait.show` | **必須**(portrait キー) | セリフなしで、そのキャラの立ち絵を立ち位置に出す(登場)。消すのは `portrait.left.hide` / `portrait.right.hide` |
| `background.black` | — | 会話の背景(立ち絵・ウィンドウの背面)を即座に真っ暗にする。会話が終わると自動で消える |
| `background.black.fill` | 秒数(省略時 1。0〜10) | 背景が透明から黒へフェードして暗転する(フェード完了まで待つ) |
| `background.black.clear` / `background.clear` | 秒数(省略時 1。0〜10) | 暗転が薄れて消えていく(フェード完了まで待つ)。`black` / `fill` / `color` で出した幕を消す |
| `background.color` | **必須**(色) | 背景を指定色で即座に覆う。色は `#RRGGBB` か `white` / `red` など。回想の白・危機の赤など |
| `background.fill` | **必須**(`色` または `色,秒数`) | 背景が指定色へフェードして覆う。例: `#FFFFFF,1.5`。消すのは `background.clear` |
| `background.flash` | 省略可(`色` または `色,秒数`。既定 白・0.4秒) | 画面全体を一瞬光らせて薄れる(雷・被弾)。立ち絵やウィンドウの上に重なる |
| `background.image` | **必須**(画像キー) または `キー,秒数` | 背景に画像を重ねる(既定 0.5秒でフェードイン)。キーと画像は ConversationView の **Backgrounds** に登録する(Sprite)。消すのは `background.image.clear` |
| `background.image.clear` | 秒数(省略時 0.5) | 背景画像を消す |
| `ending.caption` | **必須**(`秒数,題名`) | 画面の右下に題名を出して消す。秒数はフェードイン・フェードアウトを含めた表示時間(0〜30)。題名には `,` を含められる(最初の `,` だけで秒数と分ける)。暗転(`background.black.fill`)の上に重なるので、エンディングの題名に使う。例: `4,END1「CLOSED SPACE, CLOSED MIND」`。表示が終わるまで待つ |
| `game.title` | — | プレイを打ち切ってタイトルへ戻る(エンディングの締め)。始まったら、それ以降のステップと `nextProgress` は実行されない。**Title シーンから始めたときだけ動く**(Area01 などから直接 Play すると戻れず、警告を出してそのまま続く) |
| `camera.shake` | 揺れの大きさ(省略時 0.5。小0.2 / 中0.5 / 大1.0) | カメラを揺らす(足音・衝撃)。シーンに `CameraShakeManager` が必要 |
| `sound.se` | **必須**(音キー) | 効果音を1回鳴らす。キーと音は ConversationView の **Sounds** に登録する(SoundCue は Audio/SoundCue に置いたものを割り当てる) |
| `sound.bgm` | **必須**(`キー` または `キー,フェード秒`) | BGM を切り替える(既定 1秒でクロスフェード)。キーの登録先は SE と同じ(Sounds) |
| `sound.bgm.stop` | 秒数(省略時 1) | BGM をフェードアウトして止める |
| `door.close` | **必須**(扉の GameObject 名) | 名前で指した扉が開いていれば閉める(閉まるのを待たずに次へ進む)。閉まっていれば何もしない。名前の扉が無いときは警告だけ出す。会話の前に扉を閉めたいときに使う |
| `craft.checkMaterials` | **必須**(素材のキーをカンマで並べる。例: `apple,banana`) | 合成の素材が足りているかを調べ、足りない素材ごとに `need_<キー>` フラグを `"1"` にする(足りていれば空)。食材を**2種類以上**持っていれば、arg の素材でなくても足りているとみなして何も足さない。続けて `branch` で `need_<キー>` を見て、足りない素材だけ `giveItem` する(下の例) |

> `craft.checkMaterials` の使い方(合成の素材を、足りないぶんだけ渡す。もう持っているものは増やさない):
> ```jsonc
> { "kind": "command", "command": "craft.checkMaterials", "arg": "apple,banana" },
> { "kind": "branch", "flag": "need_apple",  "cases": { "1": [ { "kind": "giveItem", "itemKey": "apple" } ] } },
> { "kind": "branch", "flag": "need_banana", "cases": { "1": [ { "kind": "giveItem", "itemKey": "banana" } ] } }
> ```

> この表に無いコマンドは、書いても何も起きない(`camera.` / `background.` で始まるものは取り込みを通るが、動く受け手が無い)。それ以外のコマンド名は取り込み時にエラーになる。

> エンディングの流れの例(スチルを見せたあと、暗転して題名を出し、タイトルへ戻る)。スチルの間は `portrait.left.hide` / `portrait.right.hide` で立ち絵を外す。立ち絵を外すと名前欄が出なくなるので、`portrait` を書かない行には `speaker` を書く。
> ```jsonc
> { "kind": "command", "command": "portrait.left.hide" },
> { "kind": "command", "command": "portrait.right.hide" },
> { "kind": "command", "command": "background.image", "arg": "end_nt,1.5" },     // スチルを出す
> { "kind": "line", "speaker": "蓄音機", "text": "「別の船だとは思えないのです。」" },
> { "kind": "command", "command": "window.hide" },
> { "kind": "command", "command": "background.black.fill", "arg": "1.5" },       // 暗転
> { "kind": "command", "command": "ending.caption", "arg": "4,END1「CLOSED SPACE, CLOSED MIND」" },
> { "kind": "command", "command": "game.title" }                                 // 暗転のままタイトルへ
> ```

> 例: 暗い状態から始めて、数行しゃべったあとに背景を見せる。
> ```jsonc
> { "kind": "command", "command": "background.black" },
> { "kind": "line", "text": "……う……。" },
> { "kind": "command", "command": "background.black.clear", "arg": "1.5" },  // 1.5秒かけて黒が消える
> ```

### 条件タイプ (`conditions[]` の `type`)

| type | フィールド | 真になる条件 |
| ---- | ---------- | ------------ |
| `progress` | `value`(整数) **または** `min` / `max`(整数) | `value` = 進行度が**ちょうど一致**。`min` = 進行度が `min` **以上**、`max` = `max` **以下**。`min` と `max` を**両方**書くと「`min` 以上 `max` 以下」(両端を含む)の範囲になる。`value` と `min` / `max` は混ぜられない。ゲーム開始時の進行度は **0** なので、最初のイベントは `value: 0` にする。`repeat` を省略したイベントは `value` の progress が**必須**(`min` / `max` だけでは1回きりにならないのでエラー)。`repeat` を書いたイベントでは `progress` は任意 |
| `flag` | `key` / `value`(文字列) | フラグ `key` の値が `value` に一致(`choice` / `setFlag` で書き込んだ値の分岐に使う) |
| `hasItem` | `itemKey`(文字列) | その **`itemKey` の「大事なもの」を1つ以上所持**していれば真 |

> **`not`**: どの条件にも `"not": true` を付けると、「満たさないとき」に成立する(例: `{ "type": "hasItem", "itemKey": "card_key", "not": true }` = カードキーを持っていないとき)。省略は `false`。

> **`min` / `max` の使い方**: 「進行度 5 以上なら、いつでも調べられる」「進行度 5〜8 の間だけ調べられる」のような、ストーリーの順番に縛られないイベント用。`repeat` と組み合わせる。
> ```jsonc
> { "id": "bench_note", "activation": "interact", "repeat": "always",
>   "conditions": [ { "type": "progress", "min": 5 } ],               // 5 以上(ずっと)
>   "steps": [ { "kind": "line", "text": "ベンチの裏に、古いメモが挟まっている。" } ] }
> { "id": "rain_window", "activation": "interact", "repeat": "always",
>   "conditions": [ { "type": "progress", "min": 5, "max": 8 } ],     // 5〜8 の間だけ
>   "steps": [ { "kind": "line", "text": "窓の外は、まだ雨が降っている。" } ] }
> ```

> **`hasItem` の制約**: `itemKey` は [`ScenarioCatalog.md`](./ScenarioCatalog.md) の **大事なものカタログ**。**「どれか1つ持っていれば」= 特定の1 key を指定**する。複数 `hasItem` を並べると AND(=全部所持)になる。「AのkeyかBのkeyのどちらか」のような OR は無い。

> **`flag` 条件は、フラグが変わった時点でも発火を判定する**。トリガーの中に居る間にフラグが変わると、その場で条件を見直す。そのため、フラグが先に立っていると、他の条件(`progress` など)が揃った瞬間にイベントが出てしまう。先に立つ可能性があるなら、前のイベントの冒頭で `setFlag` を使って空に戻す。
> 例(合成チュートリアル): イベント5 の冒頭で `crafted` を空に戻して素材を渡す。次のイベントは `progress` = 5 と `flag` の `crafted` = `"1"` を条件にする。
> `events.json` を書かなくても、ゲーム側のコードが立てるフラグがある(下の「コードが立てるフラグ」)。

> **`battle` ステップの制約**: `steps[]` の並び順は自由だが、**`battle` は必ず会話の途中に置く**(先頭・末尾は `line`。戦闘が単独・末尾にならない)。**1イベントにつき `battle` は最大1つ**。分岐内には置かず、先頭・末尾の `line` も共通の `steps[]` に置く。

### コードが立てるフラグ

`choice` / `setFlag` と違い、ゲーム側のコードが自動で書くフラグ。`events.json` で `flag` 条件に使うときは、この表のキーと値をそのまま書く(打ち間違えても取り込みはエラーにしないので、発火しないだけになる)。

| key | value | 立つタイミング |
| --- | ----- | -------------- |
| `crafted` | `"1"` | 合成を1回でもしたとき(合成した時点で立つ)。合成画面を開いている間は会話が始まらないので、`crafted` で発火するイベントは、画面を閉じたあとに始まる |
| `need_<素材のキー>` | `"1"` / 空 | `craft.checkMaterials` を実行したとき。その素材が足りなければ `"1"`、足りていれば空(`need_apple` など。素材ごとに1つ) |

> `setFlag` で空に戻せる。先に立っていると、他の条件が揃った瞬間にイベントが出てしまうので、使う側のイベントの前に戻しておく(例: 合成チュートリアルのイベント5)。
> コードにフラグを足したときは、この表にも足す。

---
