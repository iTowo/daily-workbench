[Uploading RELEASE_NOTES-v1.0.0.md…]()
# 日常任务 · 个人工作台 v1.0.0

可安装的团队任务 PWA，用于派发任务、跟踪完成情况、查看月度统计并导出 Excel。

## 本版功能

- 成员独立看板：任务、状态、备注、开始/结束时间、反馈标记。
- 状态颜色：已完成绿色、进行中橙色、待完成/未分配灰色。
- 首页全员历史完成、近 6 个月堆叠图、月度明细、当月完成榜。
- 点击月份柱子/表头进入月度明细；悬停月份联动右侧完成榜。
- 顶部统计卡全部可点击：任务总数、已完成、进行中、待完成、本月完成均可下钻。
- 新增任务粘贴一段话，自动识别标题、时间、反馈和状态；不自动指派负责人。
- 导出真实 `.xlsx` 表格：按成员/月份，月度汇总或逐条完成明细。
- 每 5 分钟自动保存；正常操作即时保存。
- 成员管理、JSON 导入/导出、示例数据重置。
- 成员毕业：毕业成员从主界面隐藏，任务与历史完成数据归档到「毕业成员」，可恢复在职。
- 所有下钻页面右上角有关闭按钮，可快速返回。
- PWA：manifest、Service Worker、192/512 图标、GitHub Pages 工作流。

## 文件

- `daily-workbench-pwa-1.0.0.zip`：完整静态站点，解压后即为仓库内容。
- `SHA256SUMS.txt`：`80ddb6136961ccb708bd2c2f9433b1746d5664466785a225df77a7164adad03a`

## 本地运行

```powershell
Expand-Archive .\daily-workbench-pwa-1.0.0.zip -DestinationPath .\daily-workbench-pwa
cd .\daily-workbench-pwa
python -m http.server 4173
```

打开 `http://127.0.0.1:4173/`。

## 发布到 GitHub Pages

1. 将仓库设置为公开，`main` 分支。
2. 把本包内容上传到仓库根目录。
3. Settings → Pages → Source 选择 **GitHub Actions**。
4. 工作流 `Deploy PWA to GitHub Pages` 完成后，站点地址为：
   `https://itowo.github.io/daily-workbench/`
5. Chrome/Edge 可“安装”为桌面应用，手机浏览器可“添加到主屏幕”。

> 私有仓库使用 GitHub Pages 需要 GitHub Pro/Team 等付费计划。
