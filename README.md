# surge for TerraMaster TOS

运行 surge，在 NAS 上管理 HTTP 下载队列，也可用地址列表处理批量下载。上游开发者为 Junaid Islam，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-surge/releases)

```sh
surge config network.bind_host 127.0.0.1
surge server --batch ./urls.txt --output ./downloads --exit-when-done
```

在 urls.txt 中每行填写一个下载地址。示例将控制接口限制在本机。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/SurgeDM/Surge/releases/tag/v0.13.0) · [对应版本源码](https://github.com/SurgeDM/Surge/tree/v0.13.0)
