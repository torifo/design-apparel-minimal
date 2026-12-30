[English](#english) | [日本語](#japanese)

---

<a id="english"></a>

# FORM — design-apparel-minimal

> **"Only what remains"**

A design study exploring a fictional youth apparel brand tailored to the **minimal persona** — quality-over-quantity, normcore, quiet luxury aesthetic, targeting Japanese design-minded individuals aged 20–26.

FORM is a fictional brand created for this design study. It is not a real brand, store, or product.

## Overview

| | |
|---|---|
| **Brand** | FORM |
| **Persona** | minimal |
| **Live Site** | [design.apparel-minimal.riumu.net](https://design.apparel-minimal.riumu.net/) |
| **Custom Domain** | `design.apparel-minimal.riumu.net` |

## Design Concept

- **Color**: Pure white `#FAFAFA` × near-black `#111111` × warm sand `#D4C4A8` (only on what the reader selects)
- **Typography**: Bebas Neue (display) × Outfit (body)
- **Aesthetic**: Architecture studio portfolio × quiet luxury
- **UX**: Extreme white space, 1px borders only, no decorative cursor, grid strictly enforced, fades plus one signature motion (measurements that roll like an odometer)

## Tech Stack

- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN
- No framework, no build step — GitHub Pages ready

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。リポジトリをスキルディレクトリへリンクするだけです。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-apparel-minimal
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-apparel-minimal
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-apparel-minimal`). / エージェント再起動後、`description` に基づき自動マッチします。

## Part of

This repository is one of four design studies under the **apparel persona series**:

| Persona | Brand | Repo |
|---------|-------|------|
| trend | LUEUR | [design-apparel-trend](https://github.com/torifo/design-apparel-trend) |
| street | ARCH | [design-apparel-street](https://github.com/torifo/design-apparel-street) |
| vintage | FRAY | [design-apparel-vintage](https://github.com/torifo/design-apparel-vintage) |
| minimal | FORM | [design-apparel-minimal](https://github.com/torifo/design-apparel-minimal) |

---

<a id="japanese"></a>

# FORM — design-apparel-minimal（日本語）

> **「残るものだけを」**

若者向けアパレルショップのデザイン研究。**minimalペルソナ**（量より質・ノームコア・クワイエットラグジュアリー・20〜26歳デザイン志向）に特化した架空ブランドのサイトです。

FORMは、このデザイン研究のために作成した架空ブランドです。実在のブランド、店舗、商品ではありません。

## 概要

| | |
|---|---|
| **ブランド** | FORM |
| **ペルソナ** | minimal |
| **公開URL** | [design.apparel-minimal.riumu.net](https://design.apparel-minimal.riumu.net/) |
| **独自ドメイン** | `design.apparel-minimal.riumu.net` |

## デザインコンセプト

- **カラー**: ピュアホワイト × ほぼ黒 × ウォームサンド（選んだ所だけ）
- **フォント**: Bebas Neue（見出し）× Outfit（本文）
- **世界観**: 建築事務所ポートフォリオ × クワイエットラグジュアリー
- **UX**: 極端な余白、1pxボーダーのみ、装飾なし、厳格グリッド、動きはフェードと、桁が回る寸法の数字の1か所だけ

## 技術

- 純粋なHTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN、ビルド不要でGitHub Pages対応

## シリーズ

このリポジトリはアパレル・ペルソナシリーズ4作のうちの1つです。  
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)

## ライセンス

© 2026 torifo. All rights reserved.

無断での利用・改変・再配布はできません。

同梱の `SKILL.md` を手元のエージェントに読ませて、デザインの参考にすることはできます。

写真は Unsplash のもので、[Unsplash License](https://unsplash.com/license) に従います。
