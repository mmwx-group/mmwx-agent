# MMWX Agent

MMWX Agent 是妙妙屋 X 主控的遠端伺服器元件。本倉庫只提供官方二進位、容器部署範例、升級腳本和使用文件；Agent 源碼與構建流程不在此公開倉庫中。

## 安裝

推薦在主控的「服務管理 → 新增伺服器」中生成專屬安裝命令。該命令已包含主控地址、一次性 Token、運行模式及平台參數，不要直接分享給其他人。

- 裸機安裝：在目標伺服器執行主控生成的一鍵命令。
- Docker：參考 [Docker 部署](docs/INSTALL.md#docker-部署)。
- 支援架構：Linux `amd64`、`arm64`；裸機服務支援 systemd 與 OpenRC。

完整步驟見 [安裝說明](docs/INSTALL.md)。

## 升級

優先在主控中使用「Agent 管理 → 升級 Agent」。主控不可用或升級中斷時，可在 Agent 伺服器執行：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/mmwx-group/mmwx-agent/main/scripts/upgrade-agent.sh)
```

指定版本：

```bash
curl -fsSL https://raw.githubusercontent.com/mmwx-group/mmwx-agent/main/scripts/upgrade-agent.sh \
  -o /tmp/upgrade-agent.sh
sudo bash /tmp/upgrade-agent.sh v0.5.10
```

腳本優先從 MMWX CDN 下載，GitHub Release 作為回退；替換前會驗證 Ed25519 簽名。詳見 [升級與回滾](docs/UPGRADE.md)。

## 文件

- [安裝說明](docs/INSTALL.md)
- [升級與回滾](docs/UPGRADE.md)
- [常見故障排查](docs/TROUBLESHOOTING.md)
- [第三方授權](THIRD_PARTY_NOTICES.md)

## 安全提醒

- 只使用主控生成的 Token，且不要提交 `.env`、`config.yaml` 或運行資料。
- 不要繞過簽名失敗；這通常表示下載不完整、CDN 正在切換版本或檔案遭到篡改。
- Releases 中的校驗和、分離簽名與 manifest 應視為同一個發佈單元。

## 授權

本倉庫中的官方二進位與 MMWX 專有內容受 [Binary Distribution Terms](LICENSE) 約束；第三方元件保留各自授權。
