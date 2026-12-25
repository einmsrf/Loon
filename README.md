# Loon 个人规则

个人规则集，在 Loon 中以远程规则订阅方式引用。新增规则时请在规则上方用注释写明用途，避免日后忘记。注意注释不能写在规则行尾，Loon 解析不了带行尾注释的规则。

| 文件 | Loon 订阅策略 | 用途 |
|---|---|---|
| `rule/loon-emby` | Emby | Emby 服务器，走 Emby 策略组 |
| `rule/loon-emby-lan` | DIRECT | Emby 直连服务器 |
| `rule/loon-proxy` | 香港手动策略 | 指定站点强制走香港代理 |
| `rule/loon-lan` | DIRECT | 工具站与国内站直连 |

订阅地址格式：

```text
https://raw.githubusercontent.com/einmsrf/Loon/refs/heads/main/rule/<文件名>
```

仍保留在 Loon 本地规则中的条目：FINAL 兜底、10.7.0.1/32 直连、腾讯云 CLS 日志上报拒绝、copy2000 走香港时延优选、jable.tv 走台湾时延优选。
