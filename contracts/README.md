# Info Consumer Contract Locks

## 调用方的锁（供给，SDD 0045、0047）

| 文件 | 真源 | 说明 |
| --- | --- | --- |
| `knowbase-vocabulary-lock.json` | `knowbase-app/contracts/data-request/v1/vocabulary.json` | 需求、渠道、订阅用的词表副本（`app/domain/supply/vocabulary.py`）：细类与大类、定期报告、事项、版本形态，主体编号的几种写法（`subject_kinds`：证券代码、`org:` 机构编号）。按描述预匹配须查实际渠道和适用条件；并列检出 knowbase-app 时 `tests/test_knowbase_vocabulary_lock.py` 核锁与真源一致、副本与真源一致 |
| `knowbase-original-evidence-lock.json` | `knowbase-app/contracts/original-evidence/v1/origin.json` | 公开披露和采集来件同用 `X-SunMoon-Origin` 交接。保留原始发布标识、修订、类型位置和更正或另行发布的依据。按 KnowBase 已发布规则判定。缺证留待核，失联只按原号查。KnowBase 从维护源同步生成头部模型和锁。 |
| `knowbase-reading-orders-lock.json` | `knowbase-app/contracts/reading-orders/v1/orders.json` | 上传、公开披露和采集资料都按所有者、资料、版本、读法、规则和操作号领取一次。公开与采集先按交接号、受益人、需求项、版本和摘要查各项读法及所需事实，只有明确缺失且规则相符的读法才可申请。需求撤回时按原单撤回。丢回包只查原尝试，旧整版作业保留待核。由 KnowBase 的 `scripts/export_original_evidence.py` 生成契约、消费模型及锁。 |
| `knowbase-user-data-lock.json` | `knowbase-app/contracts/user-data/v2/user-data.schema.json` | 表格按 SourceRowsIn 交原样行和抽取诊断，保留折行位置、原单位依据和币种。映射与换算由 KnowBase 执行。公开引用只发 subject/ref，结构化 basis 留在需求记录及 collected 受益人契约中。公开与采集回执只确认收到的原件版本和摘要，采集回执另核受益人与需求项。公开引用回包逐次核记入数量。 |

原件交接附实际来源观测，区分核查时间和连续覆盖终点，按来源记录及其修订保留披露、生效和缺口。订阅轮交付时，按原通知号冻结本轮实交成员、原件交接和摘要。后台通过 `POST /api/internal/v2/user-data/supply-checks/rounds/{event}` 交回。回包未明只按同号 GET 查回并核对回执。缺成员或结果未明不能另发。参见[选版与轮次契约](../../knowbase-app/contracts/README.md#evidence-for-a-requested-edition)。

供给副本核对由独立定时任务通过同一份 `knowbase-reading-orders-lock.json` 调用 KnowBase 的 `/api/internal/v2/user-data/supply-checks`。按原处置、修订、操作号、交接号、受益人、来源版和摘要查已核交接。对应副本按本域期限独立留存或核实已清除，回执在首次交回前落库，失联只按操作号查。此入口不发起抓取、加工、提前删除或计费。详见[资料库契约](../../knowbase-app/contracts/README.md)。

供给作业和定时查回共用 KnowBase 的 `GET /api/internal/v2/user-data/processing/handoffs/{handoff}`。请求和返回见 [资料库契约](../../knowbase-app/contracts/README.md)。定时查回只更新原项，不能补购、派发或重发加工。应用与本人查询需求时读取 `receipt.materials[]` 下的资料、版本和分读法状态。单件也用同一清单。作业的内部操作号和摘要留在履行记录。网页按服务端的 `awaiting` 和 `retryable` 显示办理入口。

## 提供方的契约（knowfeed 是真源）

| 目录 | 说明 |
| --- | --- |
| `supply-status/v1/` | 需求状态推送 `knowfeed-supply-status/v1`（SDD 0045 第 2.5 节「需求状态只由 knowfeed 通知」）：需求项状态每变一次，knowfeed 经发件箱给提这张单的应用发一条，带这张单的汇总状态与每一项。由后端 `app/domain/supply/status_event.py` 的模型生成：在 `knowfeed-backend/app` 下 `python -m app.domain.supply.schema`；`tests/test_supply_status_db.py` 核文件与模型逐字一致。接收端入口 `POST /api/internal/v1/knowfeed/demand-status`，knowfeed 以服务身份调，关系 `supply-status`，scope `<应用>:supply-status`（`contract-manifest.json` 写着）。knowbench、knowlab 的接收端与它们的锁均已做 |
| `supply-prematch/v1/` | 预切合 `knowfeed-supply-prematch/v1`（SDD 0045 第四节）：确认之前，应用问这几项（描述或网址）这类能取 / 取不到 / 网站待审 / 不满足给的条件、候选渠道与许可档、按队列与限速估的预计时间（秒）；只查来源目录与队列，不问渠道、不看 knowbase。入口 `POST /api/internal/v1/supply/prematch`，同需求接口的关系 `supply-demand`、scope `knowfeed:supply-demand`。应用把回答连同可接受的条件照存进 knowbase 确认的供给条件快照：`supply = {"conditions": {"min_license": "via_expert", "channels": []}, "prematch": <回答>}`，受理时 knowfeed 只核 `conditions`（许可档下限、只用哪几条渠道），候选渠道都不满足的需求项转「无法满足」附 `conditions_unmet`。请求、回答两份 schema 由后端 `app/domain/supply/prematch.py` 的模型生成（同上一条的命令），`tests/test_supply_schedule_db.py` 核文件与模型逐字一致 |

## 持有的锁：各版在用情况（SDD 0052 第三节，2026-11-06 第一次整理）

本仓每份契约只持一版，都在用，没有可退的。退役条件与顺序同 knowbench、knowlab 两仓 `contracts/README.md` 末尾的表。本仓作为提供方出 `supply-prematch/v2`（SDD 0051）时，同一笔提交里写 v1 的退役条件。

| 锁 | 提供方 | 契约 | 状态 |
| --- | --- | --- | --- |
| `knowbase-user-data-lock.json` | knowbase | `user-data/v2` | 在用 |
| `knowbase-vocabulary-lock.json` | knowbase | 描述词表 | 在用 |
