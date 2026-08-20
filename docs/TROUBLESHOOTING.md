# 常見故障排查

## Agent 顯示離線

先確認服務和最近日誌：

```bash
systemctl status mmw-agent --no-pager
journalctl -u mmw-agent -n 100 --no-pager
```

Alpine/OpenRC：

```bash
rc-service mmw-agent status
tail -n 100 /var/log/messages
```

再檢查目標機能否訪問主控 HTTPS 地址，並確認系統時間、DNS、Token 和主控域名沒有變更。

## 下載或升級失敗

- `curl (23)`：通常是磁碟空間、inode 或目錄寫入權限不足。
- TLS unexpected EOF：CDN 或鏈路中斷；腳本會原地重試並回退 GitHub。
- 簽名不匹配：不要強行替換二進位，稍後重試並確認系統時間正常。
- `permission denied`：確認更新目錄未掛載為 `noexec`，並使用最新版升級腳本。

```bash
df -h /var/lib/mmw-agent-update /usr/local/bin
df -i /var/lib/mmw-agent-update /usr/local/bin
mount | grep -E '/var|/usr/local'
```

## Docker 容器無法啟動

```bash
docker compose config
docker compose ps
docker compose logs --tail=200 mmw-agent
```

確認已使用 `network_mode: host`，`.env` 中沒有保留示例 Token，並且宿主機端口未被其他 Agent 佔用。

## 主控與 Agent 同機

主控與 Agent 必須使用不同的服務名、Socket 和監聽端口。不要手動共用 Guard、配置目錄或 PID 文件；應使用主控生成的同機安裝方式。

## 提交問題

請提供 Agent 版本、系統類型、CPU 架構、安裝模式及已脫敏的最近 100 行日誌。不得提交 Token、許可證碼、私鑰、完整 Xray 客戶端憑據或 `.env`。
