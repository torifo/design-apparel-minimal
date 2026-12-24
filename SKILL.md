---
name: design-apparel-minimal
description: "Minimal / quiet-luxury apparel brand landing-page design study (pure HTML/CSS/JS, no build). Use when designing a minimal, normcore, quiet-luxury fashion or brand site aesthetic — pure white x near-black x thin gray lines (warm sand only for focus), Bebas Neue x Outfit, extreme whitespace, 1px borders only, strict 4-column grid. ミニマル／クワイエットラグジュアリーなアパレルLPのデザイン参照スキル。"
---

# design-apparel-minimal (FORM)

A landing-page **design study** for a fictional minimal-persona apparel brand ("FORM" — *"only what remains"*). Pure HTML + CSS custom properties + vanilla JS, GitHub-Pages ready, **no framework / no build**. Use this as a **style reference** when building a similar aesthetic.

架空のミニマル系アパレルブランド「FORM」の LP デザイン研究。純粋な HTML + CSS Custom Properties + Vanilla JS。同種の世界観を作るときの**スタイル参照**として使う。

## When to use / 使いどころ
- **EN:** designing a minimal / normcore / quiet-luxury site — fashion, apparel, or any "quality-over-quantity" brand targeting design-minded users. Architecture-studio-portfolio feel.
- **JP:** ミニマル／ノームコア／クワイエットラグジュアリーなサイト（アパレル等、量より質を訴求するブランド）。建築事務所ポートフォリオ的な静けさ。

## Design system / デザインシステム
- **Color / カラー:** pure white `#FAFAFA` × near-black `#111111`. Captions use `--fg-muted` `#666666`; `--border` `#E0E0E0` is for lines only. Warm sand (`#D4C4A8` / `#8A7A60`) appears only on what the reader selects: text selection and the focus ring / 白 × ほぼ黒。添え書きは `#666666`、`#E0E0E0` は線だけ。砂色は「選んだ所」（なぞって選んだ文字と、キーボードの枠）だけ
- **Typography / フォント:** Bebas Neue (display) × Outfit 300 / 400 (body), with Noto Sans JP 400 for Japanese / 見出しは Bebas Neue、本文は Outfit（日本語は Noto Sans JP 400）
- **Grid / グリッド:** one set of vertical lines (0 / 25 / 50 / 75%) shared by the hero, products, philosophy, materials and focus sections; two columns under 760px / 4 列の線を全部の節で共有し、760px 未満は 2 列
- **Hero / 最初の画面:** no photo. `FORM` stands on a 1px line, and the right column is a drawing-style title block of measurements (48 cm / 62 cm / 92%) / 写真なし。FORM が線の上に立ち、右の列は図面の表題欄に見立てた寸法
- **Header & menu / 頭の帯とメニュー:** one sticky row, 64px on phones and 72px from 760px up. The phone menu opens from the word "Menu" (no icon) as a full white sheet: lines are drawn first, then large letters appear on them / 1 行の帯が上に残る。スマホは「Menu」の文字だけで開き、線、字の順に現れる
- **Buttons / ボタン:** no filled call-to-action. Type 14px or 16px, 46px or taller, weight 400, square corners / 塗りの主ボタンは置かない。文字 14px か 16px、高さ 46px 以上、太さ 400、角は丸めない
- **Signature motion / この店の動き:** "measuring" — each line extends to its own value while the digits roll, then clicks into the last step (modeled on "Odometer Stepper" in UI Moments). Entrances only fade; links just draw a 1px underline / 寸法を「測る」。線が伸びる間に桁が回り、最後の 1 目盛りで止まる。入りはフェード、リンクは 1px の下線が伸びるだけ
- **Photos / 写真:** grayscale garments that match each product name, cropped to the clothes rather than the face; the coat is the same piece in the list and the focus section / 商品名と合う服だけを白黒で。顔でなく服が見える所を切り出し、コートは一覧と特集で同じ 1 着にする
- **Aesthetic / 世界観:** architecture-studio portfolio × quiet luxury / 建築事務所ポートフォリオ × クワイエットラグジュアリー
- **UX:** extreme white space, 1px borders only, no decorative cursor, strictly enforced grid / 極端な余白・1pxボーダーのみ・装飾なし・厳格グリッド

## Tech / 技術
Pure HTML + CSS Custom Properties + Vanilla JS, Google Fonts CDN. No framework, no build step — GitHub Pages ready.

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: markup, design tokens (`:root` custom properties in `<style>`) and vanilla JS (`<script>` at the end) / ページ全体。CSS の変数も JS もこの中
- `spec.md` — decisions and values (buttons, header, spacing, lines, text colors) / 決めた値
- `DESIGN_LEARNINGS.md` — what to watch for next time / 次に作るときに効くこと
- `README.md` — full bilingual doc and series context

## How to apply / 適用方法
1. Use the `:root` custom properties in `index.html` (color/type/spacing tokens) as the design-system base; keep the white × near-black palette and the whitespace/1px-border discipline.
2. Copy `index.html` layout as the starting structure, then swap brand name, photos and content. Keep the strict grid and minimal motion.
3. Pair Bebas Neue (display) with Outfit (body) via Google Fonts, and follow the rules below.

## 流用するときの決まり / Rules when reusing
- **余白 / Whitespace**: 空いた所を物で埋めず、散っている文字を同じ線に乗せる。列の線と、文・数字の足元の高さをそろえる。 / Do not fill empty space. Put the scattered text on shared lines: the same columns and the same baseline.
- **線の上の字 / Type on a line**: 線は画面の % で引かず、見出しのすぐ下に置く。行の高さは .86、下の余白は -.13em、左は -.04em（Bebas Neue の値。字体を替えたら測り直す）。 / Place the line right under the heading, never at a percentage of the screen. The offsets are for Bebas Neue; measure again if you change the font.
- **低い画面 / Short screens**: 1366×650 でも見出し・文・寸法が最初の画面に入るように、上の余白と数字に `svh` を混ぜる。 / Mix `svh` into the top padding and the numerals so the first screen fits at 1366×650.
- **動き / Motion**: 意味のある 1 か所（ここでは寸法）だけを動かし、ほかはフェードと 1px の線だけにする。桁を長く回すときの行き過ぎは、最後の 1 目盛りだけにする。 / Move one meaningful thing only; everything else is a fade or a 1px line. Overshoot only on the last step of a long roll.
- **写真 / Photos**: 商品名と中身が合うものだけを目で見て選び、白黒で、服が見える所を切り出す。番号で引く見本写真は使わない。 / Use only photos you have looked at, in grayscale, cropped to the garment. No random placeholder photos.
- **やらないこと / Avoid**: 影・角丸・色の面・アイコンを足さない（黒い面は理念の 1 か所だけ）。押せないものをリンクやボタンに見せない。 / No shadows, rounded corners, tinted panels or icons (the black panel appears once), and nothing that looks clickable but is not.

> "FORM" is a fictional brand for this study — replace all brand/content. Full context & the apparel persona series (trend/street/vintage/minimal): see **`README.md`**.
