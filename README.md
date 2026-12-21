# 模拟投资研究平台

本仓库托管 **模拟投资研究平台** 的纯静态交互可视化页面（HTML + Plotly.js），通过 GitHub Pages 提供只读研究展示。

## 平台简介

- **研究对象**：虚拟模拟账户（涵盖全球配置、风险平价与跨市场/A股择时策略，虚拟初始资金均 100 万元：`PORT_A_6040`、`PORT_B_RISK_PARITY`、`PORT_C_GLOBAL_TIMING`、`PORT_D_ASHARE_TIMING`），采用双基准评价体系（`BENCH_GLOBAL_EW` 全球等权基准 / `BENCH_CSI300` 沪深300基准）。
- **核心原则**：严格因果 T+1 撮合（`signal_date < exec_date`）、显式现金余额计息、独立成交流水复算净值校验（误差 `< 1e-8`）。
- **最新行情日期**：`2026-12-18`
- **最近静态导出时间**：`2026-12-21 10:09:03 (UTC+8)`

## 免责声明

本平台仅展示基于公开市场历史行情构建的虚拟研究账户（虚拟初始资金 100 万元），不构成任何投资建议，与任何真实投资账户完全隔离。

## 版权与联系

© 2026 dreamtripper · 模拟投资研究平台. All Rights Reserved. | 联系邮箱：[liu.jy.nku@gmail.com](mailto:liu.jy.nku@gmail.com)
