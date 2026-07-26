# xui-cf-deployer 源站带 TLS 改造版

本文件夹包含两个脚本:

- `xui_cf_deployer.py` —— 作者 byJoey 的**原始脚本**(源站不带 TLS,CF SSL = flexible)。
- `xui_cf_deployer_tls.py` —— 我改的**源站带 TLS 版本**(CF SSL = full,Cloudflare 到源站那一段也加密)。

两者用法完全一样,交互式运行:`python3 xui_cf_deployer_tls.py`,按提示输入域名、Cloudflare 邮箱、Global API Key、协议即可。

## 原版 vs 改造版的区别

链路是 `客户端 ⟷ Cloudflare 边缘 ⟷ 你的源站(VPS)`。

- **客户端 ⟷ CF** 这一段:两个版本都是 TLS(CF 边缘用它给你域名签发的证书,客户端始终走 https/443)。所以**客户端订阅、连接方式两版完全相同**,不用改客户端。
- **CF ⟷ 源站** 这一段:
  - 原版 = 明文 HTTP(CF SSL 设成 `flexible`,3x-ui 入站 `security=none`)。
  - 改造版 = TLS 加密(CF SSL 设成 `full`,3x-ui 入站 `security=tls` + 自签证书)。

也就是说,改造只影响"CF 到你服务器"这一跳,把它从裸奔变成加密,更抗识别、更安全。客户端侧无感知。

## 具体改了哪四处

1. **新增证书常量**(文件顶部):`CERT_DIR / CERT_FILE / KEY_FILE`,以及 `CF_SSL_MODE = "full"`。

2. **新增 `ensure_origin_cert(domain)` 函数**:运行时若证书不存在,自动用 `openssl` 生成一张自签证书(CN=你的域名,有效期 10 年)放到 `/etc/x-ui/cf_certs/`。保留了原脚本"零配置、不用手动申请证书"的特点。

3. **`ws_stream_settings()` 改为带 TLS**:`security` 从 `none` 改成 `tls`,并加上 `tlsSettings`(serverName=域名、alpn=http/1.1、指向自签证书)。函数多接收一个 `domain` 参数。

4. **`main()` 与 `insert_inbounds()` 串联 domain**:插入入站前调用 `ensure_origin_cert(domain)`;`insert_inbounds` 多传一个 `domain`;并把 `set_ssl_mode(..., "flexible")` 改成 `set_ssl_mode(..., CF_SSL_MODE)`(即 full)。

## 为什么用自签证书 + full 而不是 strict

- `full` 模式下 Cloudflare 只要求源站"有 TLS"、但**不校验证书是否受信**,所以自签证书就够用,不需要域名验证、不用开 80 端口、不依赖 acme,最省事。
- 若你想更严格(`strict`,会校验证书),把文件顶部的 `CF_SSL_MODE` 改成 `"strict"`,并把 `/etc/x-ui/cf_certs/origin.pem` 和 `origin.key` 换成 **Cloudflare 后台生成的 Origin Certificate**(免费、15 年有效)。其余不用动。

## 运行前提

- 服务器已安装并运行 3x-ui(`x-ui` 服务),数据库在 `/etc/x-ui/x-ui.db`。
- 已安装 `openssl`(绝大多数 VPS 自带;没有就 `apt install openssl` 或 `yum install openssl`)。
- 有一个托管在 Cloudflare 的域名,以及 Cloudflare 邮箱 + Global API Key。

## 卸载

改造版沿用原脚本的卸载逻辑(模式 2),会恢复 DNS、SSL 模式、Origin Rules 并删除创建的入站。自签证书文件 `/etc/x-ui/cf_certs/` 卸载后会保留(无害),需要的话手动 `rm -rf /etc/x-ui/cf_certs` 即可。
