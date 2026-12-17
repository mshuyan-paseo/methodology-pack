# Changelog

All notable changes to `methodology-pack` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.15] - 2026-12-18

### Changed
- 在 methodology-verification 技能中新增多运行态与非对称校验门禁核查项，防范仅凭单端状态回读放行导致消费端加载失败。
- 在 methodology-diagnosis 技能中新增跨层日志与横向并发关联排查项，防范仅凭上层局部报错误判全局运行时故障。
- 保持 CORE.md 稳定不变，将单次调度串行阻塞与决策表达晦涩问题纳入孵化池观察，并对重复调用空转与非对称门禁缺口提出确定性固化建议。
## [1.1.14] - 2026-12-17

### Changed
- 微调 CORE.md 中 P-SAFE-01：将环境变更、常驻任务与受阻降级纳入显式授权边界，禁止擅改环境、私建监控与越规降级。
- 更新 methodology-verification：补充正式发版洁净全量构建、自动生成注册清单完整性与真实启动冒烟核验。
- 更新 methodology-collaboration：补充宿主环境变更/后台常驻任务/受阻降级授权边界，并扩展进程清理防命令行子串自匹配与排除当前进程号要求。
- 更新 methodology-diagnosis：补充共享运行时卸载前反向引用扫描及结构化配置改写前备份与契约必填项校验。
- 新增 4 条确定性加固建议，针对洁净构建发版门禁、确定性报错/远端断连熔断、长工具链语言合规校验与越界环境变更预检提供自动化机制。
## [1.1.13] - 2026-12-16

### Changed
- 微调 CORE.md 中 P-VERF-01：明确禁止以进程存活、规则命中等中间运行态信号冒充用户可达终态验收。
- 更新 methodology-diagnosis：补充禁止将“待确认/推断”文档注释直接升格为写操作事实依据，以及隔离运行时须内部实测网络出口与域名解析。
- 更新 methodology-architecture：补充派发前核对新需求指令与既有唯一状态机登记路径兼容性的要求。
- 更新 methodology-verification 与 methodology-collaboration：细化过程性中间信号与可达终态核验边界，以及长耗时异步派单超时、非自匹配等待与只读探测活跃流程规范。
## [1.1.12] - 2026-12-15

### Changed
- 在 methodology-collaboration 手册补充“共享多环境实例写操作显式白名单”与“目标上下文选址优先级及拒绝便利兜底”两项通用操作细则，并同步更新退出自检清单。
- 保持 CORE.md 稳定不变，继续观察 1.1.11 规则成效，并对高频复发的终态验证、确定性拦截重试与共享资源边界提出确定性门禁加固建议。
## [1.1.11] - 2026-12-14

### Changed
- 更新 `CORE.md`（`P-ARCH-03`、`P-COLL-02`）精简索引，并更新 `methodology-architecture` 与 `methodology-collaboration` 技能手册：
  - 补充跨端插件最低版本底线契约：取受支持各端最新稳定版最小值 `min(PC 最新版, 移动端最新版)`，并在底线版本 SDK/源码中核实全部所调公开 API 可用；
  - 补充运行中插单与需求变更合并覆写唯一任务台账规范：先消除旧假设再派单与收尾核对。
## [1.1.10] - 2026-12-13

### Changed
- 完成每周全局整合审计：核实核心宪章 13 条原则正交紧凑且在预算上限内，保持核心宪章不变，拒绝针对已吸收事故重复追加规则。
- 精炼并补盲 methodology-verification 技能手册：在确定性失败熔断条目中显式补充“二进制文件或不受支持的内容类型”场景，要求立即切换适配探查手段而非原样重试。
- 针对近 7 天评分卡持续触发加固裁决的高频失误与采集噪声，输出 6 项确定性工程加固建议（钩子、脚本、静态检查与 CI 门禁），推动重复失效防线由软约束下沉为确定性机制。
## [1.1.9] - 2026-12-13

### Changed
- 核心宪章 P-COLL-02（坚守用户显式约束与交互约定）结束观察期正式转正（probation → active），保持原则卡片不变、不新增原则。
- 重构精简 methodology-diagnosis 手册：补充“已有反证优先控制变量证伪后再定因与提问”的诊断纪律，合并冗余表述。
- 重构精简 methodology-architecture 手册：补充“首轮全量调用入口盘点与复审阻断/观察项分流守门”规范，压缩并理顺契约与生命周期条款。
- 重构精简 methodology-verification 手册：合并拆解多段过长条款，并在收尾与如实汇报核对单中新增“精确核验目标终态谓词（禁止以中间态冒充清理/归档终态）”。
- 针对近 7 天评分卡持续处于 harden 裁决的 6 类反复失误，提出钩子、静态校验、收尾核对脚本与发布流水线门禁等确定性硬化方案。
## [1.1.8] - 2026-12-12

### Changed
- 更新 methodology-verification 手册：补充发版前基线提交与依赖差异盘点、真实安装隔离边界构建、核心业务冒烟与界面目标视口渲染核验，以及同功能区跨轮次反复缺陷的止损重设计与发版前对抗式差异评审要求。
- 更新 methodology-collaboration 手册：明确只读采集生产配置与日志必须实行默认拒绝及键名白名单前置放行，并在防并发双跑规范中补充异步唤醒/续派后的生效观察窗口。
- 更新 methodology-architecture 手册：细化测试替身导出面与注册时序保真要求，以及并发共享单飞取消归属、单次结算、订阅生命周期、失败退避与探测操作破坏性副作用的前置契约核验。
- 更新 methodology-diagnosis 手册：与协作手册对齐，在跨节点控制面交叉核验中补充异步唤醒/续派后的观察窗口要求，保持跨入口一致。
## [1.1.7] - 2026-12-11

### Changed
- 更新 methodology-verification 手册：在集中修复与止损熔断小节及退出清单中补充单文件修改前置规划批量落盘与高频无收敛碎改止损规范，并明晰与计划内正常多处迭代的边界。
- 保持 CORE.md 稳定不扩容，针对确定性工具重试、编辑后门禁核验、单文件碎改检测及遥测误报过滤提出 4 项确定性硬化机制建议。
## [1.1.6] - 2026-12-11

### Changed
- 更新 methodology-diagnosis 手册：在标准诊断步骤、常见反模式与退出标准中补充跨节点控制面缓存与目标执行端实时真源交叉核验、有状态常驻服务内存缓存与关闭回写生命周期核查，以及正式变更手册命令与动态配置路径的无副作用只读实证。
- 更新 methodology-collaboration 手册：在未知副作用保护条款中明确跨节点接管或新建替代任务前的目标执行端实时状态交叉核验要求，防止因控制面缓存滞后引发并发双跑与不可逆重复副作用。
- 保持 CORE.md 稳定并输出 3 项确定性工程加固建议（工具确定性报错熔断钩子、跨节点防双跑接管门禁、变更手册只读预检脚本）。
## [1.1.5] - 2026-12-10

### Changed
- 微调 CORE.md 中 P-HEAL-01 的触发、动作与自检措辞，将工具报错、确定性拦截与参数非法纳入即刻停手重查边界，防止盲目连续重试。
- 更新 methodology-architecture 手册，补充视图瞬态事件与持久化副作用解耦及服务端活跃运行态硬守卫规范。
- 更新 methodology-verification 手册，细化外部命令行契约实测、禁止宽泛错误子串吞咽非缺失故障、破坏性操作真机落盘复验，以及未知工具/参数缺失/未收窄检索超时的确定性熔断要求。
- 更新 methodology-collaboration 手册，补充共享工作树多代理并发写独占路径声明与宽范围版本控制回退禁令。
## [1.1.4] - 2026-12-10

### Changed
- 微调 CORE.md 中 P-DIAG-01 的触发、反模式与自检措辞，将第一手事实核查前置覆盖至方案推荐、派单审查、测试建模与结论撰写环节。
- 在 methodology-architecture 手册中补充“方案/派单前置契约核验”与“测试替身语义保真”规范，防止凭记忆约定持久化路径、误述宿主能力或虚构真实依赖不存在的竞态。
- 在 methodology-verification 手册中将确定性停手规则扩展至路径不存在与相同结构化失败载荷，并在如实汇报核对单中明确自动化体检工具覆盖口径声明与报告原文先行要求。
- 针对反复复现的确定性重试循环、上游无证据派单建模及体检/清理口径盲区，输出 3 项确定性钩子与脚本硬化建议；将其余 3 类单次常规事故收入候选孵化池观察。
## [1.1.3] - 2026-12-09

### Changed
- 在 methodology-diagnosis 技能手册的步骤 4、常见反模式与退出自检清单中补充“不变量全向量与兄弟模块对称排查”规范，防止安全与核心状态修复退化为单点封堵并遗漏平行通道或兄弟模块盲区。
- 在 methodology-verification 技能手册的止损熔断小节与退出自检清单中补充“确定性策略与权限拦截立即停手”规则，遏制工具被前置门禁拒绝后的连续盲目重试。
- 针对未验证完成声明、高频碎片编辑震荡与策略拦截重试三类反复出现的高频信号，提出确定性钩子加固建议替代继续追加核心宪章文字。
## [1.1.2] - 2026-12-09

### Changed
- 在 methodology-diagnosis 技能手册的“采集第一手当前事实”、常见反模式与退出自检清单中补充全载体配置核查规则：在用户显式提及某项规则或准备做出“配置/规则不存在”的阴性判定前，须同步检索静态文件与工具链暴露的动态配置/策略源，定位权威规则前不得按默认习惯越位执行高副作用操作。
## [1.1.1] - 2026-12-07

### Changed
- 在 methodology-verification 技能手册的“如实汇报核对单”与退出自检清单中补充多节点/多环境现状盘点规则：禁止把早期计划文档或历史结论当作当前实时状态，全称断言前须逐目标只读核查或显式标注未核实范围。
- 保留 CORE.md v1.1.0 现有 13 条原则不变，继续观察 P-COLL-02 与 P-GOAL-01 在更大样本下的表现。
- 针对评分卡中反复失效的 3 类高频失误（过期证明/未核实状态断言、无证据臆测补丁、无进展盲目重试）提出确定性脚本与钩子硬化建议。
## [1.1.0] - 2026-12-06

### Changed
- 新增常驻核心原则 P-COLL-02（坚守用户显式约束与交互约定），防止长工具链、上下文恢复或用户纠偏后输出语言与交互边界漂移。
- 全局整合重构四份 methodology-* 技能手册：消除逐日追加造成的结构割裂，将退出标准统一收口至文末并合并重复条目。
- 在 methodology-architecture 中补充既有验证命令复用与任务派发生命周期副作用预检；在 methodology-verification 中补充测试夹具非空过有效性核验；在 methodology-collaboration 中补充业务领域化配置组织、自动化先备份再恢复策略及延期项双向落盘规范。
- 针对连续触发 harden 裁决的诊断、验证、熔断、交互保真、测试沙箱守卫与续接误报过滤输出 6 项确定性工程加固建议。
## [1.0.4] - 2026-12-06

### Changed
- 在 methodology-diagnosis 中新增“底层运行环境全链路核查与判别式证伪实验”检查节，要求新增绕行特性前先排查系统级拦截层并确保实验能区分备选假设。
- 在 methodology-architecture 中新增“存量状态升级与多运行模式边界核查”检查节，要求修改增量游标或窗口语义时同步校验带故障存量升级、实时增量与历史补算的一致性。
- 将测试夹具空转与凭记忆重写门禁命令纳入孵化观察，并针对未验宣称、短窗高频试错与门禁复用输出 3 项确定性硬化建议。
## [1.0.3] - 2026-12-05

### Changed
- 在 methodology-collaboration 中新增“跨环境迁移全量清点与确定性比对”检查节，要求迁移切换前对全量配置键值与附属扩展目录树执行自动化逐项差异比对。
- 在 methodology-architecture 中新增“批量机械改动与多代理并发拆分评估”检查节，明确小体量同构改动优先确定性批量处理、满足净收益门槛再并发拆分的工程标准。
- 经第一手证据核验排除 P-COLL-01 覆写误报噪声，维持 CORE.md 全部 12 条核心原则稳定不变，并针对多会话反复出现的未验证完成声明提出确定性门禁钩子加固建议。
## [1.0.2] - 2026-12-05

### Changed
- 在 methodology-verification 技能中新增“更新验收、环境隔离与远端调用止损”防线，覆盖更新后运行态日志核验、全局环境模拟前的安全不变量预检与远端连续超时快速熔断。
- 在 methodology-collaboration 技能中新增“长会话与上下文恢复后的显式约束保真”清单，防止长工具链或压缩恢复后偏离用户显式交互约定。
- 针对反复复现的盲目重试、表层验收、语言漂移与高风险测试沙箱失效问题，提出 4 项确定性钩子/脚本/CI 加固建议。
## [1.0.1] - 2026-12-04

### Changed
- 在 methodology-diagnosis 技能中补充“真实宿主运行时与容器边界预检”操作清单，防止凭开发态假设盲目修补。
- 在 methodology-verification 技能中补充“静默吞错、跨版本兼容与契约运行时解析”核验步骤，消除局部通过替代整体就绪的假阳性验收。
- 针对评分卡中 P-DIAG-01 与 P-VERF-01 的 harden 裁决，提出打包运行态冒烟校验、内容绑定门禁钩子及静默异常静态检查三项确定性固化建议。
## [1.0.0] - 2026-12-01

### Added
- Initial de-businessed universal engineering methodology seed pack.
- Always-on core charter (`CORE.md`) containing 12 structured cognitive principles (`P-GOAL-01`, `P-DIAG-01`, `P-DIAG-02`, `P-ARCH-01`, `P-ARCH-02`, `P-ARCH-03`, `P-KNOW-01`, `P-VERF-01`, `P-VERF-02`, `P-HEAL-01`, `P-SAFE-01`, `P-COLL-01`).
- Four progressive-disclosure playbooks compatible with `AGENTS.md` and `SKILL.md` (`skills.sh`) open standards:
  - `skills/methodology-diagnosis/SKILL.md`
  - `skills/methodology-architecture/SKILL.md`
  - `skills/methodology-verification/SKILL.md`
  - `skills/methodology-collaboration/SKILL.md`
- Machine-readable `manifest.json` tracking pack version, core budget limits, principle metadata, and skill catalog.
