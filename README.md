# AlanWayPoint -发布的版本记录、校验记录

**AlanWayPoint**是我(开发者)自主独立开发的一款航线规划软件，这个存储库将作为不可变的时间戳，用于记录软件更新情况。

**介绍网站**：[https://flyplan.cn](https://flyplan.cn)

## 目的
- 提供可公开验证的发布时间表和版本历史记录。
- 提供可信的SHA-256校验和来验证官方二进制文件的完整性。
- 防止对软件内容的篡改、伪造和虚假指控。
- 我们每次发布软件的新版本都将上传存档作为记录。

## 重要通知
源代码不在这里托管。只发布发布二进制文件及其相应的校验和。
任何AlanWayPoint二进制文件的完整性都可以通过将其SHA-256哈希值与该存储库版本中发布的哈希值进行比较来验证。

## 验证
所有版本都由GitHub平台的时间戳签名。验证下载：
1. 从官方源代码下载该文件。
2. 计算它的SHA-256哈希值（例如，在Linux/Mac上使用‘ sha256sum your_file ’，或者在Windows上使用‘ Get-FileHash your_file ’）。
3. 将其与此处相应版本中列出的散列进行比较。

任何不匹配都意味着文件已被更改，不应该被信任。

# AlanWayPoint - Public Release Ledger

This repository serves as a public, immutable ledger and timestamp of all official releases of the software **AlanWayPoint**.

## Purpose
- To provide a publicly verifiable record of release timelines and version history.
- To provide trusted SHA-256 checksums for verifying the integrity of the official binaries.
- To prevent tampering, forgery, and false accusations regarding the software's content.

## Important Notice
The source code is not hosted here. Only the release binaries and their corresponding checksums are published.
The integrity of any AlanWayPoint binary can be verified by comparing its SHA-256 hash to the one published in the releases of this repository.

## Verification
All releases are signed by the GitHub platform's timestamp. To verify a download:
1. Download the file from the official source.
2. Calculate its SHA-256 hash (e.g., using `sha256sum your_file` on Linux/Mac, or `Get-FileHash your_file` in PowerShell on Windows).
3. Compare it to the hash listed in the corresponding release here.

Any mismatch means the file has been altered and should not be trusted.
