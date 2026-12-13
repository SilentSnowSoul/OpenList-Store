# OpenList-Store

OpenList 各仓库共用的 [OpenSpec](https://github.com/Fission-AI/OpenSpec) Store：specs 与 changes 全部集中在本仓，成员仓库是只含 `openspec/config.yaml` 的指针项目。

`GLOSSARY.md` 与 `docs/adr/` 也在本仓：术语表和 ADR 跟随 specs，约束所有实现。

## 成员仓库

- OpenList（Go 主程序）
- OpenList-APIPages
- OpenList-Docs
- OpenList-Frontend
- OpenList-Mobile
- OpenList-Worker

specs 中未注明适用范围的条目对所有实现均适用；仅适用于部分实现的条目在标题或正文标注适用范围。

## 使用

新机器上 clone 并登记本仓（id 必须是 `openlist`）：

```sh
git clone https://github.com/SilentSnowSoul/OpenList-Store.git ~/codebase/OpenList-Store
openspec store register ~/codebase/OpenList-Store --id openlist
```

成员仓库的 `openspec/config.yaml` 只有一行 `store: openlist`，登记后在该仓库内直接运行 `openspec` 命令即可。

## History

`changes/archive/` 含从各成员仓库迁入的已归档 change。OpenList（Go）与 OpenList-Worker 同名的三个 change 以 `-openlist` / `-openlist-worker` 后缀区分。
