# Photo / Video Duplicate Finder V5.2.0

照片 / 影片重複比對工具，可用來掃描指定資料夾中的照片與影片，找出重複或相似檔案，並提供預覽比較、刪除建議、CSV 匯出、專案保存與掃描進度續作功能。

本程式由 **莊志健 Chuang Chih Chien** 使用 ChatGPT 與 PyCharm 製作。

- 作者：莊志健 Chuang Chih Chien
- Email：alexis.chuang@gmail.com
- Line ID：alexischuang
- 版本：V5.2.0
- 年份：2026

---

## 功能特色

- 支援照片與影片重複比對
- 支援相似照片比對
- 支援忽略旋轉方向進行相似比對
- 支援照片預覽與影片畫面預覽
- 支援同群組雙預覽比較
- 支援勾選刪除建議項目
- 可選擇刪除到資源回收桶
- 支援分頁顯示重複群組
- 支援群組篩選：全部、照片、影片、相似群組
- 支援 CSV 匯出
- 支援儲存 / 載入比對專案
- 支援儲存 / 載入掃描進度，可中斷後續作
- 支援多語言介面
- 支援 logo.png 與 app.ico

---

## 支援格式

### 照片格式

- JPG / JPEG
- PNG
- TIF / TIFF
- WEBP
- HEIC

### 影片格式

- MP4
- MOV
- AVI
- MTS
- M4V
- MKV

---

## 專案檔案結構

建議資料夾內至少包含以下檔案：

```text
photo_video_duplicate_finder_v5_2_0.py
logo.png
app.ico
```

若要支援影片分析與影片預覽，建議另外安裝 FFmpeg，或將以下檔案放在同一層資料夾：

```text
ffmpeg.exe
ffprobe.exe
```

---

## Python 版本

建議使用：

```text
Python 3.10
```

---

## 安裝套件

在 PyCharm 下方的 Terminal 執行：

```bat
python -m pip install --upgrade pip
python -m pip install pillow send2trash pillow-heif pyinstaller
```

---

## 在 PyCharm 執行程式

確認目前 Terminal 已進入程式所在資料夾，例如：

```bat
cd /d D:\ebook\python\duplicate_finder
```

執行：

```bat
python photo_video_duplicate_finder_v5_2_0.py
```

---

## 使用方式

1. 開啟程式後，選擇介面語言。
2. 按「新增資料夾」加入要掃描的照片或影片資料夾。
3. 可選擇是否包含子資料夾。
4. 可選擇是否啟用相似比對。
5. 可調整相似度閾值。
6. 按「開始比對」。
7. 掃描完成後，程式會顯示重複或相似群組。
8. 可在列表中勾選要刪除的檔案。
9. 可使用「本頁自動勾選較差版本」快速選取建議刪除項目。
10. 確認後按「刪除本頁勾選項目」。
11. 可使用「匯出 CSV」輸出比對結果。
12. 可使用「儲存專案」保存目前結果，之後再用「載入專案」繼續整理。
13. 若掃描中斷，可使用「儲存掃描進度」保存，之後用「載入掃描進度」續作。

---

## 打包成 EXE

### 建議方式：資料夾版 EXE

資料夾版較穩定，啟動速度通常也比單檔版快。

```bat
python -m PyInstaller --onedir --windowed --name "PhotoVideoDuplicateFinder" --icon "app.ico" --add-data "logo.png;." --add-data "app.ico;." photo_video_duplicate_finder_v5_2_0.py
```

完成後執行檔位置：

```text
dist\PhotoVideoDuplicateFinder\PhotoVideoDuplicateFinder.exe
```

---

### 單一 EXE 版本

```bat
python -m PyInstaller --onefile --windowed --name "PhotoVideoDuplicateFinder" --icon "app.ico" --add-data "logo.png;." --add-data "app.ico;." photo_video_duplicate_finder_v5_2_0.py
```

完成後執行檔位置：

```text
dist\PhotoVideoDuplicateFinder.exe
```

---

## 若要一起打包 FFmpeg

如果你已經把 `ffmpeg.exe` 與 `ffprobe.exe` 放在程式同一層，可以使用：

```bat
python -m PyInstaller --onedir --windowed --name "PhotoVideoDuplicateFinder" --icon "app.ico" --add-data "logo.png;." --add-data "app.ico;." --add-binary "ffmpeg.exe;." --add-binary "ffprobe.exe;." photo_video_duplicate_finder_v5_2_0.py
```

---

## 重新打包前清除舊檔

若已經打包過，建議先清除舊檔再重新打包：

```bat
rmdir /s /q build
rmdir /s /q dist
del PhotoVideoDuplicateFinder.spec
```

再重新執行 PyInstaller 指令。

---

## logo.png 與 app.ico 說明

程式會自動讀取同資料夾內的：

```text
logo.png
app.ico
```

`logo.png` 會用於程式畫面顯示，`app.ico` 會用於視窗圖示與 EXE 圖示。

---

## FFmpeg 注意事項

本程式可透過 FFmpeg 讀取影片資訊與擷取影片預覽畫面。

若沒有安裝 FFmpeg：

- 照片比對功能仍可使用
- 影片解析度、影片長度或影片預覽可能無法正常顯示

建議安裝 FFmpeg，並確認以下指令可在命令列執行：

```bat
ffmpeg -version
ffprobe -version
```

---

## 常見問題

### 1. 執行時出現找不到 PIL

請安裝 Pillow：

```bat
python -m pip install pillow
```

### 2. 執行時出現找不到 pillow_heif

請安裝 pillow-heif：

```bat
python -m pip install pillow-heif
```

### 3. 執行時出現找不到 send2trash

請安裝 send2trash：

```bat
python -m pip install send2trash
```

### 4. 影片無法預覽

請確認 FFmpeg 已安裝，並且 `ffmpeg`、`ffprobe` 可以在命令列執行。

### 5. 打包後 logo 或 icon 沒有出現

請確認打包指令包含：

```bat
--add-data "logo.png;." --add-data "app.ico;."
```

也請確認 `logo.png` 與 `app.ico` 和 Python 主程式在同一個資料夾。

---

## 版權與使用聲明

此程式由莊志健 Chuang Chih Chien 利用 ChatGPT 及 PyCharm 製作。

功能為比對資料夾中的照片或影片是否重複，分析解析度後提供刪除建議，也可透過相似度設定進行模糊比對。

本工具免費提供親朋好友使用，如有改進建議，請聯絡作者。

請勿自行修改後作為商業營利用途。

---

## 聯絡方式

- 作者：莊志健 Chuang Chih Chien
- Email：alexis.chuang@gmail.com
- Line ID：alexischuang
