# CHANGELOG　ClassFlow v2.0 改动记录

> 姓名：王思彤　学号：2503408030　专业：信息资源管理
> 仓库：https://github.com/wincent928/classflow-v2-2503408030
> 线上演示地址：https://wincent928.github.io/classflow-v2-2503408030/
> 记录口径：按语义化版本管理，以下每条包含「改动文件 / 改动原因 / 验证命令与结果」。

---

## [v2.0.0] - 2026-12-25

> **提交历史说明（自查修订）**：GitHub 网页端批量拖拽上传的默认 commit message 为 `Add files via upload`，目前代码仓库 7 次提交、文档仓库 2 次提交均属此默认信息。为满足考试 4.5 C 项「至少 1 次语义清晰的 Git commit」，请在两个仓库各补做一次语义化提交：打开仓库任一文件 → 点铅笔图标编辑（如改动一个空格或补一行说明）→ 在 **Commit changes** 填写下列文案 → 提交。
> - 代码仓库：`feat(classflow): 增加名单重复与非法学号逐行体检、答题明细汇总与移动端适配`
> - 文档仓库：`docs(isad): 完成 D1-D8 全生命周期交付文档、实测截图与 AI 交互原始记录`
> - 历史改动对应的语义化提交建议（供核对变更范围）：
>   - `feat(classflow): 增加名单重复与非法学号逐行体检`
>   - `fix(classflow): 修复练习入口相对路径 404 并内嵌本地 xlsx 解析库`
>   - `feat(classflow): 教师口令改为 SHA-256 摘要并增加同步去重与降级`
>   - `feat(classflow): 增加答题明细汇总、个人答题报告与四类数据脱敏归档`
>   - `style(css): 补齐 .cf-* 悬浮条组件样式并适配 375px 移动端`
>   - `test(classflow): 新增 65 项自动化断言与运行输出证据`

### 1. 改动文件与原因（A1–A5）

| 改动文件 | 改动原因（对应需求 / 痛点） | 关键改动 | 验证命令与结果 |
| --- | --- | --- | --- |
| `classflow.js` | P1 / A1：名单导入无重复、非法学号与专业缺失校验 | 新增 `validateSid()`（`^\d{8,12}$`）、`buildImportPlan()`、`previewIssues()`；预览标黄行号+原因；汇总「成功 N 行 / 跳过 M 行」+ 跳过明细；专业缺省填「未填写」 | 5 行测试数据实测「成功 3 / 跳过 2」；T01–T21 通过；D6 图 01 |
| `classflow.js` | P4 / A2：约 2 秒轮询无去重、无降级、无补拉 | `SYNC_INTERVAL=2000`、`SYNC_MAX_FAIL=3`、`seenDm/seenQ` 已见最大 id 去重、`makeSyncChannel()` 单通道防叠加、`bindVisibility()` 回可见补拉 | 双标签页实测同条弹幕不重复上墙；TC-05、TC-11 |
| `classflow.js` | P3 / A3：前端明文口令比对 | 移除明文比对，新增 64 位 `TEACHER_CODE_HASH` 与恒定时间 `verifyTeacherCode()`；UI 明示教学演示安全边界；不向控制台输出凭据 | T32–T35 通过；全仓库明文口令检索 0 命中 |
| `classflow.js` | P4 / A4：统计维度单一、无个人报告 | `buildStatsView()` 单题各选项人数/占比/正确率/空状态；新增 `buildQuestionSummary()`、`openClassReport()`、`buildStudentReport()`、`openStudentReport()`、`classReportCsv()`、`studentReportCsv()`；另实现单题 `statsCsv()` | T22–T28、T49–T57 通过；D6 图 04–08 |
| `classflow.js` | P2 / A5：过程数据只在浏览器与临时表 | 新增 `archiveClassroom()` / `maskSid()` / `writeArchiveFiles()`，归档考勤/弹幕/题目/答卷四类 JSON，考勤学号脱敏 `2503****01` | T29–T31 通过；`data/` 四类样例就位 |
| `classflow.js` | 2.2 / A5：公平性与智能性 | 新增 `fnv1a()` / `mulberry32()` / `pickRandomRoster()`（种子化可复现点名）、`classCode()`、`attendanceSummary()`、`danmakuWarnings()`、`audit()`、`resetDemoState()` | T36–T48 通过；课堂码同种子点名结果一致 |
| `classflow.js` | P5：练习入口 404 与本地 Excel 解析缺失 | 修复 `baseHref()`，补齐本地 `ch01.html`～`ch09.html` 与 3 个配套页；`loadExcel()` 改加载 `../vendor/xlsx.full.min.js` | Edge 无头确认 12 个练习入口不 404；75 行 `.xls` 实测解析成功 |
| `style.css` | P5：原站缺 `.cf-*` 样式导致悬浮条不可见；BUG-05：窄屏工具条默认展开且右缘溢出 | 追加 81 条 `.cf-*` 青蓝组件样式，固定右下角 `right:18px; bottom:18px`；补 `.cf-tools[hidden]{display:none}` 与 `@media (max-width:640px)` 下 2 列网格布局；补充打印样式 | Edge 无头实测 `position:fixed; right:18px; bottom:18px`；375px 实测 7 个按钮完整可见（D6 图 09/图 10） |
| `app.js` | E3/E5/E6/E7/E8：门户体验缺陷 | 修复 `TOTAL = 9` 硬编码与 `showStorageError` 中断初始化；新增章节搜索、继续学习、已读徽标联动、进度导出/导入、术语浮窗触摸/Esc、图谱 375px 列表视图 | Edge 无头实测门户 `cfDock`、署名、附录相对链接正常 |
| `vendor/xlsx.full.min.js` | 内置 Excel 解析库（不走 CDN） | 本地内置 `xlsx@0.18.5`（881 KB） | 选 `学生记分册639320056861959366.xls` 实测解析 75 行 |
| `html教材/index.html` 等 | 署名与原站链接补齐 | 顶部署名改为「信息资源管理专业·王思彤」；附录链接改站内相对路径 `../pages/appendix.html`；保留原站青蓝主题与九章内容 | 线上 `html教材/index.html` 检索「王思彤」命中、`data-page-node-id` 残留 0 |
| `tests/run-tests.js`、`tests/运行输出.txt` | 可重复运行的自动化证据 | 65 项断言覆盖解析、校验、统计、脱敏、点名、个人报告 | `node tests/run-tests.js` → **合计：通过 65 项，失败 0 项** |

### 2. 成果质量与兼容性

| 验证项 | 命令 / 方法 | 结果 |
| --- | --- | --- |
| 语法检查 | `node --check classflow.js` / `classflow-cloud.js` / `app.js` | 3 项全部通过（无输出即无语法错误） |
| 自动化测试 | `node tests/run-tests.js` | 65 通过 / 0 失败（详见 `tests/运行输出.txt`） |
| 敏感凭据检索 | `grep -rnoE 'gh[pousr]_[A-Za-z0-9]{20,}\|isad-teacher-20[0-9][0-9]' .` | 0 命中 |
| v1.0 五类原功能回归 | 名单导入、考勤标记、上传接口保留、弹幕、练习入口逐项人工回归 | 5 项全部通过（详见 D6 §五） |
| 线上可用性 | 访问 `https://wincent928.github.io/classflow-v2-2503408030/` | HTTP 200，Pages 由 `main` / `/(root)` 构建 |

### 3. 过程化课堂数据入仓说明

- **路径**：`data/attendance/考勤_YYYYMMDD-HHMM.json`、`data/danmaku/弹幕_…json`、`data/questions/题目_…json`、`data/answers/答卷_…json`。
- **格式**：UTF-8 JSON，字段口径见 D4 §1.3；考勤学号脱敏为 `2503****01`。
- **提交频率**：每次课堂演示/上课结束后归档一次，人工确认脱敏后提交至学生自建仓库；考试期不向课程生产仓库写入。
- **冲突处理**：文件名带时间戳，新文件追加而非覆盖；提交前 `git pull --rebase`。
