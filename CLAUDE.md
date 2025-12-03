# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Next.js 16 + React 19 プロジェクト。React Compiler が有効化されており、Tailwind CSS v4 を使用。

## Commands

```bash
npm run dev      # 開発サーバー起動
npm run build    # プロダクションビルド
npm run lint     # Biome によるリント
npm run format   # Biome によるフォーマット
```

## Tech Stack

- Next.js 16 (App Router)
- React 19 + React Compiler
- Tailwind CSS v4
- Biome (リント/フォーマット)
- TypeScript (strict mode)

## Path Aliases

- `@/*` → `./src/*`

## Architecture

現在は Next.js の App Router 標準構成。`src/app/` にルートレイアウトとページが配置されている。
