# 安裝說明

## 主控一鍵安裝（推薦）

1. 登入妙妙屋 X 主控，進入「服務管理」。
2. 新增伺服器並選擇適合的 Xray 運行模式。
3. 複製主控生成的安裝命令，在目標伺服器以 `root` 執行。
4. 等待主控顯示 Agent 在線，再建立入站或節點。

生成的命令包含敏感 Token。不要貼到工單、群組或公開日誌中。

## Docker 部署

Docker 模式必須使用 host network，否則主控動態建立的 Xray 入站端口無法直接暴露。

```bash
git clone https://github.com/mmwx-group/mmwx-agent.git
cd mmwx-agent
cp .env.example .env
```

編輯 `.env`，填入主控生成的地址與 Token，然後啟動：

```bash
docker compose pull
docker compose up -d
docker compose logs -f --tail=100
```

持久化資料位於 `./data/`。備份或遷移時應保留該目錄。

## 配置項

| 變數 | 必填 | 說明 |
|---|---:|---|
| `MMWX_MASTER_URL` | 是 | 主控的公網 HTTPS 地址 |
| `MMWX_MASTER_TOKEN` | 是 | 主控為該伺服器生成的 Agent Token |
| `MMWX_LISTEN_PORT` | 否 | 本地管理端口，預設 `12888` |
| `MMWX_AGENT_IMAGE` | 否 | 官方容器映像地址 |

裸機安裝的配置通常位於 `/etc/mmw-agent/config.yaml`，Xray 配置通常位於 `/usr/local/etc/xray/config.json`。實際路徑以主控生成命令為準。
