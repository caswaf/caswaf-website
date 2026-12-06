---
title: "Web Bot Auth规则"
description: "验证AI智能体和爬虫的HTTP消息签名，用它们声明的密钥目录核对，把签过名的智能体和抓取程序区分开。"
---

[Web Bot Auth](https://datatracker.ietf.org/wg/webbotauth/about/)让智能体或爬虫用[HTTP消息签名（RFC 9421）](https://www.rfc-editor.org/rfc/rfc9421)给每个请求签名。`Signature-Agent`请求头指出智能体的公钥目录，位于`/.well-known/http-message-signatures-directory`，`Signature-Input`和`Signature`携带签名。和`User-Agent`字符串、IP段不同，签名不能挪到别的主机上用，过期后也不能重放。

`Web Bot Auth`规则验证签名，按结果匹配。

## CasWAF检查什么

CasWAF看带`tag="web-bot-auth"`的签名，逐个验证，直到有一个通过：

- 签名带`created`、`expires`和`keyid`，没有过期，也不是在未来创建的，允许60秒的时钟误差
- 签名覆盖`@authority`和`Signature-Agent`请求头，所以只对这个主机、这个目录有效
- 算法是Ed25519
- `Signature-Agent`指出的目录里有一个JWK指纹等于`keyid`的密钥，且签名对得上

结果是下面之一：

| 结果 | 含义 |
| --- | --- |
| `verified` | 有一个签名通过了全部检查 |
| `invalid` | 请求带了Web Bot Auth签名，但格式不对、已过期、是给别的主机的、对不上，或者取不到目录 |
| `unsigned` | 没有Web Bot Auth签名 |

## 运算符

| 运算符 | 值 | 何时匹配 |
| --- | --- | --- |
| `is` | `verified`、`invalid`或`unsigned` | 结果等于该值 |
| `is not` | `verified`、`invalid`或`unsigned` | 结果是其他值 |
| `is in` | 主机列表，用逗号分隔 | 结果是`verified`，且`Signature-Agent`的主机在列表里 |
| `is not in` | 主机列表，用逗号分隔 | 请求没有用这些主机之一的密钥验证通过 |

列表里的主机是目录所在的主机，例如`id.casdoor.com`，比较时不分大小写。`*.example.com`匹配`example.com`的所有子域名。任何一个表达式匹配，规则就匹配。

## 密钥目录

CasWAF通过HTTPS或HTTP取目录，最多跟随3次跳转，5秒超时，最多读1 MB。一个目录的Ed25519密钥缓存一小时，取失败的结果记5分钟。取目录不走代理。

CasWAF不去取回环、内网或链路本地地址上的目录，免得签过名的请求让它访问你的内部服务。要验证目录在你自己网络里的智能体，在`conf/app.conf`里加上：

```ini
webBotAuthAllowIntranet = true
```

## 示例

**放行验证通过的智能体。** 类型`Web Bot Auth`，运算符`is in`，值`id.casdoor.com`，动作`Allow`。放在拦截机器人的`User-Agent`和限流规则前面。

**拦截伪造的签名。** 类型`Web Bot Auth`，运算符`is`，值`invalid`，动作`Block`。

**给智能体用的接口只让签过名的智能体访问。** 一条[组合规则](./rules.md#组合规则)：`URL Path`规则`^/agent-api/` `and` `Web Bot Auth`规则`is not` `verified`，动作`Block`，状态码`401`。

[Casdoor](https://casdoor.ai/docs/agent/web-bot-auth)保管智能体的密钥、发布密钥目录并替智能体签名。
