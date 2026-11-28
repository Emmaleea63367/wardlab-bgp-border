# 本地资料约定

时间使用整数秒。`seen` 是本地入口收到记录的时间。`when` 是消息由源设备观察到的时间。列表按收到顺序排列，同一秒内沿用列表顺序。`readings` 单项列在后面的记录属于单独来源，它们的顺序不代表其他来源已经知道这些变化。

实验使用保留文档 AS，AS 路径从近端到起源排列。`roa` 给出 IPv4 前缀、最大掩码、起源以及有效范围。每份有效 ROA 提供肯定授权。`suspension` 是现场安全方下发的独立禁止范围，可以比一份仍在时限内的合法 ROA 更窄。`relationship` 的 `customers` 表示允许向指定提供商外传的客户 AS 范围。`prefixes` 中的子段和聚合来自运营登记，聚合有它独立的转发范围。`internal_links` 列出两端都能回报的内部链路，`instances` 中的 `up` 是与本地业务实例直接相连的地址范围。
`neighbor` 的角色有 `customer`、`provider` 和 `partner`，只在指定本端和邻接上成立。`classes` 的路径用途同样分方向。`rib` 事件区分入、选中和已宣告，给出 `session`、`revision`、`prefix`、`path`、`next` 与 `view`。`change` 记录现网设备的应用次序、哪些动作在一次更改中同时生效以及受它牵动的邻接。状态包括 `received`、`partial` 与 `applied`。`proposal` 给出业务允许的备路和范围。
场景中的 `readings` 表示出发时的独立设备代次数据。模拟设备对按本机能力提交的 `filter`、`route`、`withdraw` 命令回执，附各自的 `device`、`session`、`revision` 和 `prefix`。

通过 `python3 -m lab.feed --peer` 与资料中的本地设备交互。每行输入一项 JSON。读取用 `{"op":"read","name":"设备编号"}`，返回初始实效读数。提交用 `op: "submit"`，并带 `name`、独立 `reference` 和所交换的 `document`。同一设备请求号不能变更内容。返回的 `receipt: "received"` 是设备收件事实，现场是否执行由后续现场记录给出。演练读取器不替现场做决策。
