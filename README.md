# 電影院售票系統

用 Python 寫的文字介面售票系統，包含場次、選位、票價和報表。程式設計課程作業。

## 功能

- 列出場次並購票
- 依年齡和分級計算票價
- 座位管理與交易紀錄
- 今日營收報表

## 開始使用

需要 Python 3，不用安裝套件。

```bash
git clone https://github.com/cometjolin-cmyk/Cinema-114-1-computer-program.git
cd Cinema-114-1-computer-program
python3 cinema.py
```

第一次執行會自動建立 `cinema.db` 和範例場次。

## 怎麼用

輸入數字選擇功能：1 購票、2 看今日報表、3 離開。

## 使用技術

Python、SQLite

## 檔案說明

- `cinema.py`：完整版，資料存在 SQLite，**建議執行這一份**
- `my.py`：自己練習的版本，資料只存在記憶體，多了店家管理選單
- `my self_cinema.py`：早期草稿

## 已知限制

- `my self_cinema.py` 第 64 行用了全形冒號，目前無法執行，改成半形 `:` 即可繼續除錯。
