# 設定 Google 登入同步（Firebase）

`index.html` 已經寫好 Google 登入和雲端同步的程式。只要完成下面的設定，把 Firebase 給你的設定貼進去就能用。免費的 Spark 方案就夠了，不用綁信用卡。

## 1. 建立 Firebase 專案
1. 到 [Firebase 主控台](https://console.firebase.google.com/)，用你的 Google 帳號登入。
2. 按「新增專案」，名稱可以填 `jlpt-n4-vocab`。
3. Google Analytics 用不到，可以關掉。按「建立專案」。

## 2. 開啟 Google 登入
1. 左側選單：**建構（Build）→ Authentication → 開始使用**。
2. 「登入方式（Sign-in method）」分頁 → 選 **Google** → 打開「啟用」，選一個支援用的電子郵件 → 儲存。
3. 「設定（Settings）」分頁 → **授權網域（Authorized domains）** → 新增網域：`tommyrwang.github.io`

## 3. 建立資料庫
1. 左側選單：**資料庫與儲存空間（Databases & Storage）→ Firestore → 建立資料庫**。找不到的話，直接打開 <https://console.firebase.google.com/project/_/firestore>，選你的專案。
2. 如果問你要用 Standard 還是 Enterprise 版，選 **Standard**。位置選 `asia-east1`（台灣），模式選「正式版模式（production mode）」。
3. 建好後，在 Firestore 頁面上方切到 **規則（Rules）** 分頁，把內容整個換成下面這段，按「發布」：

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

這條規則代表：每個人只能讀寫自己的那一份進度，別人看不到。

## 4. 取得網頁設定
1. 左上角齒輪 → **專案設定** → 「一般」分頁，拉到下方「你的應用程式」→ 按 **`</>`（網頁）** 圖示。
2. 應用程式暱稱隨便填（例如 `n4`），**不用**勾 Firebase Hosting → 註冊。
3. 畫面會出現一段 `const firebaseConfig = { apiKey: ..., authDomain: ..., ... };`，複製大括號 `{ ... }` 這一整段。

## 5. 貼進網頁
打開 `index.html`，找到這一行：

```js
const FB_CONFIG=null;
```

把 `null` 換成剛剛複製的 `{ ... }`，存檔後 commit。也可以把這段直接貼給 Claude，讓它幫你改。

> `apiKey` 不是密碼，放在公開網頁上是正常的。資料安全靠的是第 3 步的規則。

## 6. 開 GitHub Pages
1. repo 的 Settings → General → 最下面 Danger Zone → Change visibility → **Make public**。
2. Settings → Pages → Source 選「Deploy from a branch」，Branch 選 `main`、`/ (root)` → Save。
3. 一兩分鐘後打開 `https://tommyrwang.github.io/jlpt-n4-vocab/`，按「用 Google 登入同步」就可以了。

注意：直接在電腦上雙擊打開 `index.html` 不能用 Google 登入，一定要從上面的網址打開。
