# 安装包校验

[安装包下载](https://github.com/ZXM3666/VW-3001-CarPlay-Ultra/releases/tag/v5.2.18) · [SHA-256 校验表](https://github.com/ZXM3666/VW-3001-CarPlay-Ultra/releases/download/v5.2.18/SHA256SUMS.txt) · [Mac 教程](Mac.md) · [Windows 教程](Windows.md)

下载与电脑对应的完整 ZIP，按教程第一节核对 SHA-256。只解压外层，在安装目录执行安装器的 `files` 命令，确认显示 `SIGNATURE OK` 且文件检查通过。校验不通过时停止操作，重新获取同一发行包。

| 文件 | SHA-256 |
|---|---|
| `CarPlay-Ultra-5.2.18-macOS-Universal.zip` | `28a92b612c38206324f0ed135ba5cd4aa0627af372d2b13549aa647281d95921` |
| `CarPlay-Ultra-5.2.18-Windows-x64.zip` | `10bbf60fb4ce4f272105613ddfce42def76da3d6731af032d8f8445cc59168c0` |
| `Ultra.zip` | `92367c75870df036f9b4526ae6bfa01fd66deeb2750fd7bb0c0876286f2e75a8` |
| `Ultra.zip.sig` | `2cb8197715ae4849e702a73f259829cf272da427f7042f13ecf2401431e4a37f` |
| `Ultra-public.pem` | `ffaa3af67f6810f54d177e780736c97c5092a31b7e17d30da72fcd64b37d38ca` |

## 单独核对数据包

安装器内置 Ed25519 公钥。原始公钥十六进制值为 `a21b4ffacff146d690980085c1832bfa93692a9cb619d289cfbef655cc6d0016`。如需独立核对，可下载 [数据包](https://github.com/ZXM3666/VW-3001-CarPlay-Ultra/releases/download/v5.2.18/Ultra.zip)、[签名](https://github.com/ZXM3666/VW-3001-CarPlay-Ultra/releases/download/v5.2.18/Ultra.zip.sig) 和 [公钥](https://github.com/ZXM3666/VW-3001-CarPlay-Ultra/releases/download/v5.2.18/Ultra-public.pem)，放在同一目录，用支持 Ed25519 的 OpenSSL 执行下方命令。

```sh
openssl pkeyutl -verify -pubin -inkey Ultra-public.pem -rawin -in Ultra.zip -sigfile Ultra.zip.sig
```

成功时会显示 `Signature Verified Successfully`。签名仅覆盖内层数据包，外层 ZIP 需单独核对摘要。
