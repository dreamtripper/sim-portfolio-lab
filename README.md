# 模拟投资研究平台

本仓库托管 **模拟投资研究平台** 的纯静态交互可视化页面（HTML + Plotly.js），通过 GitHub Pages 提供只读研究展示。

## 平台简介

- **研究对象**：虚拟模拟账户（虚拟初始资金均 100 万元），采用双基准评价体系（`BENCH_GLOBAL_EW` 全球等权基准 / `BENCH_CSI300` 沪深300基准）：
  - `A_6040`（`v2.0_global_6040_q`）：经典全球股债金战略平衡参照锚（季度再平衡）；
  - `B_RISK_PARITY`（`v2.1_bl_turbulence_m`）：Black-Litterman 量化动量观点 + 马氏金融湍流风控（稳健防御核心，月度调仓）；
  - `C_GLOBAL_TIMING`（`v2.1_cont_tsmom_m`）：全球连续多速度 EWMAC 趋势 + 10% 波动率管理 + 4% 无交易缓冲带（中波进攻，月度调仓）；
  - `D_ASHARE_TIMING`（`v2.1_ashare_cont_tsmom_m`）：A 股 4 风格连续多速度 EWMAC 趋势 + 12% 波动率管理 + 4% 无交易缓冲带（中高波择时，月度调仓）。
- **核心原则**：严格因果 T+1 撮合（`signal_date < exec_date`）、显式现金余额计息、独立成交流水复算净值校验（误差 `< 1e-8`）。
- **最新行情日期**：`2026-12-18`
- **最近静态导出时间**：`2026-12-21 19:19:21 (UTC+8)`

## 免责声明

本平台仅展示基于公开市场历史行情构建的虚拟研究账户（虚拟初始资金 100 万元），不构成任何投资建议，与任何真实投资账户完全隔离。

## 版权与联系

© 2026 dreamtripper · 模拟投资研究平台. All Rights Reserved. | 联系邮箱：[liu.jy.nku@gmail.com](mailto:liu.jy.nku@gmail.com)
