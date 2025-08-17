## step1

```shell
docker compose up -d
```

启动完成后能成功访问 `http://localhost:8000/docs/`

## step2

进入容器后执行下面命令下载要用的模型：

```shell
mineru-models-download -s modelscope -m all
```

完成！
