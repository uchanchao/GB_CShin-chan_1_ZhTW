
## 蠟筆小新 - 我和小白是好朋友 繁體中文彩色強化版 補丁
--------------------------------------------------------------------------------
1. 檔案與雜湊校驗資訊 (Checksums & Header Info)
--------------------------------------------------------------------------------

[原始來源 ROM (Base ROM)]
-  檔名          ：Crayon Shin-chan - Ora to Shiro wa Otomodachi Da yo (Japan).gb
-  檔案大小      ：131,072 bytes (128 KB / 8 Banks)
-  ROM Header    ：Title="GB KUREYON SHIN" | MBC1 (0x01) | CGB Flag=0x00 (DMG)
                  ROM Size Code=0x02 | Header Checksum=0x0A | Global Checksum=0xA182
-  CRC32         ：2699942C
-  MD5           ：A5D383A5F6E9D61B505429257F2C44C1
-  SHA-1         ：E8DA27B1B782C154B65BA6CDC2E3915925A67566
-  SHA-256       ：4FECB523B034023923E30440EBCFFE502858E48C536301DB0284D14DB6F7D01E


[ROM 補丁檔 (Patch File)]
-  檔名          ：Crayon Shin-chan 1_ZhTW.bps
-  檔案大小      ：37,608 bytes (36.73 KB)
-  CRC32 (整檔)  ：2144DF1C
-  CRC32 (表尾驗)：A234EE42  
-  MD5           ：66A005BE6F906D054907637AE7EA08A1
-  SHA-1         ：2DE4A62DF18A06FEFCD98DC8EB5C8AB456E7D91E
-  SHA-256       ：E257E0FE1853994E1F7F4D91408616109CA77E087598263BDBC029DF7ADFBA67

--------------------------------------------------------------------------------
2. 補丁套用方式 (How to Apply)
--------------------------------------------------------------------------------
  1. 準備乾淨的日文原版 ROM（CRC32 須為 2699942C，大小 131,072 bytes）。
  2. 使用支援 BPS 格式的補丁工具套用補丁：
     - Windows / Linux ：Floating IPS (Flips)
     - 瀏覽器免安裝    ：RomPatcher.js (https://www.marcrobledo.com/RomPatcher.js/)
     - macOS           ：MultiPatch
     - Android         ：UniPatcher
     - 模擬器自動套用  ：RetroArch（將 .bps 與原版 ROM 設為相同主檔名放同資料夾）
  3. 輸出的 ROM 請將副檔名設為「.gbc」，以利模擬器或燒錄卡自動啟動 Game Boy Color
     彩色模式（亦完整保留舊版黑白 Game Boy DMG 相容性）。

--------------------------------------------------------------------------------
3. 修改內容總覽 (Changelog)
--------------------------------------------------------------------------------

【一、Game Boy Color (DX) 原生全彩化】
  - 新增 Bank $0D 專屬 CGB 彩色化引擎（10,211 bytes）與 Bank 0 跳板掛鉤（144 bytes），
    支援 10 組獨立場景調色盤與動態 VRAM Bank 1 屬性/OAM 調色盤著色。
  - 涵蓋全遊戲所有畫面：標題畫面、主選單、對話框、關卡開場卡、4 大動作關卡與 HUD、
    4 款小遊戲以及通關結局畫面。
  - ROM Header 設定為雙模旗標（$0143 = $80），在原版 DMG 機型上仍可正常黑白遊玩。

【二、繁體中文化、文字與場景招牌修訂】
  - 除了少數地方顯示的空間太小使用英文外，其餘部分都已改為繁體中文
  - 製作組人名改為英文顯示

【三、遊戲性與難度調整】
  - 開場初始隻數：由原本改版的 2 隻調整為 9 隻 
  - 第二關（遠足）Screen 4：彈簧後方高地牆面高度降低 2 格（R6 → R8），改善跳躍手感。
  - 第三關（公園）Screen 8：溜滑梯後方右側高地向左延伸 3 格（col 14 → col 11）並微調
    下方支撐柱，縮短極限跳躍距離以降低卡關難度。

