目前硬碟空間不足，需要定期清理

所以現在有一支 Crontab，每個月做一次 `./launcher cleanup`

（手動：用 `root` 在 `/var/discourse` 裡做 `./launcher cleanup`）

如果需要 update docker，可以看

https://meta.discourse.org/t/how-do-i-manually-update-discourse-and-docker-image-to-latest/23325