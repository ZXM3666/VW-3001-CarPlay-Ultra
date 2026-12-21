# 安装包校验

[安装包下载](https://github.com/ZXM3666/VW-3001-CarPlay-Ultra/releases/tag/v5.2.17) · [SHA-256 校验表](https://github.com/ZXM3666/VW-3001-CarPlay-Ultra/releases/download/v5.2.17/SHA256SUMS.txt) · [Mac 教程](Mac.md) · [Windows 教程](Windows.md)

下载与电脑对应的完整 ZIP，按教程第一节核对 SHA-256。只解压外层，在安装目录执行安装器的 `files` 命令，确认显示 `SIGNATURE OK` 且文件检查通过。校验不通过时停止操作，重新获取同一发行包。

| 文件 | SHA-256 |
|---|---|
| `CarPlay-Ultra-5.2.17-macOS-Universal.zip` | `a9baa3326b86fd18aa3dd5596882f7f1dec2e2639ae9135367ceac7cc1e1f4a5` |
| `CarPlay-Ultra-5.2.17-Windows-x64.zip` | `2731b2ae9ba9907155b472b5baff86df0bbc70541acf753b14d0dce8ff6be540` |
| `Ultra.zip` | `b58e295721a2197dfcc3babc9d2231b0cb4a85e2b325fc9fd72fddeab8fa277b` |
| `Ultra.zip.sig` | `d6bfee568514dc116920087f189352e21b8e47a9832f6d2a2181a9c5397178b7` |
| `Ultra-public.pem` | `83b45ea1d00142fb84d37917c459ba7af2fa4c3b0cbb069dbb6c7147da2b14f5` |

## 单独核对数据包

安装器内置 Ed25519 公钥。原始公钥十六进制值为 `a4e26662e184bbbfff275680038db69001486e9d891cd8b14bb13174637e3989`。如需独立核对，可下载 [数据包](https://github.com/ZXM3666/VW-3001-CarPlay-Ultra/releases/download/v5.2.17/Ultra.zip)、[签名](https://github.com/ZXM3666/VW-3001-CarPlay-Ultra/releases/download/v5.2.17/Ultra.zip.sig) 和 [公钥](https://github.com/ZXM3666/VW-3001-CarPlay-Ultra/releases/download/v5.2.17/Ultra-public.pem)，放在同一目录，用支持 Ed25519 的 OpenSSL 执行下方命令。

```sh
openssl pkeyutl -verify -pubin -inkey Ultra-public.pem -rawin -in Ultra.zip -sigfile Ultra.zip.sig
```

成功时会显示 `Signature Verified Successfully`。签名仅覆盖内层数据包，外层 ZIP 需单独核对摘要。
