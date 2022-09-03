# 使用Docker部署Mimosa

[Mimosa-docker](https://hub.docker.com/r/nathan21hz/mimosa)

```
docker run -p [port]:5000 -v [config_path]:/app/external nathan21hz/mimosa
```

- 端口：`5000`
- 任务配置/外部模块目录：`/app/external`

注意
* 请将外部模块需要的第三方package加入 `/app/external/requirements.txt` 中