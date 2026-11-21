> 本文件中的 65 页面统计为 2026-11-03 左右的历史静态扫描快照，并非当前进度；运行下方脚本重新生成后再用于评估。

# 前端页面 i18n 进度

此表按 `web/src/views` 下的 Vue 页面文件整理，是静态扫描快照，不代表完整翻译或验收。
使用 `cd web && node scripts/i18n-progress.mjs` 可重新生成表格；更新此文件时同时核对实际界面和相关接口。

此前检出中文的 22 个页面的保留项和核对结论见 [页面中文字符串核对记录](i18n-page-review)。

共 65 个页面：模板仍检出中文 0 个；模板未检出、脚本字符串仍需核对 17 个；模板与脚本字符串均未检出 48 个。

- “模板中文行”统计去除 HTML 注释后，包含汉字的模板行数；一行可能包含多个文案，也可能是业务数据或条件表达式。
- “脚本中文字符串行”统计 TypeScript 字符串和模板字符串中包含汉字的行数，不包括普通注释；其中可能是可编辑默认值、协议兼容映射或其他非界面文本。
- 零并不证明页面已完成：共享组件、服务端返回的标签和错误、图表、导出内容、日期格式及真实语言切换仍需单独检查。
- 按页面逐个核对并翻译；若该页面实际显示的固定文案由后端生成，再定位对应接口和消费者，兼顾兼容性后修改。用户数据、持久化值和协议标识不得直接翻译。

| 页面文件 | 状态 | 模板中文行 | 脚本中文字符串行 |
| --- | --- | ---: | ---: |
| [AcademicCalendarView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/AcademicCalendarView.vue) | 未检出中文，待验收 | 0 | 0 |
| [AcademicOverviewView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/AcademicOverviewView.vue) | 未检出中文，待验收 | 0 | 0 |
| [AcademicPlanningView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/AcademicPlanningView.vue) | 模板未检出，脚本待核对 | 0 | 4 |
| [AccountActivationView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/AccountActivationView.vue) | 未检出中文，待验收 | 0 | 0 |
| [AccountView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/AccountView.vue) | 未检出中文，待验收 | 0 | 0 |
| [ApprovalCenterView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/ApprovalCenterView.vue) | 模板未检出，脚本待核对 | 0 | 1 |
| [BaseDataView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/BaseDataView.vue) | 模板未检出，脚本待核对 | 0 | 2 |
| [CampusRegistrationsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/CampusRegistrationsView.vue) | 未检出中文，待验收 | 0 | 0 |
| [CampusWalletManagementView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/CampusWalletManagementView.vue) | 未检出中文，待验收 | 0 | 0 |
| [ClassroomRepairReportView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/ClassroomRepairReportView.vue) | 未检出中文，待验收 | 0 | 0 |
| [ClassroomRepairsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/ClassroomRepairsView.vue) | 未检出中文，待验收 | 0 | 0 |
| [ClassroomReservationsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/ClassroomReservationsView.vue) | 未检出中文，待验收 | 0 | 0 |
| [ComprehensiveAssessmentsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/ComprehensiveAssessmentsView.vue) | 模板未检出，脚本待核对 | 0 | 13 |
| [CourseAdjustmentsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/CourseAdjustmentsView.vue) | 未检出中文，待验收 | 0 | 0 |
| [CourseEnrollmentManagementView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/CourseEnrollmentManagementView.vue) | 未检出中文，待验收 | 0 | 0 |
| [CourseEquivalencyRulesView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/CourseEquivalencyRulesView.vue) | 未检出中文，待验收 | 0 | 0 |
| [CourseGradeStatisticsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/CourseGradeStatisticsView.vue) | 未检出中文，待验收 | 0 | 0 |
| [CourseSelectionView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/CourseSelectionView.vue) | 未检出中文，待验收 | 0 | 0 |
| [CoursesView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/CoursesView.vue) | 未检出中文，待验收 | 0 | 0 |
| [CurriculumView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/CurriculumView.vue) | 模板未检出，脚本待核对 | 0 | 2 |
| [DashboardView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/DashboardView.vue) | 未检出中文，待验收 | 0 | 0 |
| [DataQualityView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/DataQualityView.vue) | 未检出中文，待验收 | 0 | 0 |
| [DegreeAwardsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/DegreeAwardsView.vue) | 模板未检出，脚本待核对 | 0 | 2 |
| [DormitoryHygieneView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/DormitoryHygieneView.vue) | 模板未检出，脚本待核对 | 0 | 2 |
| [EvaluationView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/EvaluationView.vue) | 模板未检出，脚本待核对 | 0 | 4 |
| [EventAnalyticsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/EventAnalyticsView.vue) | 未检出中文，待验收 | 0 | 0 |
| [ExamsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/ExamsView.vue) | 未检出中文，待验收 | 0 | 0 |
| [ExperimentGradesView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/ExperimentGradesView.vue) | 模板未检出，脚本待核对 | 0 | 4 |
| [ExperimentsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/ExperimentsView.vue) | 未检出中文，待验收 | 0 | 0 |
| [FreeClassroomsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/FreeClassroomsView.vue) | 未检出中文，待验收 | 0 | 0 |
| [GradeAnalyticsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/GradeAnalyticsView.vue) | 未检出中文，待验收 | 0 | 0 |
| [GradesView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/GradesView.vue) | 模板未检出，脚本待核对 | 0 | 3 |
| [GraduationAuditsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/GraduationAuditsView.vue) | 模板未检出，脚本待核对 | 0 | 1 |
| [GraduationClearanceView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/GraduationClearanceView.vue) | 模板未检出，脚本待核对 | 0 | 6 |
| [LoginView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/LoginView.vue) | 未检出中文，待验收 | 0 | 0 |
| [MakeupExamsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/MakeupExamsView.vue) | 未检出中文，待验收 | 0 | 0 |
| [NotificationCenterView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/NotificationCenterView.vue) | 未检出中文，待验收 | 0 | 0 |
| [OfficialDocumentVerifyView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/OfficialDocumentVerifyView.vue) | 未检出中文，待验收 | 0 | 0 |
| [OfficialDocumentsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/OfficialDocumentsView.vue) | 未检出中文，待验收 | 0 | 0 |
| [OperationsConsoleView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/OperationsConsoleView.vue) | 未检出中文，待验收 | 0 | 0 |
| [OtherExamsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/OtherExamsView.vue) | 未检出中文，待验收 | 0 | 0 |
| [PersonnelView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/PersonnelView.vue) | 模板未检出，脚本待核对 | 0 | 4 |
| [PhysicalFitnessView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/PhysicalFitnessView.vue) | 未检出中文，待验收 | 0 | 0 |
| [PluginsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/PluginsView.vue) | 未检出中文，待验收 | 0 | 0 |
| [SchedulesView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/SchedulesView.vue) | 模板未检出，脚本待核对 | 0 | 3 |
| [SsoBindView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/SsoBindView.vue) | 未检出中文，待验收 | 0 | 0 |
| [SsoCallbackView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/SsoCallbackView.vue) | 未检出中文，待验收 | 0 | 0 |
| [StatisticsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/StatisticsView.vue) | 未检出中文，待验收 | 0 | 0 |
| [StudentAttendanceView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/StudentAttendanceView.vue) | 未检出中文，待验收 | 0 | 0 |
| [StudentCurriculumView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/StudentCurriculumView.vue) | 未检出中文，待验收 | 0 | 0 |
| [StudentDashboardView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/StudentDashboardView.vue) | 未检出中文，待验收 | 0 | 0 |
| [StudentProfileView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/StudentProfileView.vue) | 模板未检出，脚本待核对 | 0 | 3 |
| [StudentStatusChangesView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/StudentStatusChangesView.vue) | 未检出中文，待验收 | 0 | 0 |
| [TeacherAttendanceView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/TeacherAttendanceView.vue) | 未检出中文，待验收 | 0 | 0 |
| [TeacherDashboardView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/TeacherDashboardView.vue) | 未检出中文，待验收 | 0 | 0 |
| [TeacherRosterView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/TeacherRosterView.vue) | 未检出中文，待验收 | 0 | 0 |
| [TeachingMonitoringView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/TeachingMonitoringView.vue) | 模板未检出，脚本待核对 | 0 | 3 |
| [TeachingPreferencesView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/TeachingPreferencesView.vue) | 未检出中文，待验收 | 0 | 0 |
| [TeachingTasksView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/TeachingTasksView.vue) | 未检出中文，待验收 | 0 | 0 |
| [TimetableView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/TimetableView.vue) | 未检出中文，待验收 | 0 | 0 |
| [TuitionView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/TuitionView.vue) | 未检出中文，待验收 | 0 | 0 |
| [UsersView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/UsersView.vue) | 未检出中文，待验收 | 0 | 0 |
| [VenueDisplayView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/VenueDisplayView.vue) | 未检出中文，待验收 | 0 | 0 |
| [VenueDisplaysView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/VenueDisplaysView.vue) | 未检出中文，待验收 | 0 | 0 |
| [WarningsView.vue](https://git.biss.click/biss/Academic-Affairs-System/src/branch/master/web/src/views/WarningsView.vue) | 模板未检出，脚本待核对 | 0 | 4 |
