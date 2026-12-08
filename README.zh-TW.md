# SpaceX-Ultimate-prompt

> **非官方。** 這是個人專案，與 SpaceX、SpaceXSI、xAI、Cursor 及 [@poteto](https://x.com/poteto) 皆無關聯，也未獲其背書。內容不含任何外流或內部提示詞。

[English](README.md) | 繁體中文

這裡有 12 套和 AI agent 協作用的提示詞，整理自 Lauren Tan（[@poteto](https://x.com/poteto)，從事 Grok Bot 相關工作）公開分享的內容。不用安裝任何東西：複製一套，換掉 `[方括號]` 裡的字，貼給任何 agent 就能用。

每一套都寫明什麼時候用、什麼時候別用，以及想法出自哪裡。

內容以[英文版](README.md)為準。

## 挑一套來用

| 你的情況 | 提示詞 |
|---|---|
| 說不清楚自己要什麼 | [1. 找到對的詞](#1-找到對的詞) |
| 需求很亂，怕被誤解 | [2. 先複述給我聽](#2-先複述給我聽) |
| 東西壞了，或是接手陌生專案 | [3. 先拿證據](#3-先拿證據) |
| 很清楚要做什麼（**從這套開始**） | [4. 目標與證明](#4-目標與證明) |
| AI 給的方案太保守 | [5. 把目標拉到不合理](#5-把目標拉到不合理) |
| 想離開一下，讓它自己跑 | [6. 我不在也繼續](#6-我不在也繼續) |
| 規則檔越寫越長 | [7. 讓規則證明自己有用](#7-讓規則證明自己有用) |
| 忘了 agent 做到哪 | [8. 幫我跟上進度](#8-幫我跟上進度) |
| 邏輯很繞，怕重試出事 | [9. 先畫圖再找漏洞](#9-先畫圖再找漏洞) |
| 這次做成了，以後還要用 | [10. 把流程存下來](#10-把流程存下來) |
| 「快了 40%」聽起來太美好 | [11. 懷疑那個數字](#11-懷疑那個數字) |
| Agent 一直照抄舊錯誤 | [12. 別再犯同樣的錯](#12-別再犯同樣的錯) |

## 提示詞

### 1. 找到對的詞

**適合：** 剛踏進一個領域，或是因為問得籠統，得到的回答也很籠統。<br>
**別用：** 需求已經很清楚，而且是小事。

```text
我不懂這個領域的專業說法。用我自己的話說，我的想法是：[你的想法]。

先不要動手做。

1. 列出 5 到 8 個最能改變成品的專業術語。每個術語用一句白話解釋，並指出它對應我想法裡的哪個部分。
2. 告訴我：專家在這裡會做哪些我沒提到的事、會從什麼原始資料著手，以及除了你我的看法之外，有什麼證據能說明成果夠好。
3. 用這些術語重寫我的需求。要更深入，不要把範圍變大。
```

出處：改編自 pstack 的 [`reframe`](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md) 與 [`sharpen`](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md)。

#### 可以先學的詞

詞單出自[這則推文](https://x.com/poteto/status/2128224903812006072)，解釋和範例是本專案寫的。

| 術語 | 意思 | 可以這樣要求 |
|---|---|---|
| coyote time（土狼時間） | 遊戲角色離開平台邊緣後，短時間內仍然可以起跳 | 「跳躍加上 100 毫秒的 coyote time。」 |
| hitstop（打擊停頓） | 擊中的瞬間讓畫面停住幾格，讓打擊更有份量 | 「只在重攻擊加上 hitstop。」 |
| impact frame（衝擊格） | 擊中當下插入一兩格誇張、高對比的畫面 | 「最後一擊加上 impact frame。」 |
| perceived latency（感知延遲） | 等待「感覺」有多久，而不是實際有多久 | 「降低搜尋的 perceived latency，查詢本身一樣久也沒關係。」 |
| optimistic UI（樂觀更新介面） | 不等伺服器確認就先顯示結果，失敗再還原 | 「按讚改用 optimistic UI，出錯時還原。」 |
| graceful degradation（優雅降級） | 某個部分故障時，其餘部分以較少的功能繼續運作 | 「推薦服務掛掉時要能 graceful degradation，改顯示固定清單。」 |
| progressive disclosure（漸進式揭露） | 先顯示基本內容，需要時再展開細節 | 「進階設定改用 progressive disclosure。」 |
| information scent（資訊氣味） | 連結文字等線索，讓人判斷這條路能不能找到想要的東西 | 「從 information scent 的角度檢查導覽列的文字。」 |
| liveness（活性） | 保證好的事情最終會發生 | 「檢查 liveness：每個已接受的工作最終都會完成或失敗。」 |
| deadlock freedom（無死結） | 任何一組工作都不會卡在彼此互相等待的狀態 | 「證明這些鎖符合 deadlock freedom，不然就給我發生死結的路徑。」 |
| linearizability（線性一致性） | 對共享資料的每個操作，看起來都在開始與結束之間的某一瞬間生效，所以寫入完成後，之後的讀取一定會看到這個值或更新的值 | 「這個快取的讀取符合 linearizability 嗎？找出反例。」 |
| vacuously true（空泛為真） | 只因為沒有東西可以檢查，所以才成立 | 「確認這個測試不是 vacuously true：讓我看它失敗一次。」 |

### 2. 先複述給我聽

**適合：** 背景又長又亂，或是要交出一件你從沒寫成文字的例行工作。<br>
**別用：** 合理的做法只有一種。如果問超過五題還沒完，就直接叫它開始。

```text
先不要開始，也不要提方案。關於[主題]，我手上有的全部資訊是：[貼上筆記、聊天記錄或語音逐字稿]。

首先，用你自己的話複述：你認為我的目標是什麼，我想解決的問題又是什麼。

接著，針對還缺的部分問我：我怎麼做決定、資訊從哪裡來、我會怎麼檢查結果，以及你什麼時候該停下來問我。一次只問一個問題。等我確認後才開始做。
```

出處：改編自[這則推文](https://x.com/poteto/status/2104744961904394699)、pstack 的 [`in-your-own-words`](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md)，以及長文 [Automate Anything with Grok Bot](https://x.com/poteto/status/2123159537016533493)。

### 3. 先拿證據

**適合：** 除錯、查核事實、接手不熟的程式碼。<br>
**別用：** agent 碰不到真實的檔案、日誌或系統。少了這些，它只能猜。

```text
只能讀，不要改任何檔案。

請實證（be empirical）。查清楚[對象]現在是怎麼運作的，以及為什麼會出現[症狀]。可以的話，請重現問題。

告訴我最可能的原因，每個判斷都要附上我能查證的東西：檔案與行號、指令輸出或日誌記錄。沒辦法查證的，請標明是猜測。
```

出處：「be empirical」來自[這則推文](https://x.com/poteto/status/2127183911050690606)。

### 4. 目標與證明

**適合：** 寫功能、修 bug、處理資料。這是日常最常用的一套。<br>
**別用：** 成果好壞全看品味，沒有能判定通過與否的檢查。

```text
目標：[用一句話寫結果，不要寫步驟]。
完成條件：[能明確判定通過或不通過的檢查]。
不能弄壞：[必須維持原樣的部分]。

修根本原因，不要只處理表面症狀。做完後，讓我看到它真的能用：實際輸出、截圖，或修改前後的對照。「編譯通過」不算完成。
```

出處：改編自 pstack 的原則 [`prove-it-works`](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-prove-it-works/SKILL.md) 與 [`fix-root-causes`](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-fix-root-causes/SKILL.md)。

### 5. 把目標拉到不合理

**適合：** 程式又慢又臃腫，而你一直只拿到小修小補。<br>
**別用：** 沒有測試，或無法回復到先前版本。絕對不要用在正式環境的資料上。

```text
目標：[選一個]
- 讓[關鍵路徑]快 100 倍。
- 刪掉[模組]一半的程式碼，但不弄壞任何功能。
- 把[模組]修過的每個 bug 都變成屬性測試（property test）。
- 找出[模組]裡沒有明說的不變式（invariant），逐一證明成立，或找出反例。

動手修改之前，先記錄基準值，並準備好能抓出退步的檢查。

我不要最小幅度的修補，也不要長篇計畫。如果有好幾種做法，就各做一個能跑的小版本，實際測量後留下最好的。只有實驗無法決定的選擇才留給我。

如果達不到目標，讓我看你做到哪裡，以及是什麼限制了它。
```

出處：四個目標來自[這則推文](https://x.com/poteto/status/2126754224843473374)；用實驗做選擇的做法來自 [`sharpen`](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md)。

### 6. 我不在也繼續

**適合：** 又長又重複的工作，例如遷移、批次修改、調校。<br>
**別用：** agent 無法檢查自己的結果。那只會讓錯誤累積得更快。

```text
我要離開一下。請一直做到[你能自行檢查的終點]為止，或在達到[時間或費用上限]時停止。

可以回復的決定，你自己做。無法回復的事都留給我，包括[推送、部署、刪除、傳訊息給別人]。

一次只改一處。檢查之後，在[日誌檔]加一行：做了什麼、為什麼、證據和結果。沒有幫助的修改就還原。同一種做法失敗兩次，就換一種。

結束時，用白話給我一頁總結：完成了什麼、沒完成什麼、哪些需要我決定，並附上你的建議和風險。
```

出處：改編自 pstack 的 [`show-me-your-work`](https://github.com/cursor/plugins/blob/main/pstack/skills/show-me-your-work/SKILL.md) 與 [`never-block-on-the-human`](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-never-block-on-the-human/SKILL.md)。

### 7. 讓規則證明自己有用

**適合：** `AGENTS.md`、規則或固定提示詞越來越長，成果卻沒有變好。<br>
**別用：** 只做一次的任務。

```text
檢查我們在這裡寫給 agent 看的文字：[AGENTS.md、規則、skill、長提示詞]。請在分支上進行。把每條指示歸入以下三類之一：

1. 程式碼或型別已經說明了。刪掉。
2. 可以用 lint、型別、測試或腳本強制執行。做出這項檢查，讓我看到它能擋下一個真實的違規案例，再刪掉文字。
3. 需要判斷。保留，但縮成一句話。

接著測試留下來的文字。開始跑之前，先選定一個真實任務、一份通過／不通過的評分標準，以及刪除規則。每次都用全新的 session，帶著這些文字做三次，不帶也做三次。依照事先訂好的規則刪減，並讓我看結果。
```

出處：[這則推文](https://x.com/poteto/status/2128595523787431957)中審查提示詞的精簡版。需要盲測評分的話，請用原版。

### 8. 幫我跟上進度

**適合：** 剛從別的工作切回來，或 agent 上一則回覆全是術語。<br>
**別用：** 整個過程你都看著。

```text
不要改任何東西。用白話告訴我，從我上一則訊息到現在發生了什麼。

說明改了什麼、為什麼這樣做，以及沒選別的做法讓我們放棄了什麼。

然後只列出等我決定的事。每一項都要有我需要的背景、證據、風險，以及你會怎麼選。如果沒有事情在等我，就直接說沒有。
```

出處：改編自 pstack 的 [`ketchup`](https://github.com/cursor/plugins/blob/main/pstack/skills/ketchup/SKILL.md) 與 [`bro`](https://github.com/cursor/plugins/blob/main/pstack/skills/bro/SKILL.md)。

### 9. 先畫圖再找漏洞

**適合：** 付款、退款、訂單、簽核，或任何重試可能造成損害的功能。<br>
**別用：** 靜態頁面或用完就丟的腳本。

```text
不要改任何程式碼。讀懂[功能]現在的運作方式，把所有狀態和轉換畫成 Mermaid 狀態圖，失敗、逾時和取消也要包含在內。

列出必須永遠成立的規則，例如[絕不向同一位客戶重複扣款]。

然後用並行、重試、逾時，以及重複或順序錯亂的訊息，設法打破每條規則。每找到一個漏洞，就逐步寫出觸發它的最短路徑，並附上相關的程式碼行。

等我看過這些路徑，我們再決定怎麼修。
```

出處：pstack [`statechart`](https://github.com/cursor/plugins/blob/main/pstack/skills/statechart/SKILL.md) 的輕量版。原版會檢查形式化模型，這套則仰賴 agent 的推理，所以沒找到漏洞不代表沒有漏洞。

### 10. 把流程存下來

**適合：** 剛把一件事做成，而且之後會重複做。<br>
**別用：** 大概不會再做第二次。

```text
這次成功了。把它存成可重複使用的[skill、範本或腳本]，讓全新的 session 也能照著做。

只有一個正確答案的步驟，全部寫成程式碼。只有需要判斷的步驟才寫成文字說明。

內容要包含：目標、需要的輸入及其來源、我怎麼做判斷、什麼時候該停下來問我，以及怎麼檢查結果。只適用於今天的細節不要放進去。

然後證明它可行：用[另一份輸入]從頭跑一次，讓我看結果。
```

出處：根據長文 [Automate Anything with Grok Bot](https://x.com/poteto/status/2123159537016533493)，以及[這則回覆](https://x.com/poteto/status/2129446769574736124)談到的「把流程變成確定性程式碼」。

### 11. 懷疑那個數字

**適合：** agent 回報速度提升，或任何用數字衡量的改善。<br>
**別用：** 沒有牽涉到測量。

```text
先別說這是改善。讓我看你是怎麼測出[說法]的。

1. 你到底測了什麼、用什麼資料，和正式環境有什麼不同？
2. 工作真的有執行嗎？請排除快取已預熱、分支被跳過、提早出錯，以及測錯指標的可能。
3. 在相同條件下，交替執行修改前和修改後的版本，各至少 5 次。給我中位數和範圍。
4. 瓶頸在哪裡？它能解釋這麼大的改善嗎？

如果差距小於每次執行之間的波動，就說沒有可測得的差異。
```

出處：改編自 pstack 的 [`benchmark-checklist`](https://github.com/cursor/plugins/blob/main/pstack/skills/benchmark-checklist/SKILL.md)。

### 12. 別再犯同樣的錯

**適合：** 老專案裡到處是權宜寫法，新的 agent 又一直照抄。<br>
**別用：** 下週就會大改的早期草稿。

```text
不要加新功能。讀這個 repo 近期的 commit、還原記錄、bug 修正、審查意見，以及解釋權宜寫法的註解，找出至少發生過兩次的錯誤。

針對每一項，讓我看證據，並按以下順序提出可行的最強修法：調整結構讓它不可能發生、型別、會在訊息裡指出正確做法的 lint、測試，最後才是文件。

另外列出無用的程式碼、權宜寫法，以及只是重述程式碼的註解，並說明哪些可以刪。

等我同意後再動手。一次修一項，每項一個 commit，並讓我看到每個新檢查都能擋下一個過去真實發生的錯誤。
```

出處：改編自 pstack 的 [`correct`](https://github.com/cursor/plugins/blob/main/pstack/skills/correct/SKILL.md)。

## 背後的八個想法

引文保留英文原文，後面是中文說明。

1. **要求得比合理範圍更多。** "[your prompts should feel a little delusional](https://x.com/poteto/status/2126754224843473374)"：提示詞應該帶點不切實際。目標越大，檢查也要一樣強。
2. **開始之前，先讓 agent 複述目標。** "[restate in your own words what you think my goals are](https://x.com/poteto/status/2104744961904394699)"：用你自己的話複述你認為我的目標是什麼。還沒動工時，修正誤會的代價最低。
3. **別預設要求最小改動。** "[what seems like a harmless bandaid may lead to that pattern being copied by the next agent](https://x.com/poteto/status/2121646643124809848)"：看似無害的 OK 繃，可能會被下一個 agent 照抄。以前的人手動打補丁，是因為很少有時間好好做。"[agents change this calculus](https://x.com/poteto/status/2121646643124809848)"：agent 改變了這筆帳，所以有時值得直接修根本原因，即使改動比較大。
4. **要求證據。** 加上 "[be empirical](https://x.com/poteto/status/2127183911050690606)"，就是要 agent 實際去查，而不是用猜的。
5. **多學詞彙。** "[you can only ask for what you can imagine](https://x.com/poteto/status/2128224903812006072)"：你只能要求你想像得到的東西。第 1 套下方有[十二個可以先學的詞](#可以先學的詞)。把話寫清楚也一樣重要："[the terminal skill was english composition](https://x.com/poteto/status/2097580035930751417)"，原來最終極的技能是英文寫作；"[the only thing left between you and what you want is whether you can form a clear thought and put it into words](https://x.com/poteto/status/2097580035930751417)"，你和目標之間，只差能不能想清楚，並用文字表達出來。
6. **把指示當成成本。** 程式碼庫裡的非結構化文字 "[can hurt model performance](https://x.com/poteto/status/2128593148456898836)"（可能拉低模型表現），所以要測試你的文字有沒有幫助。
7. **從零開始。** "[just prompt and observe the failure modes](https://x.com/poteto/status/2065261102888575028)"：直接下提示詞，觀察它怎麼失敗。同樣的失敗重複出現時，再寫成 skill；更好的做法是用 lint 規則或程式結構，讓它不可能發生。
8. **輔助工具會越來越少。** Lauren 說 pstack 是 "[a disappearing plugin](https://x.com/poteto/status/2129623012693725272)"（一個正在消失的外掛），並建議投資在 "[your codebase, static analysis, verification](https://x.com/poteto/status/2129624509712138361)"（程式碼庫、靜態分析、驗證）。

這一頁也一樣。懂了一套提示詞的用意之後，你自己的一句話往往就夠了。

## 其他人的相關作品

- **Addy Osmani** [轉發了「delusional」那則推文](https://x.com/addyosmani/status/2126789804600029549)，之後寫了 [Your Ambition is your Agent's Bottleneck](https://x.com/addyosmani/status/2128026328871952420)。其中一個練習是：把預估時程除以 30，再問要怎樣才能趕上那個日期。如果目標拉高後還原率跟著上升，就先補上缺少的檢查。
- **Brian D. Evans** 搶先體驗時[做了兩個 Grok Bot](https://x.com/BrianDEvans/status/2093386515972030780)：一個依投資標準篩選募資簡報，另一個追蹤各個 AI 訂閱的用量。推文提到 Grok Bot 能透過訪談了解你的背景，和第 2 套的做法相近。
- **Matt Pocock** 列出的[前三名 skill 作者](https://x.com/mattpocockuk/status/2105022638368403658)中就有 Lauren。兩人聊過之後，Matt 主張[多用抽象，再配上嚴格的 lint 規則](https://x.com/mattpocockuk/status/2106425743479546343)，減少 agent 出錯的空間。Matt 也[特別提到 Lauren 演講中的一句話](https://x.com/mattpocockuk/status/2122316570852487441)："nuance tends to lead to slop"，模糊地帶往往會產出粗製濫造的東西。
- **Ibelick** 做了 [extract-taste](https://x.com/Ibelick/status/2128766346716500384)，這個 skill 能從視覺參考中整理出字體、元件、版面和動態效果。Lauren 說它是 "[a really nice skill!](https://x.com/poteto/status/2129499522242146793)"
- **swyx** 發布了在 AI Engineer CODE 拍攝的 [Grok Bot 深度介紹](https://x.com/swyx/status/2128724609763877013)：Lauren 的 bot 在 Slack 上和同事的 bot 討論出修改方式，再帶著 PR 回來。Lauren 的 [AI Engineer 演講](https://youtu.be/O_zcc6Xl12g)則談團隊如何快速交付又不犧牲品質。

## 測試過什麼

第 2、3、4 套的英文版用 Claude Sonnet 在 [python-humanize](https://github.com/python-humanize/humanize) 的副本上試跑過：第 2、3 套各一次，第 4 套兩次，文字略有不同。三套都做到了它描述的事：第 2 套複述目標，而且一次只問一題；第 3 套查出一個真實 bug 的原因，沒有動到任何檔案；第 4 套修好另一個 bug，並列出修改前後的輸出。

這說明它們至少成功過一次，不代表比你自己的寫法更好。其餘九套和所有中文版，都還沒有按現在的文字測試過。

## 致謝

- **[@SUOHA_AI](https://x.com/SUOHA_AI)** 寫了[這個 repo 的起點，一篇中文長文](https://x.com/SUOHA_AI/status/2129810628533440681)。12 種情境和「適合／別用」的格式都來自該文。這裡的提示詞是依據一手來源重寫的。原文聲明其提示詞不代表 Lauren 本人的建議，這裡的版本也一樣。
- **Lauren Tan（[@poteto](https://x.com/poteto)）** 是大部分想法的來源。想要完整的工作流程，請安裝 [pstack](https://github.com/cursor/plugins/tree/main/pstack)。

發現引文有誤或連結失效，歡迎開 issue。

## 授權

[MIT](LICENSE)。部分內容改編自同為 MIT 授權的 pstack，詳見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。引用的推文版權屬於原作者。
