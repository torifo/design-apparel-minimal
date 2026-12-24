# FORM — design-apparel-minimal Spec

**Status:** Approved  
**Author:** torifo  
**Created:** 2026-05-18  
**Updated:** 2026-12-24

---

## 1. Overview

### Problem Statement
ミニマルファッション志向の若者（20–26歳・デザイン系）は、「ミニマル」を謳うブランドサイトでも装飾が多すぎる・余白が怖くて詰め込まれている・アニメーションが過剰と感じており、本当の「引き算」を体現したサイトがない。

### Goal
建築事務所のポートフォリオとクワイエットラグジュアリーを美学的出発点とした架空ブランド「FORM」のランディングページを実装する。極端な余白・1pxボーダーのみ・アニメーション最小限という制約の中で美しさを生む技術を検証する。

### Non-Goals
- カート・決済機能
- CMS連携
- ダークモード（白のみに集中）

### Background
- FORMは本デザイン研究のために作成した架空ブランドであり、実在のブランド・店舗・商品ではない
- `design-apparel-minimal` リポジトリ、`design.apparel-minimal.riumu.net` 独自ドメイン予定
- 同シリーズで最もアニメーション量が少ない。制約が設計の核

---

## 2. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | minimal（20–26歳・設計思考） | ページを開いた瞬間に「余白の美学」を感じたい | ブランドの哲学が即座に伝わる |
| US-02 | minimal | 商品のシルエット・素材情報を静かに確認したい | 不要な視覚ノイズなしに判断できる |
| US-03 | minimal | ブランドのスタンスを短く・明確に読みたい | 長い説明なしに共感できる |
| US-04 | minimal | どのデバイスでも同じ緊張感ある体験を得たい | 空間の質が保たれている |

### Acceptance Criteria (EARS notation)

**US-01: 余白の体験**
- WHEN ページが読み込まれた THEN コンテンツがフェードイン（0.6s）で現れ、寸法の数字と線だけが動き、余白が全体の60%以上を占める
- WHEN ヒーローを見た THEN 装飾なし・画像なし・タイポグラフィのみのレイアウトが確認できる
- WHEN 最初の画面を見た THEN FORM の字が線の上に立ち、文と寸法が 4 列の線と同じ足元の高さにそろっている
- WHEN ページを眺めた THEN 1pxの線以外の装飾要素がない

**US-02: 商品の静的ブラウズ**
- WHEN ユーザーが商品グリッドに到達した THEN 4枚が厳格な等幅グリッドで整列している
- WHEN 商品カードにホバーした THEN scale(1.02) のごく微小なズームのみ（他効果なし）
- WHEN 商品名を見た THEN タイポグラフィのみで価格と名前が表示される。狭い列では名前の下に価格が積まれ、段の中で高さがそろう

**US-03: ブランドスタンスの確認**
- WHEN 黒背景反転セクションに到達した THEN 白テキストで短いステートメントが2段組で読める
- WHEN 読んだ THEN 50語以下で完結している

**US-04: 全デバイス対応**
- WHEN 360px幅で閲覧した THEN グリッドが2カラムに変わり横スクロールが発生しない（320pxでも崩れない）
- WHEN 760px未満で「Menu」を押した THEN 3つの節へのリンクが開き、選ぶと閉じてその節へ移る
- WHEN デスクトップで閲覧した THEN padding/margin がモバイルの1.5倍以上になる

---

## 3. Functional Requirements

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | テキストのみヒーロー（画像なし） | P0 | 超大型Bebas Neue。右の列は寸法の欄 |
| FR-02 | 厳格4カラム商品グリッド | P0 | グリッドブレイクなし |
| FR-03 | 黒背景反転セクション（Philosophy） | P0 | 白テキスト2段組 |
| FR-04 | 素材リストセクション（テキストのみ） | P1 | 素材名・産地・特性 |
| FR-05 | 1商品フィーチャーセクション（全幅） | P1 | 詳細テキスト付き |
| FR-06 | フッター（1pxボーダー+最小リンク） | P1 | |
| FR-07 | 入りはフェードインのみ。動くのは寸法の数字と線だけ | P0 | 下から浮き上がる演出はなし |
| FR-08 | ナビゲーション（テキストのみ、1px下ボーダー） | P0 | アイコン不使用。760px未満は「Menu」の文字で開く |
| FR-09 | グレースケール商品画像 | P0 | Unsplashの写真にgrayscale(100%) |
| FR-10 | モバイルファースト対応（360px基準） | P0 | |
| FR-11 | テクスチャ・グレイン・カーソムカーソル不使用 | P0 | 制約として明記 |

---

## 4. Architecture

### Page Structure

```
index.html
├── <header>                       # テキストロゴ、1px下ボーダー、上に残る。中に <nav>
├── <section class="hero">         # テキストのみ、巨大Bebas Neue + 余白 + 寸法の欄
├── <section id="collection">      # 厳格4カラムグリッド
├── <section id="philosophy">      # 黒背景反転、白テキスト2段組
├── <section id="materials">       # テキストリスト（素材表）
├── <section class="feature">      # 1商品フィーチャー（写真 + 文の2段組）
└── <footer>                       # 1px上ボーダー + コピー + 架空ブランドの断り
```

### Component Responsibilities

| Component | Responsibility |
|-----------|---------------|
| Nav | 存在を主張しない。ブランド名とページリンクのみ |
| Hero | タイポグラフィのみで最大のインパクト。余白がコンテンツ。右の列は図面の表題欄に見立てた寸法 |
| Collection | 整列と均等で信頼感を出す。発見感より安心感 |
| Philosophy | 唯一のドラマ。白↔黒の反転で空間のアクセント |
| Materials | 透明性の証明。装飾不要、テキストのみ |
| Feature | 一点集中。商品詳細への想像力を喚起 |

### Key Design Decisions

| Decision | Chosen | Rationale | Rejected alternatives |
|----------|--------|-----------|----------------------|
| テーマ | ライトモード（ほぼ白） | ミニマルの哲学そのもの。余白=空間 | ダークモード（ARCHと被る） |
| Display font | Bebas Neue | 大文字専用コンデンスで圧倒的な存在感。他3サイトと差別化 | Helvetica Neue（ライセンス）、Futura（古い） |
| Body font | Outfit | 幾何学的・現代的・クリーン。Bebasとの対比 | DM Sans（他サイトで使用）、Inter（汎用すぎ） |
| グリッド | 厳格等幅（ブレイクなし）。4列の線（0・25・50・75%）を、ヒーロー・商品・理念・素材・特集で共有する | 建築的整列。グリッドブレイクは「賑やかさ」につながる。線を共有すると、離れた文字も意図した位置に見える | 非対称（ARCHと同質化） |
| アニメーション | 入りはopacity 0.6sのみ。例外は寸法の数字と線（「測る」動き）の1か所だけ | 下から浮き上がる動きは「動き」を感じさせすぎる。寸法だけを動かすと、線が飾りでなく測った長さとして読める | slideUp（FORMには過剰） |
| カーソル | デフォルト | 装飾的カーソルは余計なもの。哲学と一致 | カスタム（LUEURやARCHに任せる） |
| Grain/Texture | 使用しない | ノイズは「引き算」の思想に反する | 薄いGrain（それでも余計） |
| Hero | 画像なし・テキストのみ | 写真は情報過多。タイポグラフィだけで世界観を出す | 写真あり（他3サイトと同質化） |
| 写真 | 商品名と中身が合うものだけ。白黒にし、人の顔でなく服が見える所を切り出す。コートは一覧と特集で同じ1着 | 別々の写真でも調子がそろい、1つの店の一覧に見える | 番号で引く見本写真（風景が出て、商品名と合わない） |
| 砂色のアクセント | 選んだ所だけ（キーボードで選んだ所の枠と、なぞって選んだ文字の地） | ふだんの画面は白・黒・灰のまま保てる | 線や見出しに色を付ける（静けさが崩れる） |

---

## 5. Design System

### Color Palette
```css
--bg:           #FAFAFA;   /* ピュアに近いホワイト */
--bg-sub:       #F4F4F4;   /* わずかに沈んだ白 */
--bg-dark:      #111111;   /* 反転セクション用 */
--fg:           #111111;   /* ほぼ黒 */
--fg-muted:     #666666;   /* 添え書きの文字（黒い面では #A8A8A8、文は #CFCFCF） */
--border:       #E0E0E0;   /* 1pxの線専用。文字には使わない */
--accent:       #D4C4A8;   /* ウォームサンド（唯一の暖色）。なぞって選んだ文字の地 */
--accent-dark:  #8A7A60;   /* 深サンド。キーボードで選んだ所の枠 */
```

### Typography
```css
--font-display: 'Bebas Neue', 'Bebas Fallback', 'sans-serif-condensed', sans-serif;  /* 大文字専用 */
--font-body:    'Outfit', 'Noto Sans JP', sans-serif;
```
- Google Fonts CDN から読み込み（返事を待たずに画面を出し、届いたら差し替える）。`Bebas Fallback` は手元の Impact の幅と足元を Bebas Neue に合わせた代わりの字体
- 読み込む太さ：Bebas Neue 400、Outfit 300（商品名）・400、Noto Sans JP 400
- Bebas Neue は見出し・ロゴ・全大文字テキストのみ
- 日本語は Noto Sans JP 400。細さではなく、灰色と行の高さ（1.9）で静かに見せる

### Spacing & Motion
```css
--ease: cubic-bezier(0.4, 0, 0.2, 1);  /* 精密・機械的 */
/* --head: 64px（760px以上は72px） / --gutter: clamp(1.5rem, 5vw, 4rem) / --sec: 5rem（760px以上は8rem） */
/* reveal: opacity 0→1, 0.6s, no transform */
/* product hover: scale(1.02), 0.35s */
/* 触ったときの動き: 200〜350ms、押したとき 80ms で scale .97 */
```

---

## ボタンと配置の決まり（2026-12）

| 項目 | 決まり |
|------|--------|
| ボタンの大きさ | 小＝文字14px（スマホの「Menu」だけ）。標準を足すときは文字16px。どちらも高さ46px以上・太さ400・角丸0 |
| 主ボタン | 置かない。最初の画面では、買わせるより姿勢を伝える |
| 押す所の高さ | 店名・ナビ46px、スマホのメニューは1行90px前後。「Cart 0」は押せないので、線で区切った文字だけにする |
| 頭の帯 | 高さ64px（760px以上は72px）で上に残る。`scroll-padding-top` は帯の高さと同じにし、飛んだ先で節の線と帯の線を重ねる |
| スマホのメニュー | `popover`。帯の下いっぱいの白い紙に、線が左から引かれ、その上に大きな字が現れる |
| 左右の余白 | `--gutter`。帯・節・フッターの左端を同じ線にそろえる |
| 節の間隔 | `--sec`：上下80px（760px以上は128px） |
| 縦の線 | 760px以上は0・25・50・75%、760px未満は0・50%。ヒーローの縦線と商品の区切り線は同じ位置 |
| 字の足元 | 大きな欧文は線の上に立たせる（行の高さ .86、下の余白 -.13em、左の余白 -.04em）。最初の画面の文と数字は、下の線から `--foot` の高さにそろえる |
| 文字の色 | 本文 `--fg`、添え書き `--fg-muted`。`--border` は線だけ |
| 折り返し | 日本語の文は `word-break:keep-all` と `<wbr>`、英文は `.ph` で語のまとまりごと |
| その店らしい動き | 寸法の「測る」。線が数字と同じ割合（48・62・92%。表示は48cm・62cm・92%）まで伸びる間に桁が回り、最後の1目盛りでカチッと止まる（1.1秒）。開いたときに1回と、触れたとき。手本はUI Moments「Odometer Stepper」 |

---

## 9. Testing Strategy (Visual QA)

| Layer | Scenarios |
|-------|-----------|
| Desktop (1280px) | 余白60%以上確認、1pxボーダーのみ、厳格グリッド整列 |
| Mobile (360px) | 2カラム化、余白縮小だが圧迫感なし、横スクロールなし、メニューから3つの節へ行ける |
| アニメーション | 入りはopacity fadeのみ。寸法の数字と線だけが動くこと。動きを減らす設定では、入りの演出も寸法も動かないこと |
| ホバー | 商品はscale(1.02)のみ。ナビは1pxの下線が伸び、寸法は測り直す。ほかの視覚効果が発生しないこと |
| フォント | Bebas Neue（全大文字）・Outfit 正常適用確認 |
| 制約確認 | grain/texture・カスタムカーソル・ローダーが存在しないこと |
| 低い画面（1366×650） | FORM・文・寸法の3つが最初の画面に入ること |

---

## 10. Implementation Notes

- **Hero**: テキストのみ。`font-size: min(14.4vw + 4.5rem, 18rem)` で画面幅に対してスケール。低い画面では、上の余白と寸法の数字を `svh` で縮める
- **寸法**: `<dl>` に元の数字を書き、JS で桁ごとに 0〜9 の帯へ置き換える（読み上げには元の数字を残す）。線は `translate` と `clip-path` を同じ量だけ動かし、縦線の所から引き出す
- **グリッド**: `grid-template-columns: repeat(4, 1fr)` に固定。760px未満は `repeat(2, 1fr)`。区切りは `gap` ではなく各商品の左の線で引き、ヒーローの縦線と同じ位置にする
- **黒反転セクション**: `background: var(--bg-dark); color: #FAFAFA` — CSSのみで完結
- **素材リスト**: `<dl>` タグ（dt=素材名, dd=産地・特性）で実装
- **写真**: Unsplash の写真を `w`・`h`・`fp-x`・`fp-y`・`fp-z` で切り出し、`srcset` で表示の大きさに合わせる。最初の画面には写真が無いので、すべて近づいてから読む
- **グレースケール**: `filter: grayscale(100%) contrast(1.1)` を img に適用
- **reveal**: まだ画面の下にある `.reveal` にだけ JS で `.wait`（opacity 0）を付け、`IntersectionObserver` で外す。上側の余白を大きく取り、一気に下へ流しても通り過ぎた分を必ず出す
- **装飾排除の自動チェック**: 実装後 CSS 内で `cursor`, `grain`, `noise`, `transform: translate` の意図しない使用がないか確認

---

## 11. Open Questions

| # | Question | Owner | Due | Status |
|---|----------|-------|-----|--------|
| 1 | Hero のテキストは「FORM」のみか、サブテキストを加えるか | torifo | 実装時 | Open |
| 2 | Philosophyセクションのステートメント文言（日本語か英語か） | torifo | 実装時 | Open |
| 3 | `design.apparel-minimal.riumu.net` のDNS設定タイミング | torifo | 後日 | Open |

---

## References

- [spec.md（ナビゲーター）](../spec.md)
- Font: [Bebas Neue](https://fonts.google.com/specimen/Bebas+Neue), [Outfit](https://fonts.google.com/specimen/Outfit)
- Inspiration: [COS](https://www.cosstores.com), [Auralee](https://auralee.jp), [COMOLI](https://comoli.jp)
