# 代码查询站 A（PDF 路线，独立站）

背景：2026-12-10 Kent 定两条路线分开做两个网站、不混合，市场检验。
原理：官方 Volume 1 PDF 解析成条文树+交叉引用，静态站搜索渲染。
输入：Publications Ontario 301880 PDF 解析结果 2526 条、300 表。
输出：index.html + data-index.js + data-part-1..12.js（懒加载）。
已知缺口：表格正文/插图未结构化（原版 PDF 为准）、版本停在 2025-01-16。
