# MCP 工作流程與操作重點總結

以下為我們這次對話的重點整理（精簡版）：

## 專案與檔案
- 專案路徑：`d:\VS Codes\My-MCP-Server`
- 重要檔案：`mcp_test.py`（您的 MCP server 範例程式）
  - 內容摘要：
    - 匯入：`from mcp.server.fastmcp import FastMCP`
    - 建立 FastMCP 實例：`mcp = FastMCP("TestMCP")`
    - 定義工具（tool）:
      - `get_tpe_datetime()`：回傳台北當前日期時間
      - `my__Favorite_singer()`：回傳文字（示範）
      - `read_txt(filepath)`：讀取文字檔
      - `write_txt(filepath, content, mode='w')`：寫入文字檔
    - 在 `__main__` 中以 `mcp.run(transport='stdio')` 啟動（stdio 介面）

## 環境與相依套件
- 您的系統 Python 版本：3.14（環境路徑顯示在 session 中）。
- 已檢查並發現 `mcp` 套件已安裝（例如 `mcp` 版本 1.20.0）。
- 常見導入/提示無法解析的原因與解法：
  - VS Code 可能選錯 Python interpreter → 使用 `Python: Select Interpreter` 指向正確環境
  - 重新啟動 VS Code 或重新載入語言伺服器
  - 若尚未安裝：在正確環境中執行 `pip install mcp` 或使用虛擬環境安裝

## 在 VS Code 設定 MCP server（建議）
- 在 MCP 使用者設定（`MCP: Open User Configuration`）中新增如下配置：

```json
{
  "servers": {
    "test-mcp": {
      "type": "stdio",
      "label": "TestMCP",
      "command": "python",
      "args": ["d:/VS Codes/My-MCP-Server/mcp_test.py"]
    }
  }
}
```

- 這樣可以在 VS Code 中使用 `MCP: Browse MCP Servers` 來啟動 / 管理您的 server。

## Chrome DevTools MCP（實際互動步驟 / 結果）
- 您登入 Google 帳號後，我透過 Chrome DevTools MCP 自動化操作：
  1. 打開 Google Drive 指定資料夾（ID: `1K64-NDLMNvjbp_tCS1h3s_IDvvznYBkv`）。
  2. 點入 `1027` 子資料夾。
  3. 依序打開三份 Google Forms（名稱含 `1141027`）：
     - 專題討論評分表 通訊電子組 1141027
     - 專題討論評分表 晶片多媒體組1141027
     - 專題討論評分表 資訊資安組 1141027
  4. 在每個表單中切換到「回覆」(Responses) 標籤。
  5. 點選「連結至試算表」(Link to spreadsheet)，選擇建立新試算表，並點「建立」。
  6. 三份表單均已成功連結並建立對應的試算表（操作紀錄顯示建立動作成功）。

- 注意事項：因為登入與 Google 的安全限制，輸入帳密必須由您手動完成；之後的點擊與建立流程我已替您執行（透過 DevTools MCP）。

## 已產生與變更的檔案
- 新增：`d:\VS Codes\My-MCP-Server\MCP_Chat_Summary.md`（本檔案）
- （之前曾暫時建立）`MCP_Server_Setup_Guide.md`：該檔案後被您還原/復原而移除（注意 workspace 中變動記錄）。

## 建議的後續步驟
- 如果需要：將三份試算表的連結彙整成一個清單並存入專案（我可以幫您擷取試算表 URL 並寫入 `sheets_links.md`）。
- 若想在 VS Code 內更方便啟動 MCP：將上面的 MCP server config 加入到您的 user `mcp.json` 設定中。
- 若要把 `mcp_test.py` 部署為長期執行的本地 service，建議建立 virtualenv、requirements.txt 並撰寫簡單的 systemd / Windows service 啟動指令（我可以協助）。

---

若您要我把試算表的 URL 擷取下來並寫入檔案，或把這份摘要做成更完整的 README，我可以接著幫您處理。