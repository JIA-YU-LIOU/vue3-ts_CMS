# Vue 3 + TypeScript CMS

一個以 Vue 3 與 TypeScript 製作的後台管理介面作品，涵蓋登入流程、資料管理、權限管理與儀表板圖表。

- **線上展示：** [vue3-tscms.vercel.app](https://vue3-tscms.vercel.app)
- **技術：** Vue 3、TypeScript、Vite、Pinia、Vue Router、Element Plus、ECharts、Axios

## 功能

- 登入介面，支援帳號與手機登入頁籤
- 儀表板與資料分析頁面，使用 ECharts 呈現圖表
- 系統管理：使用者、角色、部門與選單頁面
- 產品分類與產品列表管理介面
- 故事列表與聊天室頁面
- 共用搜尋、表格、表單 Modal、側邊選單與麵包屑元件

## 線上展示帳密

| 欄位 | 測試資料 |
| --- | --- |
| 預設帳號 | `admin` |
| 預設密碼 | `123456` |

以上為展示用測試帳密，請勿用於正式環境。

## 本機啟動

需求：Node.js 22.18+（或 24.12+）與 npm。

```bash
npm install
cp .env.example .env
npm run dev
```

Windows PowerShell 可用以下指令複製環境檔：

```powershell
Copy-Item .env.example .env
```

請依實際 API 環境設定 `.env` 中的 `VITE_API_URL` 與 `VITE_API_TIME_OUT`。不要將私密金鑰或正式環境憑證提交到 repo。

## 常用指令

```bash
npm run dev        # 啟動開發伺服器
npm run type-check # 執行 Vue / TypeScript 型別檢查
npm run build      # 型別檢查並建立正式版
npm run lint       # 執行不會修改檔案的 lint 檢查
npm run lint:fix   # 執行 lint 並自動修正可修正項目
npm run format     # 格式化 src 目錄
```

## 技術選擇

- **Vue 3 + TypeScript：** 建立元件化介面並提供型別檢查
- **Pinia + Vue Router：** 管理應用狀態與頁面導覽
- **Element Plus：** 提供後台常用表單、表格與互動元件
- **ECharts：** 呈現儀表板資料視覺化
- **Axios：** 封裝 HTTP 請求

## 專案結構

```text
src/
├─ assets/       # 樣式與圖片
├─ components/   # 登入、主版型、表格與圖表元件
├─ global/       # 全域常數與元件註冊
├─ router/       # 路由與導覽守衛
├─ services/     # API 請求與模組
├─ stores/       # Pinia 狀態管理
├─ utils/        # 快取、選單映射等工具
└─ views/        # 登入、分析、產品、故事與系統管理頁面
```

## 專案狀態

這是前端作品集專案。線上展示與 API 可用性可能依部署環境而異；若本機啟動失敗，請先確認 API URL 與後端服務設定。
