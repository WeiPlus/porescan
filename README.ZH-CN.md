# PoreScan

![Stars](https://img.shields.io/github/stars/WeiPlus/porescan?style=flat-square)
![License](https://img.shields.io/github/license/WeiPlus/porescan?style=flat-square)
![Release](https://img.shields.io/github/v/release/WeiPlus/porescan?style=flat-square)
![GoVersion](https://img.shields.io/badge/Go-1.27.2-orange?style=flat-square)

---
语言: [English](./README.md) | 简体中文

---

PoreScan 是使用 Go 开发的轻量离线命令行工具，用于扫描本地文件，检测泄露的密钥与敏感信息。
所有扫描均在本地完成，不会上传任何文件内容或扫描数据。

## 功能
- 纯离线本地扫描
- 支持自定义正则规则
- 扫描结果区分风险等级
- 简洁的文本报告输出
- 跨平台单文件二进制分发

## 安装
在 GitHub Releases 下载对应平台的程序。

## 使用
```bash
porescan ./目标目录
```

## 规则

默认规则文件位于 `rules/default.yaml`。
加载自定义规则文件：

```
porescan --rule ./my-rules.yaml ./目标目录
```

## 贡献

详见 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## 许可证

### MIT许可证