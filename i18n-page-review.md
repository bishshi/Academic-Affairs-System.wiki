# 页面中文字符串核对记录

本记录对应此前静态扫描检出中文的 22 个 `web/src/views` 页面。页面脚本中的固定提示、状态和日期等显示文案已按本次修改处理；这里记录仍被扫描发现的中文及保留原因。扫描为零也不代表接口、共享组件、导出文件和真实页面已完成验收。

| 页面文件 | 本次核对结果及保留项 |
| --- | --- |
| `AcademicPlanningView.vue` | 中文用于识别既有接口返回的建议、假设和学期格式，再映射为本地化文案。 |
| `ApprovalCenterView.vue` | 中文用于兼容已有调课类型映射。 |
| `BaseDataView.vue` | 中文是可编辑、可保存的学位和教室类型默认值。 |
| `ComprehensiveAssessmentsView.vue` | 保留测评方案、维度、规则的可编辑默认值及提交到接口的说明。 |
| `CourseSelectionView.vue` | 固定界面文案已处理，当前模板和脚本未检出中文字符串。 |
| `CurriculumView.vue` | 保留会写入方案的版本号默认值。 |
| `DegreeAwardsView.vue` | 保留可编辑的学位批次和学位名称默认值。 |
| `DormitoryHygieneView.vue` | 保留图表内部堆叠标识及提交到接口的分配名称、原因。 |
| `EvaluationView.vue` | 保留会写入评价方案的维度名称默认值。 |
| `ExamsView.vue` | 固定界面文案已处理，当前模板和脚本未检出中文字符串。 |
| `ExperimentGradesView.vue` | 保留会写入评分方案的评分项默认名称。 |
| `ExperimentsView.vue` | 固定界面文案已处理，当前模板和脚本未检出中文字符串。 |
| `GradesView.vue` | 保留成绩分项的业务值、默认名称及旧数据识别条件；预设按钮显示标签已翻译。 |
| `GraduationAuditsView.vue` | 保留可编辑的毕业审核批次名称默认值。 |
| `GraduationClearanceView.vue` | 保留可编辑、会保存的离校批次及事项默认值。 |
| `MakeupExamsView.vue` | 固定界面文案已处理，当前模板和脚本未检出中文字符串。 |
| `PersonnelView.vue` | 保留会保存的特殊标签值和国籍默认值；特殊标签选项使用翻译显示。 |
| `SchedulesView.vue` | 保留会保存的上课节次名称及课表修订版名称。 |
| `StudentProfileView.vue` | 保留会保存的特殊标签值和国籍默认值；特殊标签选项使用翻译显示。 |
| `TeachingMonitoringView.vue` | 中文用于匹配既有接口返回的原因，再映射为本地化文案。 |
| `TeachingTasksView.vue` | 固定界面文案已处理，当前模板和脚本未检出中文字符串。 |
| `WarningsView.vue` | 保留可编辑、会保存的预警规则名称默认值。 |

上述保留项可能进入用户界面；是否需要为存量业务数据提供显示映射，应结合接口和使用场景继续核对。考试及排课后台任务的返回信息、其他接口错误、导出正文和浏览器语言切换仍需逐项验收；不应将页面静态扫描视为这些内容已完成翻译。
