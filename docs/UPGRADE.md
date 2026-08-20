# 升級與回滾

## 從主控升級

在「服務管理 → Agent 管理」中先升級一台測試伺服器。確認 Agent、Xray、節點連接和流量上報正常後，再批量升級其餘伺服器。

## 手動升級

```bash
sudo bash <(curl -fsSL https://raw.githubusercontent.com/mmwx-group/mmwx-agent/main/scripts/upgrade-agent.sh)
```

腳本會：

1. 識別 `amd64` 或 `arm64`；
2. 在 `/var/lib/mmw-agent-update` 建立受限暫存區；
3. 依次嘗試 MMWX CDN、GitHub Release 和 GitHub 代理；
4. 驗證二進位簽名與發佈 manifest；
5. 備份舊二進位，替換後驗證服務健康；
6. 驗證失敗時保留或恢復舊版本。

指定版本：

```bash
sudo bash scripts/upgrade-agent.sh v0.5.10
```

## Docker 升級

```bash
docker compose pull
docker compose up -d --force-recreate
docker compose logs --tail=100 mmw-agent
```

不要在容器內執行裸機升級腳本；容器更新應以重新拉取映像完成。

## 人工回滾

裸機升級腳本會在 `/usr/local/bin/` 保留帶時間戳的備份。只有自動回滾失敗時才需要人工處理：

```bash
ls -lt /usr/local/bin/mmw-agent.bak-* | head
```

確認備份後，停止 Agent、恢復指定檔案並重新啟動服務。systemd 使用 `systemctl restart mmw-agent`，Alpine/OpenRC 使用 `rc-service mmw-agent restart`。
