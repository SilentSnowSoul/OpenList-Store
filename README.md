# OpenList-Store

OpenList 各仓库共用的 [OpenSpec](https://github.com/Fission-AI/OpenSpec) Store：跨实现的行为契约（specs）集中在本仓，各实现仓库只保留自己的 changes。

## 成员仓库

- OpenList（Go 主程序）
- OpenList-APIPages
- OpenList-Docs
- OpenList-Frontend
- OpenList-Mobile
- OpenList-Worker

specs 中未注明适用范围的条目对所有实现均适用；仅适用于部分实现的条目在标题或正文标注适用范围。

## 使用

成员仓库首次接入时，在本仓 checkout 目录已 clone 到本机的前提下，于成员仓库根目录执行：

```sh
openspec store bind <本仓的本机 checkout 路径>
```

在本仓内创建 change：

```sh
openspec new change <change-id> --store openlist
```
