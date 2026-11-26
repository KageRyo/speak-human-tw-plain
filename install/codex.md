# Codex 安裝指南

Codex 可從個人 skills 目錄載入，也可以用在單一專案或單次對話。

## 方法一：單次使用（最快）

clone 下來，用 `codex exec` 指定讀取規則：

```bash
git clone https://github.com/KageRyo/speak-human-tw-plain.git speak-human-tw && cd speak-human-tw
codex exec -C . "讀取 ./SKILL.md 與 ./references/ 下所有檔案，按規則改寫以下文字，這次直接套用不用先問我：

（貼上你的文字）"
```

> **為什麼要加「這次直接套用不用先問我」**
>
> 這個 skill 預設會先列一張建議清單、問你「以上 N 處有什麼地方是你覺得需要修改的嗎？」，等你回覆才動筆。但 `codex exec` 是一次性非互動執行，沒有人能回答那個問句，它會列完清單就結束，你拿不到改寫版。
>
> SKILL.md 有偵測非互動環境並自動跳過確認的規則，但明確寫在指令裡最保險。想看清單再決定的話，把這句拿掉、改用互動式的 `codex` session。

只想標問題不改稿：

```bash
codex exec -C . "讀取 ./SKILL.md，用 annotation mode 檢查以下文字，只標問題不要改寫：

（貼上你的文字）"
```

## 方法二：專案內常駐（推薦）

在你常用的專案裡放一份，並在專案根目錄的 `AGENTS.md` 寫明觸發條件：

```bash
cd your-project
git clone https://github.com/KageRyo/speak-human-tw-plain.git skills/speak-human-tw
```

`AGENTS.md` 加這段：

```markdown
## 寫作風格
當任務涉及「去 AI 味」「說人話」「改自然一點」「校對後發布」這類改寫時，
讀取並遵循 skills/speak-human-tw/SKILL.md 的六步流程；
處理電子報、貼文、文案、回信等對外文字時主動套用。
程式碼、log、設定檔、命令輸出不套用。
```

之後在這個專案裡對 Codex 說「幫這段去 AI 味」就會命中。

## 方法三：Codex skills 目錄

要在各個專案都能呼叫，把 fork 裝進 `~/.agents/skills/`。

```bash
git clone https://github.com/KageRyo/speak-human-tw-plain.git ~/.agents/skills/speak-human-tw
```

開新對話，用 `$speak-human-tw` 呼叫。有裝 Claude Code 時，可以[共用同一份](../README.md#codex-和-claude-code-共用安裝)。

## 更新

```bash
cd speak-human-tw && git pull
```

symlink 安裝的話 pull 一次全部生效。

## 注意

- Codex 對「只讀 SKILL.md」的 lite 模式支援最好；長文或需要完整誤殺防護時，記得在指令裡明確要求「連同 references/ 一起讀」
- 改寫銷售頁、含價格與承諾條款的文字時，可以在指令尾端加一句「改完列出保護清單核對結果」，強制它輸出回讀證據
