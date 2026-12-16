# 物語班カタログ(立ち絵キー・アイテム/武器キー)

物語班が `events.json` に書く **キーの一覧**(`portrait` の立ち絵キー、`itemKey` / `weaponKey` のアイテム・武器キー)。書式そのものは [`ScenarioReference.md`](./ScenarioReference.md) を見る。

アセットやアイテムが増えたら、このページに足す。

---

## 登場人物と立ち絵

各キャラに用意する表情と、`line` ステップの `portrait` に書くキーの一覧。
キーは `{キャラ}_{表情}` の snake_case。

> 実行時はこのキー**だけ**で立ち絵・立ち位置(左/右)・名前色・タイプ音・表示名が決まる。
> **表の見出しの名前 = 画面に出る表示名**(`speaker` を書けばそちらが優先される)。

### アオイ — `aoi`

| # | 表情 | portrait キー |
| - | ---- | ------------- |
| 1 | 通常顔 | `aoi_normal` |
| 2 | 笑顔(口角が上がる程度) | `aoi_smile` |
| 3 | 困惑 | `aoi_confused` |
| 4 | 驚き | `aoi_surprised` |
| 5 | 疑問 | `aoi_question` |
| 6 | 怒り・覚悟(眉尻が上がる) | `aoi_anger` |

### スミレ — `sumire`

| # | 表情 | portrait キー |
| - | ---- | ------------- |
| 1 | 通常顔(立ち絵の顔) | `sumire_normal` |
| 2 | 怯え(涙が浮かぶ程度) | `sumire_fear` |
| 3 | 覚悟 | `sumire_resolve` |
| 4 | 笑顔 | `sumire_smile` |
| 5 | 困り笑い | `sumire_wry_smile` |
| 6 | 驚き | `sumire_surprised` |

### ハリボテ — `haribote`

| # | 表情 | portrait キー |
| - | ---- | ------------- |
| 1 | 通常顔 | `haribote_normal` |
| 2 | 思考 | `haribote_thinking` |

### 蓄音機 — `tikuonki`

| # | 表情 | portrait キー |
| - | ---- | ------------- |
| 1 | 通常顔 | `tikuonki_normal` |

---

## アイテム・武器キーのカタログ

`giveItem` の `itemKey` / `giveWeapon` の `weaponKey` に書く **文字列キーの一覧**。立ち絵の `portrait` キーと同じく、物語班はこの表のキーだけを書く。キーは英字 snake_case。

### 武器 — `giveWeapon` の `weaponKey`

| 武器 | key |
| ---- | --- |
| 剣 | `sword` |
| 弓 | `bow` |
| 鎌 | `scythe` |
| ハンマー | `hammer` |

### 装備品 — `giveItem` の `itemKey`

| 装備品 | key |
| ------ | --- |
| 充電器 | `charger` |
| イヤホン | `earphones` |
| ボールペン | `pen` |
| 腕時計 | `watch` |
| メガネ | `glasses` |

### 食材 — `giveItem` の `itemKey`

| 食材 | key |
| ---- | --- |
| りんご | `apple` |
| ぶどう | `grapes` |
| 桃 | `peach` |
| バナナ | `banana` |
| クリーム玄米クッキー | `brown_rice_cream_cookie` |
| コーヒー | `coffee` |
| みかんジュース | `orange_juice` |
| 白米 | `white_rice` |
| いちごゼリー | `strawberry_jelly` |
| 味噌汁 | `miso_soup` |

### 大事なもの — `giveItem` の `itemKey`

| 大事なもの | key |
| ---------- | --- |
| カードキー | `card_key` |
| 形見のアクセサリー | `keepsake_accessory` |
| 汚れたレコード | `dirty_record` |
| 壊れたロボット | `broken_robot` |
| 機密書類１ | `classified_document_1` |
| 機密書類２ | `classified_document_2` |
| 機密書類３ | `classified_document_3` |
| 謎の手記１ | `mysterious_note_1` |
| 謎の手記２ | `mysterious_note_2` |
| 謎の手記３ | `mysterious_note_3` |
| 謎の鍵 | `mysterious_key` |

