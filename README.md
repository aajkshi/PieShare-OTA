# PieShare 智慧快傳

[下載 PieShare 1.3.2 車機版](https://raw.githubusercontent.com/aajkshi/PieShare-OTA/main/stable/PieShare-10.apk)　·　Android 10 以上　·　[版本資訊](./stable/version.json)

## 更新至 1.3.2

已安裝 1.3.0 或 1.3.1 的車機，請在「設定 → 版本與更新 → 檢查更新」下載安裝。請先暫停使用車機，結束錄影與傳輸。無須移除舊版。

- 進入「螢幕擷取」，打開左側「快捷浮球」，並允許顯示在其他應用程式上層。切到其他 App 後，點藍色相機即可選擇截圖或錄影。拖曳相機可換邊，點「關閉」可收起浮球。
- 每次擷取都要確認，錄影可選收音方式。從浮球開始擷取會存到「我的擷取」，需要時再傳到手機。結束 PieShare 或重開機後，請重新開啟浮球。
- 開啟 PieShare 會自動選擇已連線的網路。掃碼連不上時，可到「設定 → 網路設定」手動切換。
- 開始截圖或錄影時，PieShare 會依需要申請權限。若系統沒有跳出提示，請到「螢幕擷取 → 權限設定」檢查錄音、浮動控制列和通知。螢幕擷取每次都要確認。

## 首次安裝 1.3.2

**使用 1.2.0 或更早版本，請先手動安裝一次。** 新版名稱是「PieShare 快傳」，可與舊版「PieShare」並存。舊版的「檢查更新」不會提供這次安裝。請保留舊版以便查閱原有的傳輸紀錄，設定和配對需要在新版重新操作。

1. 在車機下載並開啟上方的 APK，按 Android 畫面完成安裝。若是從手機下載，先將 APK 複製到車機，再從車機的檔案管理員開啟。
2. 開啟「PieShare 快傳」，用手機重新掃描新版 QR Code。手動輸入網址時，請使用新版畫面顯示的完整位址，結尾是 `:8901`。
3. 後續從新版「設定 → 版本與更新 → 檢查更新」取得更新。

## 連接手機

PieShare 可獨立安裝，手機只要有瀏覽器就能使用。停車後，讓 ApplePie 連上手機熱點，或讓兩邊連上同一個私人 Wi-Fi。開啟「PieShare 快傳」，再用手機掃描車機上的 QR Code。核對兩邊的數字後，在車機點「允許連線」。

## 截圖與螢幕錄影

1. 停好車，從 PieShare 首頁進入「螢幕擷取」。截圖可選 PNG 或 JPG，錄影可選 MP4 或 WebM。可用格式依車機而定。
2. 錄影預設不收音，也可選媒體、麥克風或兩者一起錄。請先告知乘客，避免錄到私人對話。部分 App 可能限制擷取或收音。
3. 點「開始錄影」並同意 Android 的擷取範圍。要錄製多個 App 時，請選整個螢幕，趁倒數切到要錄的畫面。請注意畫面上的通知或個人資料。
4. 「更多設定」可調整浮動控制列、自動隱藏和觸控提示。允許顯示在其他 App 上層後，可拖曳計時器移動控制列。閒置 8 秒會收成計時器，點一下展開。也可以回到 PieShare 或從通知暫停、繼續和停止。跨 App 觸控提示要在系統開發人員選項另開「顯示輕觸操作」，用完請關閉。
5. 在「我的擷取」查看檔案。空間不足會提前停止並嘗試存檔，請確認影片可以播放。

## 錄完直接傳到手機

配對後開啟「完成後傳到手機」，只分享這一次的檔案。手機網頁請保持在前景，完成後會嘗試自動下載。若瀏覽器擋下，請在手機「從 ApplePie 下載」點「下載」。更換手機或取消配對後，請先回到車機「我的擷取」確認檔案，再手動分享。

## 使用教學

- **車機**　安裝或更新後第一次開啟會顯示三頁圖解，可直接「跳過」。想再看時，點首頁「使用教學 → 功能介紹 → 重看新手教學」。
- **手機**　更新車機後重新掃碼，點網頁右上角「教學」。查看步驟後按 × 回到原頁面，打好的文字和選好的檔案都會保留。
- **兩邊都能看**　「功能介紹」帶你認識 PieShare，「操作教學」說明從手機熱點、掃碼配對到雙向傳檔的做法。「常見問題」可查詢斷線、檔案位置及提示音。提供繁體中文、簡體中文和英文。

## 可以傳什麼？

- **地點**　輸入店名、地址或座標，傳到車機後點「開始導航」。也能貼上 Google 地圖或 Apple 地圖連結。部分短網址需先開啟地圖，再選擇路線。
- **網址**　貼上 YouTube 或其他網頁連結，確認車機顯示的網址後點「開啟」。
- **文字**　在手機上輸入文字，傳到車機後點「複製」，就能貼到其他 App。
- **照片**　收到照片後可設為 Android 系統桌布。使用自訂背景的桌面可能看不到變化。
- **斷線續傳**　手機請留在原頁面。熱點在 90 秒內恢復且車機 IP 不變時，會嘗試接續上傳。車機傳回手機的單檔在 32 MiB 以內也可續傳。更大的檔案和 ZIP 由瀏覽器管理，必要時請重新下載。
- **完成提示音**　可在車機「設定」開啟或關閉。

傳完照片、影片及檔案，可在兩邊查看檔名和大小。請到手機的「下載項目」確認檔案已儲存。連線使用未加密的 HTTP，請只用自己的熱點或可信任的私人 Wi-Fi，避免傳送敏感內容。離車前請點「結束」。

## 版本與下載

- 新版 [1.3.2](https://raw.githubusercontent.com/aajkshi/PieShare-OTA/main/stable/PieShare-10.apk) · [新版更新資訊](./stable/version.json)
- 前版 [1.3.1](https://raw.githubusercontent.com/aajkshi/PieShare-OTA/main/stable/PieShare-9.apk)
- [1.3.0](https://raw.githubusercontent.com/aajkshi/PieShare-OTA/main/stable/PieShare-8.apk)
- 舊版 [1.2.0](https://raw.githubusercontent.com/aajkshi/PieShare-OTA/main/PieShare-7.apk) · [舊版更新資訊](./version.json)

## PieShare for Android

[Download 1.3.2](https://raw.githubusercontent.com/aajkshi/PieShare-OTA/main/stable/PieShare-10.apk) for Android 10 or newer. Park before use. Connect the car to your phone’s hotspot or join the same trusted Wi-Fi. Scan the QR code with your phone, compare both codes and allow the connection on the car display.

From 1.3.0 or 1.3.1, use **Settings → Version & updates → Check for updates**. PieShare selects a network automatically. If pairing fails, choose **Settings → Network settings**. Capture requests permissions as needed. Review them in **Screen capture → Permissions** and confirm each capture when prompted.

Turn on **Screen capture → Shortcut** and allow display over other apps. Drag the camera to either edge and tap it to capture or record. Shortcut captures stay in **My captures** until you choose to share. Turn the shortcut back on after exiting PieShare or restarting.

Open **Screen capture** to take screenshots or record. Choose audio and a supported format. You can pause, resume, and stop from PieShare, the floating controls, or the notification. Some apps restrict recording. Pair your phone and enable **Share when done** for one capture. Keep the phone page visible for automatic download or tap **Download** if prompted. Review the result in **My captures**.

On first launch, follow the three-screen tour or tap **Skip**. On ApplePie, open **User guide** to explore features, instructions and FAQs. On your phone, scan the code again after updating and tap **Guide**. Closing the guide keeps your draft and selected files on the same page.

Send a place, a link or text from your phone. Tap on the car display to navigate, open the link or copy the text. Map short links may open the place page first. You can also set a photo as Android's system wallpaper or turn off the completion sound in Settings.

Keep the page open. If the car reconnects at the same IP address within 90 seconds, PieShare will try to resume uploads and individual downloads of up to 32 MiB. The browser manages larger downloads and ZIP files. Transfers use unencrypted HTTP. Use a trusted private network and exit when finished.

**Coming from 1.2.0 or earlier?** Install 1.3.2 manually once. Open **PieShare Transfer**, then scan its QR code to pair again. Both apps can stay installed. Previous settings and history remain in the old app. For future updates, use **Settings → Version & updates → Check for updates** in PieShare Transfer.
