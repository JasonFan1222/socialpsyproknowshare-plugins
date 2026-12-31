# 「本土社會心理專業資源」的 AI 助手外掛

> **已停用（2026-12-31）。** 網站目前不提供連接 AI 助手的功能，這個外掛已經連不上，請不要再安裝；已經裝了的可以移除。下面的說明只留作紀錄。

讓網站的編輯作者把 Claude、Codex、Antigravity 接到「本土社會心理專業資源」，讀自己能修改的筆記卡片，並以**草稿**提出修改。

- **只有編輯作者與網站管理者能用。** 其他帳號的 AI 連不進來。
- AI 只讀得到你能修改的筆記卡片（編輯作者是自己寫的，專區管理者是整個專區的，網站管理者是全部；別人還沒送審的草稿不算）。
- **已經上架的筆記卡片，只有原作者、上架以前一起寫的人和網站管理者能請 AI 提修改。** 別人的筆記卡片想加內容，請自己到網站上按「補充這張筆記卡片」，AI 不能代寫送出。
- **兩個人以上共同編輯的筆記卡片不能用 AI。** 收回共同編輯的授權、或這一版發布之後，就能再用。
- 你只能閱讀的筆記卡片、修訂與審核紀錄、你的私人筆記與釘選，它都讀不到。
- AI **不能直接改任何內容**。它送出的是草稿，要有人在網站上看過差異、按「採用」。已發布的筆記卡片，編輯作者採用後會成為一份修訂，送審通過才會更新；網站管理者採用後會馬上更新。新筆記卡片採用後是還沒發布的草稿，編輯作者要送審，網站管理者可以直接發布。
- 草稿可以有**文字顏色、底色、底線**，也可以附**你電腦裡的圖片**（PNG、JPEG、WebP、GIF，一張最多 4 MB）。草稿被採用之前，修改既有筆記卡片的圖片，只有能修改那張筆記卡片的人看得到；新筆記卡片的圖片，只有送出的人、那個專區的專區管理者和網站管理者看得到。
- 筆記卡片每次被改動，舊的內容都會留在版本紀錄，可以還原。

所有程式連的是同一個位址：

```
https://socialpsyproknowshare.org/api/mcp
```

第一次連線時，程式會開瀏覽器請你登入網站並按「同意連線」。網站的「設定 › 連接 AI 助手」有同樣的說明，也可以在那裡撤銷已經同意過的程式。

只要做你在用的那一種程式。**安裝外掛**是建議的做法：除了連線，還多一份教 AI 怎麼用的說明。裝不起來，再用最下面的「只加連線」。

外掛本身免費，不用註冊 GitHub 帳號。

## 安裝

### Claude 桌面版（不用打指令）

1. 打開 **Customize › Plugins**，按 **Add marketplace**。
2. 貼上這個網址：

   ```
   https://github.com/JasonFan1222/socialpsyproknowshare-plugins
   ```

3. 安裝裡面的 socialpsyproknowshare。
4. 點開這個外掛，到 **Connectors** 按連接，登入網站並按「同意連線」。

### Claude Code

打開終端機，一次貼一行：

```bash
claude plugin marketplace add JasonFan1222/socialpsyproknowshare-plugins
claude plugin install socialpsyproknowshare@socialpsyproknowshare-plugins
```

接著打開 Claude Code，輸入 `/mcp`，選 socialpsyproknowshare 登入。使用說明的技能叫 `/socialpsyproknowshare:coedit`，Claude 也會在你提到這個網站的筆記卡片時自己套用。

### Codex

打開終端機，一次貼一行。最後一行會打開瀏覽器請你登入：

```bash
codex plugin marketplace add JasonFan1222/socialpsyproknowshare-plugins
codex plugin add socialpsyproknowshare@socialpsyproknowshare-plugins
codex mcp login socialpsyproknowshare
```

### Antigravity

打開終端機，貼上這一行：

```bash
agy plugin install https://github.com/JasonFan1222/socialpsyproknowshare-plugins/tree/main/antigravity/socialpsyproknowshare
```

接著輸入 `agy` 打開程式，輸入 `/plugin`，在 **Installed** 展開 socialpsyproknowshare，選 **Sign in**。

### 確認有沒有接好

對 AI 說這句話，看得到筆記卡片的名稱就成功了：

> 列出我在本土社會心理專業資源可以修改的筆記卡片

## 只加連線（外掛裝不起來時）

- **Claude 網頁版、桌面版**：打開「Connectors（連接器）」設定 → **Add custom connector** → 貼上上面的位址 → 登入並同意。
- **Claude Code**：執行下面這一行，再用 `/mcp` 登入。

  ```bash
  claude mcp add --transport http socialpsyproknowshare https://socialpsyproknowshare.org/api/mcp
  ```

- **Codex**：

  ```bash
  codex mcp add socialpsyproknowshare --url https://socialpsyproknowshare.org/api/mcp
  codex mcp login socialpsyproknowshare
  ```

- **Antigravity**：**Plugins › Installed › MCP Servers › Add MCP Server（＋）› Custom**，在 Server URL 貼上上面的位址，按 Continue、Add，再按 **Authenticate**。瀏覽器登入並同意後會顯示一組授權碼，貼回 Antigravity 按 Submit。命令列的做法是下面這一行，再輸入 `/mcp` 選 Authenticate：

  ```bash
  agy mcp add --type http socialpsyproknowshare https://socialpsyproknowshare.org/api/mcp
  ```

## 上傳圖片的條件

AI 要能在你的電腦上執行指令，才能把圖片檔傳上去：Claude Code、Codex、Antigravity 可以；Claude 網頁版不一定可以。傳不了的時候，文字草稿照樣能送，圖片在採用後自己到編輯畫面放。

## 之後有更新時

- Claude 桌面版：在 Plugins 頁對這個來源按 **Check for updates**。
- Claude Code：`claude plugin marketplace update socialpsyproknowshare-plugins`，再執行 `claude plugin update socialpsyproknowshare@socialpsyproknowshare-plugins`。
- Codex：`codex plugin marketplace upgrade socialpsyproknowshare-plugins`，再執行一次 `codex plugin add socialpsyproknowshare@socialpsyproknowshare-plugins`。
- Antigravity：`agy plugin uninstall socialpsyproknowshare`，再照上面安裝一次。

## 這個儲存庫裡有什麼

| 路徑 | 給誰用 |
| --- | --- |
| `.claude-plugin/marketplace.json`、`claude/socialpsyproknowshare/` | Claude Code 的市集與外掛 |
| `.agents/plugins/marketplace.json`、`codex/socialpsyproknowshare/`、`codex/config.toml` | Codex 的市集、外掛與設定片段 |
| `antigravity/socialpsyproknowshare/`、`antigravity/mcp_config.json` | Antigravity 的外掛與設定片段 |
| `skills/socialpsyproknowshare-coedit/` | 單獨的使用說明（Codex 與 Antigravity 都讀 `~/.agents/skills`） |

這裡只有「怎麼連」與「怎麼用」的說明，沒有任何帳號、金鑰或筆記卡片內容。

## 驗證狀態

Claude Code、Codex、Antigravity 的連線設定在 Mac 上實際安裝過，三個都讀得到。Claude 桌面版的步驟依官方文件撰寫。
