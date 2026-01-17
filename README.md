# Apple Products Store

一個使用 React 和 Vite 建構的現代化 Apple 產品互動展示網站。

## 預覽

此應用程式展示以下 Apple 產品：

- iPhone 16 系列
- MacBook Air（M2 & M3）
- Apple Watch 系列
- iMac 多色選擇

## 技術棧

- **React** 19.1.0 - UI 函式庫
- **Vite** 6.3.5 - 建構工具，支援熱模組替換（HMR）
- **Tailwind CSS** 4.1.10 - 原子化 CSS 框架
- **Boxicons** - 圖示庫
- **Google Fonts** - Nunito 字體

## 功能特色

- 響應式設計，支援手機、平板、桌面
- 流暢的頁面切換動畫
- 互動式產品顏色/晶片選擇器
- 全螢幕縮放模式（桌面版）
- 行動裝置漢堡選單導航
- 產品圖片懸停效果

## 專案結構

```
apple-products-store/
├── src/
│   ├── components/
│   │   ├── Controls.jsx      # 縮放與關閉控制
│   │   ├── Home.jsx          # 首頁產品格狀展示
│   │   ├── IPhone.jsx        # iPhone 展示頁
│   │   ├── IMac.jsx          # iMac 顏色選擇器
│   │   ├── Macbook.jsx       # MacBook 晶片/顏色選項
│   │   ├── Navbar.jsx        # 側邊導航列
│   │   ├── PageTransition.jsx # 動畫處理器
│   │   ├── Watch.jsx         # Apple Watch 展示頁
│   │   └── data/
│   │       └── index.js      # 產品資料與導航項目
│   ├── App.jsx               # 主應用程式元件
│   ├── main.jsx              # 進入點
│   └── index.css             # 全域樣式
├── public/
│   └── images/               # 產品圖片
├── index.html
├── vite.config.js
└── package.json
```

## 開始使用

### 環境需求

- Node.js（建議 v18 或以上）
- npm 或 yarn

### 安裝步驟

1. 複製專案：

```bash
git clone <repository-url>
cd apple-products-store
```

2. 安裝依賴套件：

```bash
npm install
```

3. 啟動開發伺服器：

```bash
npm run dev
```

## 可用指令

| 指令              | 說明                       |
| ----------------- | -------------------------- |
| `npm run dev`     | 啟動開發伺服器（支援 HMR） |
| `npm run build`   | 建構正式版本               |
| `npm run preview` | 預覽正式版本               |
| `npm run lint`    | 執行 ESLint 檢查           |

## 頁面說明

| 頁面        | 說明                                |
| ----------- | ----------------------------------- |
| **首頁**    | 2x2 格狀展示所有產品類別            |
| **iPhone**  | 展示 iPhone 16、16 Plus、16 Pro Max |
| **MacBook** | M2/M3 晶片選擇器與顏色選項          |
| **Watch**   | Series 10、Hermès、SE 三款型號      |
| **iMac**    | 多角度檢視，6 種顏色選擇            |

## 產品資料

所有產品資訊集中於 `src/components/data/index.js`，方便維護：

- 產品名稱、價格、描述
- 圖片路徑
- 顏色選項
- 導航項目

## 響應式設計

- **桌面版（1024px+）**：完整側邊導航列、縮放控制
- **平板（768px - 1023px）**：可收合導航列
- **手機（< 768px）**：漢堡選單、優化版面配置

使用 React + Vite 建構
