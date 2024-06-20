## .env

这个是 Nonebot 的环境变量文件。在这个项目中，会导入的环境变量文件一定有 `.env` 和 `.public.env`。

在 `.env` 中，当你设置了 `ENVIRONMENT` 属性的值，例如设置为 `prod`，则导入的配置文件还会有 `.env.prod`。

关于配置文件的语法，可以阅读 [官方文档](https://nonebot.dev/docs/appendices/config)。

## 这个项目的额外配置文件

这个项目为了方便部署，添加了一些额外的字段。所有都可以在 `src/config.py` 中查询。

因为可能会涉及到一些隐私，以及是否在生产环境中使用的一些量，所以就是「可选，可以自行在`.env`中自行配置」的了。

### ADMIN_ID

设置绝对管理员的帐号，在目前运行的小镜bot中，设置的是我的 QQ 号。默认为 `-1`，即谁也不是管理员。

```
ADMIN_ID = 123123123
```

### ADMIN_GROUPS

设置可以管理抓小哥后台信息的管理群，是一个 QQ 群号的列表。默认是空列表。

```
ADMIN_GROUPS = [123123321, 123321567]
```

### MY_NAME

一个 `list[str]`，可以设置对这个 Bot 的自定义称呼。

```
MY_NAME=["小小镜", "小柊镜"]
```

这样，当你喊「小小镜！！！」的时候，bot 就会回复你「在！！！」了。

### CUSTOM_REPLIES

在「小镜！！！」中自动回复的规则，默认是空字典。

```
CUSTOM_REPLIES = '{
    "123123321": "此方",
    "9183659135": "小司"
}'
```

### PREDRAW_IMAGES

是否在服务器开启的时候先把所有小哥的图片模板画好，默认为 `False`，当然你填 0 和 1 也行。

### SQLALCHEMY_DATABASE_URL

设置 SQLAlchemy 库所使用的数据库地址，如果你需要将小镜 bot 用在其他数据库上，你可以配置此项目。

### ENABLE_WHITE_LIST

填写 `True` 或 `False`，如果你需要应用白名单（在测试中之类的），你可以启用这一项。

### WHITE_LIST_GROUP

设置白名单应用的群聊，是一个 int 列表。例如：

```
WHITE_LIST_GROUP=[123123123, 321321321]
```

在 `ENABLE_WHITE_LIST` 为 `True` 的时候，会启用白名单，只能够回应在一些群聊里的指令。
