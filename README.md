# ferrite-sales-report
铁氧体销售需求诊断报表：QTY 分析、大单定位与 CSV 导出

## 使用

打开 `index.html` 即可离线使用。文件内含 Result_350.xlsx 的 21,062 条销售明细，数量单位为 KPCS（千只）。

支持客户、销售单、物料型号、系列、LET 日期和 Disabled 筛选，按销售单、物料及客户汇总，下钻查看来源行，并导出全部筛选明细。

经济批量和供应覆盖率仅用于情景估算，不能作为实际补充工单数量。

## GitHub Pages

在仓库 Settings → Pages 中选择 `Deploy from a branch`，发布分支为 `main`，目录为 `/ (root)`。

仓库和网页均为公开内容，访问者可以查看、下载及导出报表中的全部明细。
