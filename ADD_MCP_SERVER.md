.vscode/mcp.json# 在 VS Code 中新增 MCP Server（中文指南）

此文件根據 Visual Studio Code 官方文件「Add an MCP server」整理與中文說明，目的是讓你快速了解如何在工作區或使用者設定中註冊 MCP（Model Context Protocol）伺服器並在 VS Code 中使用其工具。

> 注意：MCP 伺服器會在你的機器上執行任意程式碼。只有在你信任來源時才啟用或執行伺服器。

## 主要概念

- MCP（Model Context Protocol）是一個開放標準，讓 AI 模型透過統一介面（tools/resources/prompts）存取外部工具或服務。
- 在 VS Code 中，MCP 伺服器可以提供工具（tools）、資源（resources）與預設 prompt（prompts），並在 Chat 視圖（Ctrl+Alt+I）中被呼叫。

## 先決條件

- 安裝最新版 Visual Studio Code
- 已啟用/能使用 GitHub Copilot（依使用情況而定）

## 在 VS Code 中啟用 MCP 支援

VS Code 使用設定 `chat.mcp.access` 控制 MCP 伺服器可用範圍：

- `all`（預設）：允許所有 MCP 伺服器
- `registry`：只允許來自註冊中心（registry）的伺服器
- `none`：不允許任何 MCP 伺服器

企業環境可以透過裝置管理或 GitHub Copilot 原則集中控管。

## 新增 MCP 伺服器的方法（選項）

1. 從 Extensions 視圖安裝 MCP 伺服器
2. 在 `.vscode` 資料夾中建立或編輯 `mcp.json`（workspace）
3. 在使用者設定中新增 MCP 伺服器
4. 在 dev container 中新增（容器化）
5. 自動發現（當伺服器支援）
6. 從命令列安裝

## `mcp.json` 配置格式（重要）

`mcp.json` 主要有兩部分：

- `servers`: 定義 MCP 伺服器與其連線設定
- `inputs`:（選用）用於保存需要在啟動時提示的敏感資料（例如 API keys）

VS Code 支援多種傳輸類型，常見為 `stdio`（本機執行）與 `http`（網路）。

### stdio（標準輸入/輸出）伺服器範例（本機 Python）

```json
{
  "servers": {
    "myPythonMcp": {
      "type": "stdio",
      "command": "python",
      "args": ["-u", "${workspaceFolder}/mcp_server/server.py"],
      "env": {
        "API_KEY": "${input:api-key}"
      },
      "envFile": "${workspaceFolder}/.env",
      "dev": {
        "watch": ["**/*.py"],
        "debug": { }
      }
    }
  },
  "inputs": [
    {
      "type": "promptString",
      "id": "api-key",
      "description": "請輸入 API Key",
      "password": true
    }
  ]
}
```

說明：
- `-u`（unbuffered）對於 stdio 伺服器常用，避免輸出被緩衝。
- `env` 可以使用 `${input:...}` 參考 `inputs` 中定義的敏感參數。
- `dev.watch` 可指定檔案變更時自動重啟（開發模式）。

### HTTP / SSE 伺服器範例

```json
{
  "servers": {
    "myHttpMcp": {
      "type": "http",
      "url": "http://localhost:3000/mcp",
      "headers": {
        "Authorization": "Bearer ${input:api-token}"
      }
    }
  },
  "inputs": [
    {
      "type": "promptString",
      "id": "api-token",
      "description": "請輸入 API Token",
      "password": true
    }
  ]
}
```

HTTP 伺服器會先嘗試 HTTP Stream transport，若不支援則 fallback 到 SSE（Server-Sent Events）。

## MCP 伺服器命名慣例

- 使用 camelCase（例如 `githubIntegration`、`fileSystem`）
- 避免空白或特殊字元
- 每個伺服器名稱需唯一

## 安全性與信任

- 第一次啟動伺服器時，VS Code 會提示是否信任該伺服器，請務必確認來源與設定。
- 若不信任，則伺服器不會啟動，Chat 請求也會在不使用該伺服器工具的情況下繼續。
- 可使用指令 `MCP: Reset Trust` 來重設信任設定。

## 開發模式與除錯

- 可在配置中加入 `dev` 物件來啟用開發模式（`watch`、`debug`）。
- 若出現問題，Chat 視圖或 `MCP: List Servers` -> `Show Output` 可以查看伺服器日誌。
- 若使用 Docker 啟動 stdio 伺服器，請勿使用 detach（`-d`），伺服器必須在 foreground 運行。

## 測試與使用（快速上手）

1. **建立配置文件**  
   在工作區的 `.vscode` 資料夾中建立 `mcp.json` 文件（完整路徑為 `.vscode/mcp.json`）。  
   如果 `.vscode` 資料夾不存在，請先手動建立。

2. **配置 MCP 伺服器**  
   在 `.vscode/mcp.json` 中新增伺服器配置，例如：

   ```json
   {
     "servers": {
       "myPythonMcp": {
         "type": "stdio",
         "command": "python",
         "args": ["-u", "${workspaceFolder}/mcp_server/server.py"],
         "env": {
           "API_KEY": "${input:api-key}"
         },
         "envFile": "${workspaceFolder}/.env",
         "dev": {
           "watch": ["**/*.py"],
           "debug": {}
         }
       }
     },
     "inputs": [
       {
         "type": "promptString",
         "id": "api-key",
         "description": "請輸入 API Key",
         "password": true
       }
     ]
   }
   ```

3. **啟動 MCP 伺服器**  
   開啟 VS Code 的 Chat 視圖（快捷鍵：`Ctrl+Alt+I`），執行 `MCP: List Servers`，檢查伺服器是否正確啟動。

4. 若是第一次啟動，確認信任提示後啟動伺服器。
5. 在 chat 中可以直接使用工具或以 `#toolName` 指定工具，或在 agent 模式下讓工具自動被呼叫。

## 最小 Python stdio MCP 伺服器樣板（示意）

> 注意：這僅為示意，真實的 MCP Server 需實作 MCP protocol（JSON-RPC 或官方的 tool schema），建議參考 Model Context Protocol 官方 repo。

```python
# server.py - 非完整實作，只示意如何讀寫 stdin/stdout（unbuffered）
import sys
import json

# 讀取 stdin（範例，實務請使用完整的 MCP 協定實作）
for line in sys.stdin:
    try:
        data = json.loads(line)
        # 處理資料並回傳（此處僅回 echo 範例）
        resp = {"echo": data}
        print(json.dumps(resp), flush=True)
    except Exception as e:
        # 日誌/錯誤輸出
        print(json.dumps({"error": str(e)}), flush=True)
```

建議：直接參考或 fork 官方 MCP server 範本（https://github.com/modelcontextprotocol/servers）以取得正確的協定實作。

## 常見問題與排錯

- 無法啟動：檢查 `command` 是否存在於 PATH，或使用完整路徑。
- Docker 無法啟動：確認沒有使用 `-d`（detach）。
- 工具數量過多：單次 chat 請求最多 128 個工具，超過請減少工具或分組工具集。
- 查看輸出：使用 Chat 視圖的 Show Output 或 `MCP: List Servers` -> Show Output。

## 小結與後續建議

- 先用 `mcp.json` 在工作區測試本機 stdio Python 伺服器。
- 練習把簡單工具暴露成 MCP tool（例如列出工作區檔案、查詢資料庫）並在 Chat 中呼叫。
- 若需要，我可以幫你在此專案中加入一個最小可用的 Python MCP server 範例（包含測試與啟動腳本）。

---

參考：
- VS Code 官方文件（Add an MCP server）: https://code.visualstudio.com/docs/copilot/customization/mcp-servers#_add-an-mcp-server
- Model Context Protocol 官方網站: https://modelcontextprotocol.io/
- MCP servers repository: https://github.com/modelcontextprotocol/servers


