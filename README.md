# xui-cf-deployer-tls

> 在 3x-ui 上一键部署走 Cloudflare CDN 的 VLESS / Trojan / VMess 节点,**源站带 TLS(CF SSL = full),全程加密**。
>
> One-click deploy of Cloudflare-CDN VLESS/Trojan/VMess nodes on 3x-ui, with **origin-side TLS** (CF SSL = full). A TLS-enabled fork of [byJoey/xui-cf-deployer](https://github.com/byJoey/xui-cf-deployer).

## 这是什么

基于 [byJoey/xui-cf-deployer](https://github.com/byJoey/xui-cf-deployer) 改造。原脚本会在装了 3x-ui 的服务器上,一键创建 VLESS/Trojan/VMess 节点、自动配置 Cloudflare(DNS、SSL、Origin Rules)、并生成订阅链接。

**本仓库的区别:把源站那一段也加了 TLS。**

链路是 `客户端 ⟷ Cloudflare 边缘 ⟷ 源站(VPS)`:

- **客户端 ⟷ CF**:原版和本版都是 TLS(CF 边缘用它给你域名签发的证书)。客户端连接方式两版完全一样。
- **CF ⟷ 源站**:
  - 原版 = 明文 HTTP(CF SSL = `flexible`,入站 `security=none`)
  - **本版 = TLS 加密**(CF SSL = `full`,入站 `security=tls` + 自签证书)

也就是说,本版把"CF 到你服务器"那一跳从裸奔变成加密,更抗识别、更安全。客户端侧无感知,不用改客户端。

## 运行前提

- 服务器已安装并运行 3x-ui(`x-ui` 服务),数据库在 `/etc/x-ui/x-ui.db`
- 已安装 `openssl`(绝大多数 VPS 自带;没有就 `apt install openssl` / `yum install openssl`)
- 一个托管在 Cloudflare 的域名,以及 Cloudflare 邮箱 + Global API Key

## 在 VPS 上运行

以 root 身份,从本仓库拉取脚本并运行:

```bash
cd /root
wget -O xui_cf_deployer_tls.py https://raw.githubusercontent.com/yzhiheng05/xui-cf-deployer-tls/main/xui_cf_deployer_tls.py
python3 xui_cf_deployer_tls.py
```

没有 `wget` 就用 `curl`:

```bash
curl -fL -o xui_cf_deployer_tls.py https://raw.githubusercontent.com/yzhiheng05/xui-cf-deployer-tls/main/xui_cf_deployer_tls.py
python3 xui_cf_deployer_tls.py
```

运行前建议先备份数据库:`cp /etc/x-ui/x-ui.db /etc/x-ui/x-ui.db.bak`

> 提醒:用 root 运行;给节点用**单独的子域名**(别和面板混);脚本会把整个域名的 CF SSL 模式改成 `full`,灰云直连的记录不受影响,确认该域名下没有别的橙云记录会被误伤即可。

## 使用方法

```bash
python3 xui_cf_deployer_tls.py
```

交互式按提示操作:

1. 模式:`1` 安装 / `2` 卸载 / `3` 查看上次订阅
2. 绑定域名(建议用**单独的子域名**给节点,别和面板混)
3. Cloudflare 邮箱
4. Cloudflare Global API Key
5. 协议:`1=vless, 2=trojan, 3=vmess`,逗号分隔,留空=全部

完成后会在 3x-ui 里建好节点、配好 Cloudflare、并打印订阅链接。

## full 还是 strict

脚本默认 `CF_SSL_MODE = "full"`,配自签证书即可(CF full 模式不校验源站证书,最省事)。

想更严格(会校验证书):把脚本顶部的 `CF_SSL_MODE` 改成 `"strict"`,并把 `/etc/x-ui/cf_certs/origin.pem` 和 `origin.key` 换成 **Cloudflare 后台生成的 Origin Certificate**(免费、15 年有效)。其余不用动。

## 相对原版改了哪四处

1. 顶部新增证书路径常量 `CERT_DIR / CERT_FILE / KEY_FILE` 和 `CF_SSL_MODE = "full"`
2. 新增 `ensure_origin_cert()`:运行时用 `openssl` 自动生成自签证书到 `/etc/x-ui/cf_certs/`
3. `ws_stream_settings()` 的 `security` 从 `none` 改为 `tls`,带上 `tlsSettings`(serverName / alpn / 证书)
4. `main()` 与 `insert_inbounds()` 串联 `domain`,并把 `set_ssl_mode(..., "flexible")` 改为 `full`

## 卸载

沿用原脚本的卸载逻辑(运行后选模式 `2`),会恢复 DNS、SSL 模式、Origin Rules 并删除创建的入站。自签证书目录 `/etc/x-ui/cf_certs/` 卸载后会保留(无害),需要时手动 `rm -rf /etc/x-ui/cf_certs`。

## 致谢与许可

原始项目:[byJoey/xui-cf-deployer](https://github.com/byJoey/xui-cf-deployer),感谢原作者 byJoey。本仓库为其衍生改造版,发布/使用请遵守原仓库的开源许可协议。
