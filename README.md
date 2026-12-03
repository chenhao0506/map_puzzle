# 地圖拼拼樂

這是以 GitHub Pages 發佈的靜態網站。遊客模式可直接遊玩並在目前瀏覽器保存紀錄；Google／Facebook 登入及跨裝置雲端同步需要連接 Supabase。

## 發佈到 GitHub Pages

1. 把此專案推送到 GitHub 儲存庫的 `main` 分支。
2. 在儲存庫的 **Settings → Pages** 將建置來源設為 **GitHub Actions**。
3. `.github/workflows/pages.yml` 會將 `outputs/` 發佈成網站。

## 設定雲端登入與紀錄

1. 建立 Supabase 專案。
2. 在 Supabase 的 SQL Editor 執行 [`supabase/schema.sql`](supabase/schema.sql)。這會建立遊戲紀錄表及只允許帳戶讀寫自己資料的 RLS 規則。
3. 到 Supabase 專案設定取得 Project URL 和 publishable/anon key，填入 `config.js` 的 `supabaseUrl` 和 `supabaseAnonKey`。這兩項是前端公開設定；不要放入 service role key 或 OAuth client secret。
4. 在 Supabase Authentication 設定 Site URL 和允許的 redirect URL，填入正式 GitHub Pages 網址。
5. 在 Supabase 啟用 Google 和 Facebook provider。各 provider 的 OAuth client ID／secret 應只填在 Supabase Dashboard。Google 和 Facebook 的 callback URL 使用 Supabase 專案提供的 callback（格式為 `https://<project-ref>.supabase.co/auth/v1/callback`）。
6. Facebook 應用程式需在允許一般使用者登入前完成 Meta 要求的應用程式設定與審查。

網站不提供 GitHub 帳戶登入。登入者的遊戲紀錄會同步至 Supabase；訪客的紀錄只保存在該瀏覽器，登入時會嘗試合併到帳戶。

## 拼圖內容

目前地點清單涵蓋亞洲、歐洲、美洲及海岸城市。每座清單城市有 5 個固定位置變體（拼圖 1/5 至 5/5）；每個列入的國家／地區至少有 5 張可玩的拼圖。新增城市或地點時請在 `index.html` 的 `cities` 清單加入當地語言、中文名稱及座標。
