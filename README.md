# youwang · 支付通道论文精读技能

跨设备维护、持续迭代的学术精读技能，核心入口为 [payment-channel-paper-reader](skills/payment-channel-paper-reader/SKILL.md)（最新版本见其 `metadata.version`），面向区块链双方／多方支付通道、状态通道、枢纽（PCH）与支付通道网络（PCN）论文。

## 核心能力与交付

按论文章节完整中文译读（保留英文术语、算法原名、原符号与作者原图），可全文精读也可限定单章、单算法或局部交互（无附录交付两份，取得完整附录时增设第三份《附录精读》互链）：

- **`<论文简称>_全文精读.md`**：聚焦论文正文，摘要／引言／实验／结论完整译读，技术章开头配参数、原式与算法调用入口；多步算法拆框转排并逐行代入验算；理想功能与具体协议采用「原图 → 纯原参数交互图 → 论文式解释表」三联配套；结论与思考后设「完整交易算法推演」（以正文协议为主，含每阶段汇总表＋逐项核心签名表＋可独立复算推演）；篇末集中完整书目与 CCF 档次索引。
- **`<论文简称>_前因后果.md`**：沿同一真实场景串清需求、旧方案断点、本文改动与成立条件；另设「完整交易交互」，以正文协议为主线用 Accio 分栏 + BlindHub 29 深度绘制每阶段黑白交互图（含正常闭环与全部异常分支），正文均省去文献引用序号。
- **`<论文简称>_附录精读.md`**（取得完整附录／补充材料时增设）：完整逐节覆盖附录全部内容（符号、验证算法、安全模型、合约／理想功能、完整 Simulator 证明、复杂度与讨论）；**能用交互图就用交互图 + 论文式步骤解释表替代大段英文伪代码／功能／Simulator 原框截图**（按函数／阶段拆图，不贴英文框刷屏），并独立给出**附录版完整交易交互图与逐步推演**。
- **审核与私有归档**：交付成稿后在聊天内嵌代表性系统模型图与交互图请用户审核；确认后按五类文件（`index.md`、精读成稿、原文 PDF、仅系统模型图、仅交互图）归档至本机 `library/` 并同步独立私有仓库 [payment-channel-paper-library](https://github.com/youwang2004/payment-channel-paper-library)。

## 参考模块速查

- [译读、背景、实验与篇末推演](skills/payment-channel-paper-reader/references/reading-and-narrative.md)
- [算法框、数学推导、共识与签名状态](skills/payment-channel-paper-reader/references/algorithms-and-math.md)
- [原图、论文式表格图与分阶段交互图](skills/payment-channel-paper-reader/references/diagrams-and-tables.md)
- [参考文献、跨论文思考与私有归档](skills/payment-channel-paper-reader/references/library-and-refs.md)
- [版本更新与跨设备同步](skills/payment-channel-paper-reader/references/maintenance-and-sync.md)

## 使用示例

全文精读：

~~~text
请用 $payment-channel-paper-reader 精读这篇论文，按章节完整译读。在《前因后果》画完整交易交互，在《全文精读》篇末给每阶段加汇总表并按同一步骤号完整推演；交付两份 Markdown 后提醒我审核成稿和入库图，确认后再归档。
~~~

局部交互／算法：

~~~text
请用 $payment-channel-paper-reader，只讲这部分协议交互：按实际阶段分栏出图，在各角色栏写本地计算、发送实参、接收验算与状态变化。
~~~

## 安装与跨设备同步

新电脑安装：

~~~text
请使用 $skill-installer 安装：
https://github.com/youwang2004/youwang/tree/main/skills/payment-channel-paper-reader
保留全部参考文件，安装到当前设备的个人 skills 目录并校验结构。
~~~

从主分支同步最新规则（保留本机 `library/`）：

~~~text
请从 https://github.com/youwang2004/youwang 的 main 分支同步
skills/payment-channel-paper-reader 到本机个人 skills 目录，先比对差异并保留本机 library/，校验后报告实际版本。
~~~

回写长期优化规则：

~~~text
请更新论文精读 skill：把本次确认的长期要求合并到 youwang2004/youwang 的 main 分支，更新 skills/payment-channel-paper-reader 与受影响的 README，同步本机并报告改动、版本、校验与 GitHub 推送结果。
~~~

> 公共仓库仅同步通用技能规则；论文原文、阅读笔记与个人图集仅存本机 `library/` 及独立私有仓库。其他设备与进行中的旧对话需另行同步或重开加载新版。
