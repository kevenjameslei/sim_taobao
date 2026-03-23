# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a mobile Taobao (Chinese e-commerce) clone built with the **WeX5 mobile development cloud framework**. It is a demonstration/example app, not a production application.

## Technology Stack

- **Framework**: WeX5 (Justep) — a Chinese mobile development platform
- **UI Templates**: `.w` files (XML-based, defining Justep UI components)
- **Business Logic**: AMD JavaScript (`define`/`require` module pattern)
- **UI Library**: jQuery + Bootstrap + Justep component library
- **Mobile Target**: Cordova-wrapped iOS/Android app
- **Data**: Static JSON files (no backend server)

## Build & Run

There is **no traditional build system** (no package.json, Makefile, or CLI). This project is designed to run inside the **WeX5 cloud IDE** or a local WeX5 development environment. Open the project directory in the WeX5 IDE to run or preview pages.

## Architecture

### File Structure Pattern

Each page follows a consistent paired structure:
- `<page>.w` — XML UI template defining Justep components and layout
- `<page>.js` — AMD module with business logic, event handlers, and data binding
- `<page>.css` — Page-specific styles

### Pages

| Page | File | Purpose |
|------|------|---------|
| Home | `main.w/.js` | Carousel banners, product grid, categories |
| Product List | `list.w/.js` | Product listing with sort/filter |
| Product Detail | `detail.w/.js` | Product info, images, shop info, comments |
| Shopping Cart | `cart.w/.js` | Cart items, quantity, checkout |
| Order | `order.w/.js` | Order confirmation, shipping selection |
| Search | `search.w/.js` | Product search |
| Classification | `class.w/.js` | Category browsing (3-level hierarchy) |
| Discovery | `found.w/.js` | Featured recommendations |
| WeChat | `micro.w/.js` | WeChat marketplace feature |
| User | `user.w/.js` | User account area |
| Order Success | `success.w/.js` | Payment confirmation |

### Application Shell

`index.js` is the app entry point — it initializes the WeX5 shell and handles page routing/navigation with parameter passing between pages.

### Data Layer

All data is static JSON under `model/UI2/taobao/<section>/json/`:
- `goodsData.json` — Product listings
- `imgData.json` — Image carousel data
- `shopData.json` — Shop information
- `commentsData.json` — Product reviews
- `class/json/` — 3-level category hierarchy

Data is loaded via `js/loadData.js` — a shared AJAX utility that fetches JSON files and binds them to Justep data components.

### Key Patterns

- **Data binding**: Justep data components fire custom refresh events; JS controllers subscribe with `model.on('refresh', handler)`
- **Navigation**: `model.app.open(page, params)` for page transitions; `model.comp('paramData')` to receive parameters
- **Cart state**: Managed client-side in JS, stored in the cart data component
- **WeChat integration**: `cordova!com.justep.cordova.plugin.weixin.v3` plugin for sharing
- **Theme color**: Taobao orange `#ff4400` defined in `main.css`

### Data Field Conventions (Chinese field names)

Product objects use: `id`, `fTitle`, `fImg`, `fPrice`, `fOldPrice`, `fPostage`, `fRecord`, `fAddress`, `fColor`, `fSize`, `fChoose`, `fNumber`, `fSum`
