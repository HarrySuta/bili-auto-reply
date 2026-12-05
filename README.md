# Bili-Aumess

一键开启 B 站「关键词自动回复」开关（`keys_reply`）。这个开关的接口一直存在，但 B 站客户端 UI 没有给入口——脚本直接调接口把它打开。

不装 Python？[Releases](https://github.com/HarrySuta/Bili-Aumess/releases) 有打包好的可执行文件，下载即用。

## 原理

1. 走 B 站 TV 端二维码协议登录（`passport-tv-login`），终端直接渲染二维码
2. 从登录响应中提取 `SESSDATA` / `bili_jct`
3. 调用消息设置接口把 `keys_reply` 置 1：

```
POST https://api.vc.bilibili.com/link_setting/v1/link_setting/set
Cookie: SESSDATA=...; bili_jct=...
Body:  keys_reply=1&csrf=<bili_jct>
```

请求参数使用 B 站 App 的 appkey / appsec 做 MD5 签名（脚本内置）。接口细节见 [api/README.md](api/README.md)。

## 使用

```bash
pip install -r requirements.txt
python main.py
```

1. 终端出现二维码，B 站 App 扫码确认
2. 看到「自动回复开启成功」即完成（跟随登录态有效，一般无需重复跑）

**关闭**：把 `main.py` 里 `keys_reply` 的 `"1"` 改成 `"0"` 再跑一次。

## 注意

- 登录凭据只在本地内存中使用，不落盘、不上传
- 依赖非公开接口，B 站改版可能失效
- 二维码约 3 分钟过期，过期重跑即可

## License

MIT
