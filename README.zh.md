# dsh-token-handoff

**Session context handoff — never re-paste history you already have.** — 一个 DeepSeek Harness (dsh) skill,四层省 Token 家族的第 handoff 层。

跨会话上下文交接——不再把已有历史重贴一遍。写一张紧凑的 HANDOFF 笔记(目标、决策、下一步、未决、坑),让下一会话暖启动。

> 家族:[dsh-token-skills](https://github.com/WODE25500/dsh-token-skills) 包含全部四层 — handoff、rtk、headroom、caveman。

## 安装

    dsh plugin --profile web add dsh-token-handoff

然后调用 skill: `dsh-token-handoff`.

## 上游

基于/引用 [https://www.npmjs.com/package/context-auto-handoff](https://www.npmjs.com/package/context-auto-handoff)。本仓库是 DSH 适配 — 一个薄 skill,不重造引擎。

## 许可

MIT

