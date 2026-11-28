# alp for TerraMaster TOS

运行 alp，按请求路径汇总 NAS 反向代理日志的访问量、失败次数和延迟。上游开发者为 tkuchiki，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-alp/releases)

```sh
alp json --format=csv -o count,5xx,uri < access.jsonl
```

示例适用于反向代理输出的 JSON 行日志。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/tkuchiki/alp/releases/tag/v1.0.22) · [对应版本源码](https://github.com/tkuchiki/alp/tree/v1.0.22)
