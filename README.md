# 洛克插件市场源

本仓库根目录提供了一个兼容 SillyGirl 插件市场协议的洛克插件源：

```text
https://github.com/qiyeshu0/sillygirl-roco-plugin-source
```

在后台进入「插件市场 → 管理插件源」，粘贴上面的地址并新增。刷新列表后安装「洛克控制台」即可。

市场版本是单文件 `plugins/roco_bot.py`。它把原洛克插件的 `main.py`、`formatters.py`、`roco_client.py` 和 `sillygirl_bridge.py` 打包在一个文件中，安装时不需要手动复制依赖文件，也不需要第三方 Python 包。插件功能、配置表单、QQ 官方群/C2C/频道/频道私信事件和原来的多文件插件保持一致。

每次修改 `extensions/roco_bot/` 后，先运行：

```bash
./scripts/build-roco-market-plugin.sh
```

然后提交生成的 `plugins/roco_bot.py` 和 `publicFileIndex.json`。插件市场显示的版本与说明由 `publicFileIndex.json` 控制。

插件安装后仍需在「脚本插件」中打开「洛克控制台」配置服务端地址、API Key、主人 OpenID 等必填项；配置字段与手动安装的洛克插件完全相同。
