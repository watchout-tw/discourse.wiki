### 定期清理硬碟空間

目前硬碟空間不足，需要定期清理

所以現在有一支 Crontab，每個月做一次 `./launcher cleanup`

（手動：用 `root` 在 `/var/discourse` 裡做 `./launcher cleanup`）

如果需要 update docker，可以看

https://meta.discourse.org/t/how-do-i-manually-update-discourse-and-docker-image-to-latest/23325

### Registration IP block

由於我們有 Cloudflare 代管，又有設定一個 IP 最多只有 3 個使用者可以註冊

所以需要在 app.yml 裡面，把 cloudflare 的 template 啟用，才不會遇到有使用者因為相同 IP 被拒絕註冊的問題

https://meta.discourse.org/t/registration-limit-from-ip-address/33969/13