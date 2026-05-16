# Claude 基本功第七集：Obsidian 第二大腦安裝懶人包

影片來源：https://www.youtube.com/watch?v=XrcQrD-Lf04&t=124s  
影片主題：用 Claude Code、Obsidian、Google Drive 與 MCP 建立可同步、可被 AI 存取的第二大腦。

## 一、學習目標

學完本講義後，你應該能夠：

- 下載並使用「建立你的第二大腦」安裝懶人包。
- 安裝 Obsidian 與 Google Drive 桌面版。
- 在 Google Drive 裡建立 Obsidian Vault，讓筆記可以同步。
- 透過 MCP 讓 Claude Code 連接 Obsidian。
- 安裝 Obsidian Web Clipper，把網頁內容快速存進筆記庫。

## 二、整體架構

這套第二大腦的核心流程是：

```text
Claude Code
  -> 透過 MCP 連接
Obsidian Vault 資料夾
  -> 放在 Google Drive 中同步
Obsidian
  -> 讀寫 Markdown 筆記
```

重點不是只安裝 Obsidian，而是建立一個 Claude Code 可以讀寫、Obsidian 可以整理、Google Drive 可以同步的 Markdown 筆記系統。

[Screenshot-03:50]

## 三、準備工具

開始前需要準備：

- Claude Code 桌面版
- Obsidian
- Google Drive 桌面版
- Node.js
- 影片下方提供的安裝懶人包 Markdown 檔
- Chrome 瀏覽器，用於安裝 Obsidian Web Clipper

如果 Claude Code 在過程中提示缺少某個工具，就依照它的指示安裝。

## 四、下載安裝懶人包

1. 打開影片下方提供的網址。
2. 找到「建立你的第二大腦」這個安裝懶人包。
3. 點選右上角的 `Download raw file` 下載 Markdown 檔。
4. 開啟 Claude Code 桌面版。
5. 選擇一個工作資料夾。
6. 將下載的 Markdown 檔拖曳進工作資料夾。
7. 提交後，信任這個 workspace。

[Screenshot-00:15]

Claude Code 接著會開始環境檢查，確認是否已安裝 Obsidian、Google Drive、Node.js 等必要工具。

## 五、依照 Claude Code 做環境檢查

Claude Code 會逐步詢問與檢查：

- 是否已安裝 Obsidian
- 是否已安裝 Google Drive
- 是否已安裝 Node.js
- 需要下載或安裝哪些內容

影片中特別提醒，權限選項要選擇 `bypass permissions`。

[Screenshot-00:52]

如果 Obsidian 與 Google Drive 都還沒裝，當 Claude Code 詢問時，先選「還在安裝中」，然後逐項完成安裝。

## 六、安裝 Obsidian

1. 依照 Claude Code 給的連結開啟 Obsidian 下載頁。
2. 影片示範使用 Windows，所以選擇 Windows 版本下載。
3. 下載完成後，執行安裝程式。
4. 依照安裝流程一路下一步。
5. 安裝完成時，先不要勾選立即執行 Obsidian。
6. 回到 Claude Code 繼續下一步。

[Screenshot-01:12]

這一步只先完成安裝，不急著開啟 Obsidian，因為後面還要先設定 Google Drive 與 Vault 位置。

## 七、安裝 Google Drive 桌面版

1. 依照 Claude Code 給的連結開啟 Google Drive。
2. 如果系統要求登入，就先登入 Google 帳號。
3. 進入 Google 雲端硬碟後，在左下角找到下載點。
4. 下載 Google Drive 電腦版。
5. 安裝 Windows 版本。
6. 安裝時將兩個選項都勾選。
7. 確認檔案總管左側出現 Google Drive。
8. 等待同步完成。

[Screenshot-01:36]

Google Drive 桌面版的作用，是讓 Obsidian 的筆記資料夾可以同步到雲端，也讓不同裝置之間能保持一致。

## 八、建立 Obsidian Vault

當 Claude Code 詢問 Vault 位置時，選擇要放置筆記的資料夾。

影片示範的 Vault 名稱是：

```text
second brain
```

Claude Code 會自動在 Google Drive 裡建立一個叫做 `second brain` 的資料夾。這個資料夾就是之後所有筆記存放的位置。

[Screenshot-02:08]

## 九、用 Obsidian 開啟 Vault

1. 開啟 Obsidian。
2. 建議將 Obsidian 釘選到工作列，因為之後會經常使用。
3. 選擇「開啟資料夾為儲存庫」。
4. 到 Google Drive 中找到剛剛建立好的 `second brain` 資料夾。
5. 選取資料夾並開啟。
6. 回到 Claude Code，告訴它已經開好了。

[Screenshot-02:30]

到這裡，Obsidian 已經能讀取 Google Drive 裡的 Vault。

## 十、連接 MCP

接下來 Claude Code 會進入第二階段，幫你安裝與連接 MCP。

MCP 的作用，是讓 Claude Code 和 Obsidian 之間可以溝通。完成後，Claude Code 就能存取 Obsidian Vault 裡的 Markdown 筆記。

流程大致如下：

1. Claude Code 安裝 MCP。
2. 允許寫入。
3. 完全關閉 Claude Code。
4. 重新開啟 Claude Code。
5. 回到原本對話，告訴 Claude Code 已經重啟。
6. 讓 Claude Code 測試 MCP 是否連接成功。

[Screenshot-02:51]

影片中有遇到幾次重啟與測試，這是正常狀況。如果中間有問題，讓 Claude Code 繼續協助排除。

## 十一、重啟 Claude Code 的注意事項

影片示範的做法是：

1. 開啟工作管理員。
2. 找到 Claude Code。
3. 選擇結束工作。
4. 再重新開啟 Claude Code。
5. 回到剛剛的對話，告訴它「重啟好了」。

[Screenshot-03:07]

如果 MCP 測試失敗，就依照 Claude Code 的指示再次修正與重啟。影片中經過幾次嘗試後，最後成功連接。

## 十二、確認第二大腦已建立成功

連接成功後，打開 Obsidian 檢查：

- 是否出現每日筆記。
- 是否有「第二大腦啟用日」之類的筆記。
- 是否顯示 Claude 與 Obsidian 已成功同步。

[Screenshot-03:46]

成功後的重點是：Claude Code 可以透過 MCP 存取 Obsidian Vault，而這個 Vault 又透過 Google Drive 同步。

## 十三、為什麼適合 AI 時代使用

Obsidian 的筆記主要是 Markdown 格式，這對 AI 很友善。

優點包括：

- 格式單純，AI 容易讀取與修改。
- 筆記以一般檔案儲存，不被單一平台鎖死。
- 可以用 Google Drive 同步。
- 可以用 Obsidian 做知識整理。
- 可以讓 Claude Code 直接協助建立、搜尋、修改筆記。

[Screenshot-04:02]

這也是影片稱它為「AI 時代下的第二大腦」的原因。

## 十四、安裝 Obsidian Web Clipper

完成第二大腦後，還要在 Chrome 安裝 Obsidian Web Clipper，方便將網頁快速存入 Obsidian。

操作步驟：

1. 打開 Chrome。
2. 點右上角三個點。
3. 選擇「擴充功能」。
4. 前往 Chrome 線上應用程式商店。
5. 搜尋 `Obsidian Web Clipper`。
6. 點選安裝。
7. 安裝後，到右上角擴充功能區將它釘選出來。

[Screenshot-04:43]

安裝完成後，在網頁上按滑鼠右鍵，就會看到 `Obsidian Web Clipper`。之後可以把網頁文章、靈感或重要資料快速存到 Obsidian 筆記本。

## 十五、常見問題與處理方式

### 1. Claude Code 一直要求重啟怎麼辦？

照做即可。影片中也經過多次重啟才成功。建議用工作管理員完整結束 Claude Code，再重新開啟。

### 2. 找不到 Google Drive 資料夾怎麼辦？

先確認 Google Drive 桌面版是否已登入，並確認檔案總管左側是否出現 Google Drive。

### 3. Obsidian 要開哪個資料夾？

要開 Google Drive 裡 Claude Code 幫你建立的 Vault 資料夾。影片示範名稱是 `second brain`。

### 4. 為什麼一定要用 Markdown？

Markdown 是純文字格式，AI 容易讀寫，也方便長期保存和跨工具使用。

### 5. Web Clipper 的用途是什麼？

它可以把網頁內容快速存進 Obsidian，適合收集文章、idea、資料來源與學習素材。

## 十六、課堂操作檢核表

請依序確認：

- [ ] 已下載「建立你的第二大腦」Markdown 安裝懶人包。
- [ ] 已把 Markdown 檔放進 Claude Code 工作資料夾。
- [ ] 已信任 workspace。
- [ ] 已安裝 Obsidian。
- [ ] 已安裝 Google Drive 桌面版。
- [ ] 檔案總管左側看得到 Google Drive。
- [ ] 已在 Google Drive 建立 Obsidian Vault。
- [ ] 已用 Obsidian 開啟該 Vault。
- [ ] Claude Code 已完成 MCP 安裝。
- [ ] Claude Code 與 Obsidian 已連接成功。
- [ ] Obsidian 裡看得到每日筆記或啟用日筆記。
- [ ] Chrome 已安裝 Obsidian Web Clipper。
- [ ] 右鍵選單中看得到 Obsidian Web Clipper。

## 十七、教學重點整理

這支影片的核心不是單純教你安裝 Obsidian，而是建立一個 AI 可用的知識管理工作流：

```text
看到資料
  -> 用 Web Clipper 存進 Obsidian
  -> Markdown 筆記存在 Google Drive
  -> Claude Code 透過 MCP 讀寫筆記
  -> 形成可累積、可搜尋、可被 AI 協助整理的第二大腦
```

## 十八、影片逐字重點時間軸

| 時間 | 重點 |
|---|---|
| 00:00 | 介紹主題：Claude 基本功第七集，Obsidian 第二大腦安裝懶人包 |
| 00:15 | 下載「建立你的第二大腦」懶人包 |
| 00:21 | 開啟 Claude Code 桌面版並選擇工作資料夾 |
| 00:31 | Claude Code 開始環境檢查 |
| 00:52 | 權限選擇 `bypass permissions` |
| 01:03 | 安裝 Obsidian |
| 01:26 | 安裝 Google Drive 桌面版 |
| 02:08 | 設定 Vault，也就是筆記存放位置 |
| 02:22 | 開啟 Obsidian 並選擇 Vault 資料夾 |
| 02:51 | 進入 MCP 連接階段 |
| 03:01 | 重啟 Claude Code |
| 03:42 | MCP 連接成功，第二大腦建立完成 |
| 03:46 | 打開 Obsidian 檢查每日筆記 |
| 04:02 | 說明 Claude、Obsidian、Google Drive 的關係 |
| 04:43 | 安裝 Obsidian Web Clipper |
| 05:09 | 用右鍵選單把網頁存入 Obsidian |
| 05:32 | 下一集會介紹如何設定與使用 Obsidian 第二大腦 |

## 十九、原始逐字稿

```text
[00:00] claude 基本功第七集
[00:02] Obsidian 第二大腦安裝懶人包
[00:07] 你先不要問我這東西有多好用
[00:09] 你先裝了再說
[00:10] 在影片下方有提供網址
[00:12] 找到這個安裝的懶人包
[00:15] 第三個建立你的第二大腦
[00:18] 點選在右上角選擇 download raw file
[00:21] 下載之後打開你的 claude Code 桌面版
[00:24] 選擇一個工作資料夾
[00:26] 將這個 MD 檔把它拉進來資料夾裡面
[00:28] 接下來按提交信任這個 workspace
[00:31] 接下來他開始環境檢查
[00:35] 所以第一個要檢查下有沒有安裝 Obsidian
[00:39] 有沒有安裝 Google Drive
[00:41] 每一個步驟都會幫你確認
[00:43] 需要安裝 node.js
[00:45] 他叫你安裝什麼你就自己安裝
[00:48] 所有的內容都會自動幫你下載好
[00:51] 然後幫你安裝
[00:52] 記得這邊要選 bypass permissions
[00:55] 接下來問我這兩個都安裝了嗎
[00:57] 都沒裝所以你要選還在安裝中
[01:00] 好所以我們按照他的指示
[01:02] 一個一個去處理
[01:03] 首先第一個是 Obsidian
[01:07] 安裝完之後先不要開啟
[01:09] 好我們就到他指定的網址 openlink
[01:12] 我示範的是 windows 所以下載 download
[01:15] 下載完成接下來點選安裝這個程式
[01:19] 按照步驟一直下一步就可以了
[01:21] 先不要執行這個地方
[01:23] 先不要執行完成回到 claude Code
[01:26] 接下來我們要手動安裝 Google Drive 桌面版
[01:29] 一樣點選連結 openlink
[01:32] 要你登錄你就登錄
[01:33] 進來你的 Google 雲端硬碟之後
[01:36] 在左下角的地方會有一個下載點
[01:40] 他就可以安裝雲端硬碟的電腦版
[01:43] 選擇下載 windows 版安裝
[01:45] 將兩個都勾選安裝
[01:47] 我們要確認檔案總管左側出現 Google Drive
[01:51] 然後等待同步完成
[01:53] 安裝完成之後按啟動
[01:55] 接下來登錄完成了
[01:57] 按下一步相簿的話我先略過
[02:00] 按下一步下一步開啟雲端硬碟
[02:03] 接下來等待同步完成
[02:05] 接下來我們告訴 AI 完成了
[02:08] 接下來很重要的是這個 Vault
[02:10] 這是我們筆記存放的地方
[02:12] 那我這邊選 second brain
[02:14] 所以他自動在我的雲端硬碟裡面
[02:17] 建立一個叫 second brain 的資料夾
[02:19] 接下來有四個步驟我們照做
[02:22] 這時候就可以打開我們的 Obsidian 程式
[02:25] 這個程式你以後會很常用到
[02:27] 所以我會建議開始也定選到工作列
[02:30] 那我們從工作列開啟選擇開啟資料夾為儲存庫
[02:35] 開啟這時候要選我們的雲端硬碟
[02:39] 在雲端硬碟裡面建好已經建好資料夾
[02:42] 選 second brain 選擇好
[02:45] 現在開好了我們回到 claude
[02:47] 跟大家講我們已經開好了
[02:49] 接下來進入階段二
[02:51] 會幫你連接 mcp
[02:52] 會安裝這個 mcp
[02:54] 用這個 mcp 就可以成功建立
[02:56] claude 跟 Obsidian 兩者之間的溝通
[02:59] 允許寫入完成
[03:01] 接下來要重啟 claude code
[03:04] 完全關閉之後再重新開啟
[03:07] 完全關閉的話通常我會使用工作管理員
[03:11] 直接選結束工作之後再重新開啟 claude
[03:14] 選到剛剛的對話告訴他重啟好了
[03:18] 他幫我測試 mcp 連接是否成功
[03:21] 中間有遇到任何問題
[03:23] 你就讓 claude code 去解決
[03:25] 再次重啟結束工作之後
[03:28] 再次重新啟動跟 claude 說好了
[03:31] 允許接下來再次重新啟動
[03:34] 結束工作重新啟動
[03:36] 看一下這次會不會成功
[03:38] 經歷過好幾次的嘗試還有重啟
[03:42] 終於連接成功了
[03:43] 好全部完成第二大腦已經建好了
[03:46] 所以我們打開 Obsidian 看一下
[03:48] 每日筆記有沒有出現
[03:50] 現在的架構就是我們利用 claude code
[03:53] 透過 mcp 來去存取 Obsidian vault 這個資料夾
[03:58] 然後藉由 google 雲端硬碟來去同步這個資料夾
[04:02] 所以實際上 claude 是直接去讀這個資料夾的內容
[04:08] 那因為這個資料夾內容
[04:10] 全部都是 Markdown 格式
[04:11] 所以 AI 在處理這個資料夾內容的時候
[04:14] 非常容易而 Obsidian 的優點是
[04:17] 他所有的格式都是 Markdown
[04:19] 在他是非常自由的
[04:22] 所以他很適合拿來當做是
[04:24] AI 時代下的第二大腦
[04:26] 那我們來檢查一下
[04:27] 是不是真的完成了
[04:28] 所以真的在每日筆記的地方
[04:31] 4月6號第二大腦啟用日
[04:34] 成功連接恭喜你
[04:36] 你現在成功的讓 claude 跟
[04:38] Obsidian 能夠同步處理
[04:41] 接下來要在你的 Chrome 裡面
[04:43] 安裝 Obsidian 的外掛
[04:45] 打開你的 Chrome 瀏覽器
[04:46] 在最右上角點點點的地方
[04:49] 選擇擴充功能
[04:52] 選擇前往 Chrome 線上應用程式商店
[04:55] 去找這個擴充程式
[04:58] Obsidian Web Clipper
[04:59] 點選安裝安裝之後
[05:02] 在右上角的地方把它開啟
[05:05] 開啟要選這個符號
[05:07] 他就會顯示在上面
[05:09] 接下來在你的滑鼠右鍵上面
[05:11] 會多一個功能叫做
[05:13] Obsidian Web Clipper
[05:14] 所以你可以將網頁把它儲存下來
[05:17] 直接存到你的 Obsidian 筆記本裡面去
[05:21] 我們會很需要這個功能
[05:23] 因為當你看到很多很棒 idea 的時候
[05:25] 可以用這樣方式快速的
[05:28] 將這些 idea 或是優質文章
[05:30] 儲存到筆記本裡面去
[05:32] 那至於要怎麼使用 Obsidian
[05:34] 來當做是你的最強第二大腦呢
[05:37] 我們下一集會詳細介紹
[05:39] 如何去做設定
[05:41] 請跟著上述步驟把它裝起來
[05:43] 以上就是今天 Obsidian 懶人包的全部內容
[05:47] 那如果你想要關注之後
[05:49] 有關 claude 的教學上的應用
[05:52] 請訂閱按讚還有分享哦
[05:55] 我們下期見拜拜
```
