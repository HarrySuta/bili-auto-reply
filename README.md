# Bili-Aumess

开启 B 站关键词自动回复开关（`keys_reply`）。该开关的服务端接口可用，但客户端界面未提供入口，脚本直接调用接口完成设置。

免配置 Python 环境：[Releases](https://github.com/HarrySuta/bili-auto-reply/releases) 提供打包好的可执行文件。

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

1. 终端输出二维码，使用 B 站 App 扫码确认
2. 输出「自动回复开启成功」即生效，随登录态持续有效

**关闭**：将 `main.py` 中 `keys_reply` 改为 `"0"` 后重新执行。

## 注意

- 登录凭据仅在本地内存中使用，不落盘、不上传
- 依赖非公开接口，B 站改版可能失效
- 二维码有效期约 3 分钟，过期后重新执行

## License

MIT
