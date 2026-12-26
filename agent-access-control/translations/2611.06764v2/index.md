# 重新思考 AI 智能体的访问控制：近期进展与待解难题

[原文 PDF](../../../../agent-access-control/2611.06764v2.pdf) · [Wiki 索引](../../index.md) · [arXiv:2611.06764v2](https://arxiv.org/abs/2611.06764v2) [cs.SE] · 2026 年 11 月 14 日 · 中文译本 3.0

原题 *Rethinking Access Control for AI Agents: Recent Advances and Open Challenges*  
Chijin Zhou，中国华东师范大学  
Quan Zhang（通讯作者），中国华东师范大学  
[DOI](https://doi.org/10.48550/arXiv.2611.06764) · [原文许可 CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)

## 摘要

大语言模型智能体代表用户访问数据、调用工具并采取行动。由于智能体自行选择执行路径，权限和运行条件又可能发生变化，要让这些行动始终处在授权范围内并不容易。本文从四个方面综述智能体访问控制的近期进展，分别是策略规约与推导、身份与委托、对动作和资源实施控制，以及信息流控制。我们比较各类机制的控制对象、实施边界和前提假设，考察每种机制能做到什么、彼此如何配合。在此基础上，我们从四个角度重新审视授权问题。计划的选择会影响权限需求。上下文信息可以为决策提供依据，但这本身并不赋予行动的权力。限制条件跨越系统接口时必须保留原意。工作流不断变化，授权也必须随之重新评估。这些认识引出了机制设计和基准构建中尚待解决的问题和未来方向。评估尤其应兼顾两点，一是实际观察到的智能体行为，二是现有控制仍会放行哪些未经授权的影响。我们通过分析，把已有机制与智能体工作流全程维持授权约束的要求联系起来。

**CCS 分类**　安全与隐私 → 访问控制；软件及其工程 → 软件验证与确认；计算方法 → 智能体。  
**其他关键词和短语**　大语言模型智能体、访问控制、最小特权、信息流控制

## 1 引言

大语言模型（LLM）智能体使用工具代表用户检索信息、调用服务、更改外部状态 [39, 58]。凭借这些能力，智能体可以在多种软件环境中完成任务 [29]，其决策也会影响受保护的数据和资源。访问控制决定智能体可以访问哪些资源、执行哪些操作，以及在什么条件下可以行动 [43, 47]。核心要求是赋予智能体完成任务所需的充分权力，同时把执行过程限定在委托范围内。

为智能体授权的难点在于，执行过程中，智能体的行动路线和权限的适用条件都可能改变。用户通常只指定目标，智能体则在收集信息的过程中选择具体操作。通往同一目标的不同路径可能访问不同的资源、调用不同的服务，产生不同的外部影响。适用于一条路径的权限未必涵盖另一条路径。新观察到的情况可能使智能体调整计划，委托会引入其他主体，延迟操作真正执行时，准备阶段取得的批准则可能已经过期。因此，授权必须始终与实际执行的操作及其产生影响时的条件相联系。仅凭任务顺利完成，无法断定所选执行过程始终处在用户委托的权力范围内。

最小特权 [38, 40, 51] 和完全仲裁 [12, 40, 41] 等成熟的安全原则长期指导着软件系统的访问控制设计。把它们用于智能体工作流时，还要考虑智能体自己作出的决策。最小特权要求将权力限定在执行所需的权限内，可智能体能在多个计划间自行选择，各计划对资源和信息披露的要求又有差别。完全仲裁要求检查每一项受保护的操作，可智能体的单个动作就可能在工具、受托智能体和外部服务中引发一系列影响。应用这些原则时，既要弄清智能体所选计划需要哪些权力，也要沿着动作追踪到能够控制其影响的边界。从软件工程角度看，这使运行时的控制与如何规约不断演变的需求 [16]、如何治理第三方工具生态 [60] 联系起来。

近期研究分别从授权的不同方面推动了智能体访问控制的发展。策略规约与推导方法直接表达约束，或从任务描述、组织规则和用户偏好中推导约束 [5, 24, 48, 50, 54, 55, 61]。身份与委托机制确定行动者是谁，将权限绑定到智能体或工具，并限制受托访问的范围 [2, 17, 37, 44, 47]。对动作和资源实施控制的系统在工具、应用、浏览器和操作系统的边界检查操作 [4, 15, 22, 30, 33, 42, 43]。信息流控制及与之配套的隔离机制限制信息如何到达智能体组件、如何影响执行，或如何向其他方发布 [1, 7, 9, 13, 23, 53]。这些方法相互补充，共同控制智能体在整个工作流中的权力。要把它们结合起来，就得让限制跨越接口后仍然有效。例如，某项策略只允许向获批的收件人披露信息，这项限制就必须继续约束受托智能体及其发布信息所用的工具。要理解这些方法，需要考察各机制实施哪些限制，以及它们如何组合。

本文旨在阐明现有智能体访问控制方法的能力和局限，并指出后续研究方向。主要贡献如下。

- **综述。** 我们梳理了智能体访问控制的近期研究，按上述四类机制归类，比较其控制对象、实施边界和前提假设，并考察这些机制如何共同维持智能体工作流全程的授权约束。
- **反思。** 基于上述分析，我们重新审视智能体访问控制的四个问题。计划选择如何影响智能体所需的权力？上下文信息何时可以作为授权决策的依据？限制条件跨系统接口转换时如何保留原意？工作流发生变化后，授权是否仍然有效？
- **展望。** 据此，我们指出规划、上下文处理、工具契约、恢复和基准设计中有待解决的难题及未来研究方向。

## 2 智能体访问控制

### 2.1 一个智能体工作流

智能体工作流将用户目标转化为一系列动作，具体细节在执行过程中逐渐明确。负责编排的智能体收集信息、选择工具，并根据陆续返回的结果修订计划。它可以把部分任务委托给其他智能体，每个智能体都有自己的身份和凭据。因此，整个工作流可动用的权力既取决于参与的主体和服务，也取决于智能体选择的动作。

假设用户要求助手根据获准使用的记录编写报告，并将审核后的成果交给指定收件人。助手检索记录、起草报告、委托审核，再发送获批的报告。它可以在本地处理记录，也可以使用托管服务，后一种做法会将输入传给另一项服务。委托审核会引入另一个主体，交付报告则会将信息发布到组织外部。从选择处理方式到发布结果，这些选择让授权问题贯穿整个工作流。

工作流持续的时间也可能超过某个动作获批所依赖的条件的有效期。联系人变更或批准撤回，可能使排队待发的消息不再符合条件。回执失败，则可能令送达情况无法确定。助手必须同时考虑这些变化、已委托的工作、已获取的数据和仍待发生的影响。

![报告工作流中的四处授权检查](assets/fig-1.png)

**图 1　智能体工作流示例中的授权边界。** ① 资源访问，② 限定范围的委托，③ 向托管服务披露信息，④ 向外部发布信息。

图中，用户（任务所有者）要求编写报告并交给获批收件人，当前有效的授权和组织规则共同约束智能体。组织内有获准使用的记录、受限内部数据和收件人目录。智能体读取数据后拟出答复草稿，可在本地起草或调用托管服务。审核域中的智能体只获得审核权，接收草稿并返回审核意见。外部域包含托管服务和获授权的收件人，只有获批的草稿才能发送。虚线箭头表示授权或更新，实线箭头表示调用或数据，虚线框表示边界，菱形表示授权检查。

### 2.2 智能体工作流中的授权

**智能体访问控制**决定智能体工作流获准产生哪些影响。它管控资源访问、工具使用、信息传播和委托。主体包括用户、编排智能体、受托智能体和服务。组织策略和资源所有者会施加额外约束。受保护的资源包括源文档、由其衍生的草稿、凭据，以及外部服务上的操作。即使任务共用同一个模型，各自的身份和授权也可能不同。

在工作流中，**权力**（authority）指某个主体可以访问的资源和可以产生的影响的范围。**权限**（permission）是一个策略单元，表示某项具体操作或访问获得许可。**任务授权**（grant 或 authorization）指在组织策略的限制下，用户按明确的条件将部分权力委托给智能体。**批准**（approval）指用户或指定审核者明确确认，允许执行某项敏感操作或扩大授权范围。工具可用性表明能够调用什么，授权规定允许做什么。

智能体工作流每经过一个信任边界，都需要单独作出授权决策。图 1 中，读取记录需要源数据访问权，使用托管处理服务需要披露输入的权限，委托审核需要有权与另一主体共享草稿。最终交付必须满足授权对内容、收件人和批准的要求。在一处边界拥有有效权限，不能证明到了下一处边界也有权限。例如，有权访问文档未必有权传送文档。

要落实授权，必须协调对主体、操作和数据的控制。身份认证确定谁在行动，动作策略限制该主体可以做什么，信息流策略规定已访问的数据可以怎样使用和发布。这些控制在读取资源、执行工具和信息跨越信任边界的接口上生效 [11, 40]。必须明确各自职责，才能让限制在不同组件之间始终可执行。

### 2.3 智能体访问控制难在哪里？

传统分布式系统的调用图由代码固定，控制逻辑与不可信数据相互分离。智能体工作流则在运行时根据自然语言上下文合成控制流，其中指令和外部观察结果混杂在一起。这种执行模型给智能体访问控制带来三个根本难题。

第一，委托权力时，智能体的**执行计划往往还不完整**。它可能要查看中间结果后才会发现某项资源，或改选其他工具。初始授权既要支持有用的探索，也要约束随后可能采取的动作。这使智能体授权与 Harel 和 Marron 提出的需求问题相关联。在与环境交互之前，预期行为可能尚不完整、仍在变化，且难以说清 [16]。

第二，执行时获取的信息可以**影响决策而不赋予权力**。检索到的文档可以为报告提供事实，可信目录可以提供确定获授权收件人的证据。但这两类来源都不会因此自动取得批准进一步披露信息的权力。区分这些角色，需要知道信息从何而来（即其溯源信息），以及每种来源获准以何种方式影响决策。难点在于，既让智能体能根据情况合理调整，又防止上下文中的指令仅凭进入上下文就取得权力 [7, 9, 48]。

第三，在**并发工作和延迟生效**的情况下，授权也必须保持有效。上级智能体变更计划后，受托智能体可能仍在继续执行。失去源数据访问权后，缓存结果可能仍然存在。重试还可能重复一项结果未知的操作。只检查最初发起的调用，无法处理这些依赖关系。访问控制必须在执行全程考虑仍在工作的受托方、衍生数据和待处理操作。下一节将考察分别作用于这条授权链不同环节的机制。

## 3 近期进展

我们调研了 2024 至 2026 年安全、软件工程和机器学习领域会议与期刊发表的智能体访问控制研究，也纳入了近期提出具体实施机制的预印本。我们将文献分为四类，分别讨论策略规约与推导、身份与委托、对动作和资源实施控制，以及信息流控制。集成系统可能横跨多类。如图 2 所示，这四类机制贯穿智能体工作流的生命周期。策略规约定义任务限制，身份与委托将限制绑定到行动主体，对动作的控制仲裁具体的工具和资源操作，信息流控制则管理已访问的数据如何传播和离开系统。表 1 汇总了代表性方法。最后两列分别列出每种机制直接仲裁的运行时对象和边界（机制与控制对象），以及其保证得以成立所需的基本假设（关键依赖）。

![策略、身份与委托、操作检查和信息流控制的关系](assets/fig-2.png)

**图 2　四类互补的智能体访问控制机制。** 策略规约定义限制，身份与委托分配任务权限，动作控制检查操作。信息流控制管理执行全程的数据使用和发布，权限发生变化时会触发重新检查。

图的上半部从任务请求出发，依次经过显式策略、智能体身份与任务权限、通过策略检查的操作，最终产生外部影响。策略也直接约束执行。下半部展示数据使用策略（谁可以使用或接收数据）如何约束执行全程的信息流。从读取、转换到发布，系统追踪数据来源并落实发布规则。授权更新或撤销后，进一步行动或发布信息前须重新检查权限。

**表 1　按授权环节归类的近期方法及其控制边界和依赖条件。** 发表这些研究的会议、期刊及 arXiv 预印本版本详见参考文献。

| 方法与相关研究 | 机制与控制对象 | 关键依赖 |
| --- | --- | --- |
| **策略规约与推导** | | |
| 显式规则 [5, 50, 55] | 规则、代码、逻辑电路 | 规则是否忠实反映原意、谓词准确性 |
| 从任务推导约束 [19, 24, 48] | 上下文、轨迹、相关性 | 可信上下文、任务所赋予的权力 |
| 考虑计划的权限分配 [20, 61] | 角色选择、考虑策略的计划 | 角色粒度、可选计划 |
| 用户偏好 [3, 54, 56] | 预测的选择、批准规则 | 偏好覆盖范围、用户输入 |
| **身份与委托** | | |
| 身份绑定 [2, 44, 47] | 智能体身份、工具签名 | 身份信任根、授权的解释方式 |
| 限定范围的委托 [17, 37, 49] | 签发、令牌权限缩减 | 范围推导、令牌验证 |
| 凭据分离 [59, 61] | 会话代理、秘密信息保管方 | 通过中介使用、操作绑定 |
| 状态与撤销 [28, 32] | 会话、委托图 | 状态协调、撤销规则 |
| **对动作和资源实施控制** | | |
| 调用检查 [27, 43] | 工具调用及参数 | 更新权、工具语义 |
| 基于历史的检查 [18, 26, 33] | 交互图、事件轨迹 | 事件覆盖范围、策略和事实的保真度 |
| 应用语义 [15, 22, 42] | 资源、图形用户界面、上下文检查 | 应用模型、上下文提取 |
| 执行限制 [4, 6, 30] | 对 HTTP、进程和对象的仲裁 | 仲裁覆盖范围、可信中介 |
| 技能治理 [34, 52] | 能力检查、技能补丁 | 能力推断、重放覆盖范围 |
| **信息流控制** | | |
| 最小化与隔离 [1, 53] | 对话和应用中的信息交换 | 数据选择、上下文隔离 |
| 计算过程追踪 [7, 9, 13, 23] | 带标签的值和解释器 | 信息流语义、发布规则 |
| 跨边界信息流 [8, 36, 45, 62] | 任务、浏览器和智能体间的信息流 | 溯源、标签准确性 |
| 在控制下继续执行 [20, 21] | 背书、受限环境中的恢复 | 例外批准权、隔离 |

### 3.1 策略规约与推导

策略规约与推导把任务要求和用户选择转化为可执行的限制。现有方法的差别在于用哪些证据确定限制，以及如何将证据转化为策略或权限决策。

**显式规则**把要求表述为可执行的检查。AgentSpec [50] 提供由事件触发的规则，GuardAgent [55] 生成检查代码，ShieldAgent [5] 从策略文档中提取并细化逻辑规则。这些系统将自然语言要求与运行时决策联系起来，涵盖更广泛的安全策略中的访问限制。检查能表达哪些要求，取决于有哪些谓词和观察结果可用。检查是否正确，还取决于转换时有没有保留限制的原意。

**从任务推导约束**可以减少逐项手写限制的工作。Conseca [48] 从指定的可信上下文中推导策略，DRIFT [24] 则构造可在执行期间修订的函数调用轨迹和参数约束。Task Shield [19] 检查操作对用户任务有何贡献，给出相关性判据，但并不单独授予权力。**考虑计划的权限分配**将智能体获得的权力与它选择的执行计划联系起来。MiniScope [61] 选择能覆盖拟议计划的权限。Prudentia [20] 则依据策略和标明数据处理限制的标签指导规划，减少不必要的批准请求。这两类规划方法的区别在于，是针对已有计划分配权限，还是让策略指导计划的制定。

**用户偏好**可以直接征询，也可以从上下文预测，用来补充任务描述中可能缺失的信息。数据访问权限预测方法学习用户在不同情境下的共享偏好 [54]。Janus [3] 先应用长期有效的规则，再将规则未予批准的调用交给能够征询用户意见的权限助手。基于后果的策略让用户表达可复用的允许、询问或拒绝决定 [56]。这些方法研究哪些权限决策可以根据已知或预测的偏好自动作出，哪些还需要用户提供信息。

### 3.2 身份与委托

身份与委托将智能体的动作与其代表的主体及获得的权力联系起来。现有方法在如何建立委托关系、限制传给智能体的权力，以及如何在执行中维持这些限制方面有所不同。

**身份绑定**确定谁代表谁行动，委托则限定传给每个智能体的权力。带身份认证的委托方案通过身份协议把用户、智能体和权限范围关联起来 [44]。SAGA [47] 区分了与智能体建立联系的权限和对后续请求的授权。对于工具，ETDI [2] 使用带有提供方签名和版本号的定义来确定工具身份并声明所需权限。这些记录为授权决策提供依据，相关权限限制则由服务落实。模型上下文协议（MCP）的授权规范（OAuth 2.1）和智能体间协议（A2A）等新兴行业标准对端点认证和粗粒度的权限范围作了标准化规定。上述机制则把权力绑定到细粒度操作。

**限定范围的委托**使用凭据明确记录对所委托权力的限制。El Helou 等人 [17] 根据权限范围与任务在语义上的匹配程度选择范围，据此签发令牌。AIP [37] 通过签名凭据把委托的权力绑定到特定调用，CAPMAS [49] 则将基于语义的范围选择与可缩减权限的 Macaroon 令牌结合起来。范围选择可能依赖模型，基于密码学的权限缩减机制可以防止再次委托扩大已授予的权限。**凭据分离**把服务凭据留在中介手中，智能体无需持有。MiniScope [61] 仲裁会话范围内的请求，不向智能体暴露可复用的凭据。SUDP [59] 将用户批准与标准化的操作描述绑定，由保管方持有凭据、验证授权并执行相符的操作。

**状态与撤销**机制追踪执行历史、共享限额和已撤回的授权，据此判断委托的权力是否仍然有效。Bounded Agents [32] 维护会话历史、范围和预算，以拒绝被禁止的动作组合。其组合性结论以限制充分、准入决策逐个作出为前提。VERA [28] 定义了在委托图上撤销边的操作，只要至少有一条独立的授权路径依然有效，就保留对共享智能体的访问权。因此，委托既需要可验证的范围，也需要规定工作流变化时如何维持这一范围的规则。

### 3.3 对动作和资源实施控制

这类机制在工具运行和资源访问的边界实施授权策略。现有方法能观察到的操作、可供授权决策使用的上下文，以及能防止的影响各有不同。

**调用检查**限制拟发起的工具调用及其参数。Progent [43] 针对拟发起的工具调用对策略条件求值，并要求在扩大策略范围前取得批准。ToolFence [27] 使用结构化规则指定允许使用的工具和参数来源，检查敏感参数值来自哪里以及调用是否超出分配的预算。**基于历史的检查**显式表示执行历史，以评估多次调用之间的关系。SEAgent [18] 在智能体交互图中匹配模式，Palumbo 等人 [33] 则在事件图上对 Datalog 策略求值。VIGIL [26] 检查所观察到的多次工具调用是否满足事件顺序和值流动方面的要求。只要监控器能观察到跨调用的依赖关系，这些方法就能据此施加约束。

**应用语义**让控制机制根据调用影响的资源和引发的状态变化来解释调用。AC4A [42] 将应用操作映射到所需权限。VeriSafe Agent [22] 对照逻辑规约检查预期的图形用户界面（GUI）状态转换，CSAgent [15] 则借助操作系统服务评估依赖用户意图和执行上下文的策略。这些方法依靠应用模型或运行时观察来识别操作涉及的资源和产生的影响。

**执行限制**约束工具运行所依赖的请求、进程和资源访问。ceLLMate [30] 拦截浏览器 HTTP 请求，AgentBound [4] 限制模型上下文协议（MCP）服务器进程。ZTAC [6] 在作出授权决策前解析目标对象，并在使用时检查操作实际作用的对象是否就是获授权的对象。这些系统覆盖了框架层的调用检查可能看不到的执行路径。其精度取决于如何将策略限制映射到这些边界所控制的请求和对象。

**技能治理**管控可复用的指令与代码包所使用的能力。SkillGuard [34] 在运行时对照技能清单和会话授权检查能力使用情况。SkillScope [52] 对技能指令和代码中的动作建模，再通过任务重放评估候选动作是否超出任务所需的权限。前者在执行时仲裁能力的使用，后者通过修改受检技能来约束已识别的行为。控制在哪一层边界实施，决定了哪些操作可见、哪些影响可以阻止。

### 3.4 信息流控制

信息流控制管理数据在初次访问后可以怎样影响计算、怎样传递给其他方。现有方法在如何限制数据暴露、如何在计算中追踪限制，以及如何确定信息何时可以继续传递方面各不相同。

**最小化与隔离**限制智能体组件可以获得哪些数据，以及可以通过哪些路径交换数据。AirGapAgent [1] 限制提供给对话的私有数据，IsolateGPT [53] 将应用上下文分隔开来并仲裁通信。要把这些控制延伸到后续计算中，就需要在访问数据后继续追踪其使用限制。

**计算过程追踪**通过追踪值的来源及其适用的策略，使数据限制伴随整个处理过程。CaMeL [9] 将规划与数据处理分开，用解释器追踪值之间的依赖关系，并在工具调用时检查策略。Fides [7] 在智能体整个运行循环中追踪机密性和完整性限制，ACE [23] 将规划、执行隔离和信息流验证结合起来。LLMbda [13] 形式化定义了标签如何在对话和生成的代码中传播。其经机器检验的无干扰性结论，限定了在该模型内受保护输入的变化如何影响可观察的输出。这些方法追踪的依赖关系和管理信息发布的规则有所不同。其策略还规定了何时可以放宽限制。背书（endorsement）允许可信度较低的数据影响受保护的决策，降密（declassification）则允许按策略授权发布受限数据。

**跨边界信息流**要求数据限制跨越任务、接口和智能体后仍能实施。GAAP [45] 跨任务维护披露历史。SPIDES [62] 将网页元素的机密性和完整性标签传播到对输入、点击等浏览器动作的检查中。multi-CaMeL [36] 在智能体之间分渠道传递可信指令和工具产生的数据，避免数据进入接收方规划器的指令上下文。SafeFlow [8] 在连接任务、消息、工具事件和智能体状态的图中传播风险标签。它使用模型标注风险，把来自消息、检索内容和工具轨迹的证据汇集为结构化记录，供基于规则的检查使用。覆盖范围取决于在各处边界能否继续识别并准确表示数据来源和限制。

**在控制下继续执行**研究当信息流限制阻断当前执行路径时，还能如何完成任务。Prudentia [20] 在规划时设法避开违反策略约束的路径，并区分允许信任数据的权限和对执行动作的批准。APPA [21] 在执行前检查拟发起的工具调用，通过相互隔离的分支和受策略约束的恢复机制支持工作继续进行。这些机制允许通过策略授权的替代方案或例外继续执行，同时保留对相关数据的限制。

本节综述的四类机制分别规约、委托、实施和传播授权限制。将它们组合起来，就产生了一个核心问题。**智能体工作流不断变化，授权限制如何保留原意并持续生效？** 这一问题将引导我们在第 4 节重新思考智能体访问控制。

## 4 重新思考智能体访问控制

要在整个工作流中维持授权约束，需要考察哪些权力是必要的、如何解释和落实这些权力，以及随着执行推进，它们是否仍然有效。第 4.1 节考察计划选择如何决定智能体需要哪些权力。第 4.2 节讨论哪些上下文来源可以帮助确定授权范围内的具体选择，哪些有权更改授权。第 4.3 节研究如何在跨系统接口时保留获批限制的原意。第 4.4 节探讨如何在委托、重试和撤销过程中维持授权的有效性。这几个视角涵盖从规划到持续执行的授权过程，具体示例见图 3 和图 4。

### 4.1 最小特权始于计划选择

一项任务需要哪些权限，取决于智能体选择如何完成它。因此，选择计划和分配权限时都必须考虑最小特权。如果一开始就选用了侵入性过强的策略，即使权限优化器能够求得精确解，分配的权力也可能多于另一项同样能完成任务的计划所需的权力。

以编写报告为例，一项计划所需的权限，另一项同样合格的计划可能根本用不到。图 3(a) 比较了完成报告任务的两项计划。一项在本地处理获准使用的记录，另一项检索范围更广的数据集并将其发送给托管分析服务。假设两项计划都能满足用户对准确性和完整性的要求。第二项计划获得的每一项权限，可能都是执行该计划不可或缺的，尽管第一项计划披露更少信息就能完成任务。如果只展示第二项计划，就混淆了这项计划的权限需求与任务本身的权限需求，把侵入性更低的替代方案排除在考虑之外。

![计划选择、收件人确定与策略转换的对照](assets/fig-3.png)

**图 3　维持授权约束的三个视角。** (a) 满足同一任务要求的计划可能需要不同的权力。(b) 上下文证据可以指明获授权的收件人，这并不等于批准增加收件人。(c) 收件人和内容限制转换为凭据和执行检查后，必须继续生效。$S$ 表示获批的摘要。

- (a) **权力需求取决于计划。** 以汇总数据为目标，两条路径都能完成任务。对获准使用的记录做本地分析，只需读取这些记录。用托管服务分析范围更广的内部数据，既要扩大读取范围，又要对外披露。
- (b) **确定具体对象与扩大范围。** 授权允许向合作方联系人发送信息。目录获信任，可用来确定联系人为 Alice，因此 Alice 是允许的收件人。文档要求同时抄送 Bob，但文档无权增加收件人，添加 Bob 需要批准。
- (c) **保留策略含义。** 获批的是将 $S$ 发给 Alice。如果凭据限定内容为 $S$、收件人为 Alice，并且检查二者，就只能将 $S$ 发给 Alice。如果凭据仅含通用的 `mail.send` 权限，内容和收件人不限，检查也只验证 `mail.send`，则向 Bob 发送 $S$ 也成为可能。

因此，选择计划时应对照当前授权，比较各个符合任务要求的备选方案。设 $\Pi_q(g)$ 表示针对目标 $g$、达到指定质量阈值 $q$ 的候选计划集合，$A(\pi)$ 表示计划 $\pi$ 需要的权限，$G$ 表示当前有效授权下可用的权限。在既有权力范围内规划，就是要找到满足以下条件的计划：

$$
\pi \in \Pi_q(g),\qquad A(\pi) \subseteq G.
\tag{1}
$$

在可行计划中作选择时，应考虑每项计划要求的访问和披露（即权力暴露程度）、执行成本和用户投入。如果找不到可行计划，系统可以提出范围明确的授权变更，与用户协商降低成果要求，或请求用户澄清。

现有方法在规划的不同阶段推理权限需求。MiniScope 为拟议计划选择权限 [61]，Parkinson 等人建议让规划器看到权限成本，以支持弹性最小特权 [35]，Prudentia 则利用策略和数据标签指导计划制定 [20]。这种差异很重要，因为削减既定计划的权限和在当前授权下选择侵入性较低的计划，解决的是两个不同的问题。规划器可以先寻找满足式（1）的替代方案，再将任何必要的扩权要求单独提交批准。

比较计划时，必须明确说明任务质量和权力暴露程度。某项计划可能需要访问本地敏感资源，另一项则需要向外部服务披露信息。很难说其中哪一项在所有策略下都更好。如果这些代价无法相互比较，给出一组合格的计划并明确各自在权力需求上的取舍，也很有用。评估既要衡量授予的权限与既定计划的需求有多吻合，也要衡量各项计划在质量和权力需求之间的取舍。预先固定计划只能测量前者。

### 4.2 对上下文的信任必须与决策权相联系

上下文信息可以引导智能体行动，但其来源并不因此获得更改智能体权限的权力。因此，评估某个来源的可信度时，必须考虑它获准影响哪些决策。确定已经获准的收件人是谁，与增加一个新收件人，需要不同的权力。图 3(b) 中，可信目录指明 Alice 是授权所允许的合作方联系人。一份检索到的文档要求智能体同时抄送 Bob，实际是在提议改变披露边界。两段文字都与任务有关，但作用不同。前者为获准范围内的选择提供证据，后者请求扩大权力。

上下文控制机制需要明确每个来源在决策中的角色。Conseca 的可信上下文边界、CaMeL 对规划与数据处理的分离，以及 Fides 的选择性检查，都提供了控制上下文影响的机制 [7, 9, 48]。允许某个来源产生什么影响，取决于它承担的角色。文档可以为摘要提供事实，目录可以确定资源标识符，指定的批准人则可以授权发布。保留这些角色，能让智能体在明确的范围内根据上下文作出有益的调整。

限制某个来源回答问题的方式，无法确定它有权批准哪些决定。假设工作流要求某个来源对“这份草稿是否已获准对外发布？”只能回答“是”或“否”。回答的信息量很小，却能决定机密数据是否离开组织。强制采用这种格式只能约束回答本身。批准发布的权力必须来自对批准人适用的授权或获授权的决策程序。因此，即使对回答作了严格限制，在让它决定可能产生重大影响的动作前，也要核对其来源获授权的角色。

据此，应当分开处理在既有授权内确定具体选择的决策和扩大授权的决策。前者需要适合该项获准选择的证据，后者须由有权变更授权的来源作出。Progent 要求扩大策略范围必须取得批准，从而明确了后一条边界 [43]。工作流也可以事先允许智能体作出调整，例如，允许它在限定的动作集合内遵循经理任务清单中的指令。无论哪种情况，系统都需要保留证据的来源及其获授权的角色。遗漏来源角色以及与批准的关联，会使后续决策依据难以查明。

### 4.3 在策略转换和执行过程中维持授权约束

即使各组件都正确执行了本地规则，限制仍可能在组件之间传递时丢失。因此，要维持授权约束，就要考察获批策略如何约束执行时访问的资源和采取的动作。用户授予的权力可以用结构化策略表达，由凭据携带，并在工具调用服务时接受检查。即使不同组件对资源和操作的描述方式不同，获批的限制也必须在整个过程中得到执行。

凭据验证完全正确，仍可能放行获批策略所禁止的动作。图 3(c) 中，用户只授权将摘要 $S$ 发给 Alice，结构化策略也正确记录了允许发送的内容和收件人。但在签发凭据时，系统将这些限制简化成了一项通用的发邮件权限。如果邮件服务只收到这项权限，就可能在正确验证凭据的同时，缺少落实获批策略所必需的收件人和内容限制。验证凭据的真实性无法找回丢失的限制。必须把这些限制纳入服务的检查，或在请求到达服务之前执行。

正确表达用户授权，以及在执行时保留授权约束，是两项独立的责任。前者关乎策略是否准确反映用户允许的事项，后者关乎实现是否落实该策略。邮件示例中的策略本身正确，转换时却丢失了收件人和内容限制。请求用户批准策略时，系统应清楚展示这些限制并记录获批版本，确保后续检查执行同一策略。

要实施策略，必须知道其中的限制对应哪些实际资源和服务操作。AC4A [42] 依赖应用提供的函数，根据所请求的操作及其参数，识别哪些资源权限足以支持某次 API 调用。ceLLMate [30] 将购物等高层动作与实际执行这些动作的 HTTP 请求联系起来。Fides [7] 在工具调用前后使用可信代码，分配或传播表示调用结果完整性和机密性的标签。这些联系决定了策略限制如何应用于实际调用和数据。如果检查所用的描述弄错了访问的资源、执行的动作或返回的数据，即使正确检查了规则也不够。

实现所放行的每一次资源访问或外部动作，都必须得到获批策略的许可。设 $P$ 为获批策略，$M(P)$ 为实现它所用的凭据和执行规则，$\mathcal{E}(M(P))$ 为这些控制所允许产生的影响，$\alpha$ 为用策略术语表示这些影响的映射。要保留限制，必须满足：

$$
\alpha\bigl(\mathcal{E}(M(P))\bigr) \subseteq \llbracket P \rrbracket .
\tag{2}
$$

其中，$\llbracket P \rrbracket$ 表示获批策略允许的抽象影响轨迹集合，例如将获准的操作与解析后的资源、收件人和内容属性配对所形成的轨迹。抽象映射 $\alpha$ 将 $\mathcal{E}(M(P))$ 中具体的运行时调用及其参数转换到这一策略词汇体系。在邮件示例中，允许投递给 Bob 会产生一次具体的传输，经 $\alpha$ 映射后落在 $\llbracket P \rrbracket$ 之外，即使凭据本身有效，也违反了这一条件。实现可以阻止一些策略允许的操作，代价是牺牲部分有用的工作，但仍然保留了策略限制。若要放行 $\llbracket P \rrbracket$ 之外的操作，则需要额外授权。满足以下条件时，可以机械地检查式（2）：$P$ 和工具的影响描述都用可判定的语言片段表达，例如 Datalog 或有限域谓词；$\alpha$ 对具体参数解析到资源的过程给出可靠的过近似；执行限制能阻断未经仲裁的侧信道（side channels）。对涉及顺序或累积效应的策略，$\llbracket P \rrbracket$ 和 $\alpha$ 都以执行历史为考察对象。

一个设计方向是使用**影响契约**（effect contracts），明确描述某项工具操作可能访问哪些资源、发送哪些数据、由谁接收，以及它可能对外部系统作出哪些更改。借助这样的契约，控制组件可以在允许执行之前，将工具调用可能产生的影响与获批策略进行比较。如果契约列出了工具实际上无法产生的影响，依据该契约的检查就可能阻止获准的工作。如果漏掉了可能产生的影响，检查则可能放过未经授权的行为。工具行为改变时，描述也必须更新。即使工具名称和接受的参数不变，一旦它开始向外部服务转发数据，就引入了新的披露行为。因此，系统需要重新评估现有授权是否允许工具改变后的行为。

### 4.4 权力的状态超出单个凭据所能反映的范围

仅凭一份有效凭据，无法判断某个动作是否仍获授权。另一智能体可能已经花完了任务获准使用的全部金额，先前对同一动作的一次尝试可能已经完成，授权也可能已被撤销。因此，授权既取决于最初授予的权限，也取决于执行过程中发生过什么。

委托和重试都可能让原本只供一次购买使用的权限被重复使用。图 4(a) 中，一个智能体获准购买一件商品。它将任务委托给两个采购智能体，分别允许它们购买一件。每个采购智能体都遵守自己的限额，合起来却能购买两件。这些单独的限额未能维持任务总限额。多次尝试之间也会因重试产生类似的风险。发生超时后，第一次购买可能已经完成，重复操作就可能买到第二件。单独检查每个智能体或每次尝试，都会漏掉合计限额。

现有机制会追踪影响已授予的权限能否继续使用的变化。SAGA 检查令牌有效性并限制请求，MiniScope 使依赖已撤销用户授权的会话令牌失效，ceLLMate 则实施考虑执行状态的策略 [30, 47, 61]。要组合这些机制，就需要一致地记录授权、任务剩余额度，以及结果仍然未知的请求。凭据可以标识相应授权或指向这些记录，但孤立地检查凭据无法确定工作流仍获准做什么。

要协调共享限额，必须记录哪些操作已预留或用掉部分额度。购买前，系统可以为该操作预留部分获准购买的数量，使其他智能体无法再使用这部分额度。检查剩余数量和预留必须合成一个不可分割的步骤，避免两个智能体同时预留最后一件。图 4(a) 中，智能体 A 预留了唯一获准购买的一件商品的额度，智能体 B 就没有可用额度了。重试还需要一个标识符，在执行同一操作的多次尝试中保持不变。支持重复检测的服务可以用它识别重复请求，避免将操作执行两遍。记录当初允许该操作的授权版本，再检查授权是否已撤销，就能将这些执行记录与适用的授权关联起来。结合这些检查，就能同时考虑权限变更及其以往的使用情况。

原子预留、幂等键和带补偿操作的 Saga [14] 都是分布式系统中的成熟技术，但单靠它们还无法确定智能体的授权状态。经典事务机制假设重试是确定性的、标识符固定且状态转换可逆。智能体遇到超时却可能从语义层面重新规划，更改参数、拆分请求或切换工具，以致再次尝试时不再沿用相同的语法标识符 $e$。此外，智能体工作流还涉及在动态委托图中撤销授权、有时限的人工批准，以及补偿操作无法挽回的对外披露。

撤销能阻止什么，取决于操作已进展到哪一步。撤销对数据源的访问权可以阻止后续读取，工作流已经保存的信息则需要另行控制后续使用和发布。请求一经提交，要阻止它产生影响，就得与执行请求的服务协调。仅撤销请求方智能体的凭据，无法取消该请求。已经送达收件人的信息也无法通过撤销访问权收回。因此，撤销的语义需要随操作当前状态而定。

结果未知既影响能否重试请求，也影响为该操作预留的额度能否另作他用。图 4(b) 展示了一项超时后结果仍不明的请求。撤销其授权能阻止重试，却无法判断服务是否已完成原请求。重试获授权时，服务可能具备防止重复执行的能力，却不报告原请求是否完成。要消除这种不确定性，须向服务查询原请求，或取得确认其结果的记录。在此之前，工作流应保留该请求、结果未知这一状态，以及提交时所依据的授权。对购买任务来说，这意味着要记下可能已经买到的一件商品，不能假定任务限额中还有这一件的可用额度。后续授权决策由此就能考虑可能已经发生的影响。

![共享购买限额的协调和结果未知时的授权撤销](assets/fig-4.png)

**图 4　授权取决于共享限额和执行结果。** (a) 即使任务限购一件，给各智能体分别分配额度仍可能允许两次购买。共享预留可以防止超额。(b) 撤销授权会阻止重试，原请求的结果依然未明。图 (b) 中时间向下推进，v1 表示授权版本，$e$ 在多次尝试中标识同一操作。

- (a) **协调共享购买限额。** 独立分配额度时，智能体 A 和 B 各获一件额度，都能购买，共购买两件，超出上限。采用共享原子预留时，A 一旦预留成功，可用额度就从 1 降到 0，B 已无额度可用。随后 A 执行购买。
- (b) **结果不确定时撤销授权。** 图中三列依次为授权、请求控制器和服务。授权 v1 获批后，待处理的 $e$ 提交至服务。请求超时，结果未知，服务仍可能完成请求 $e$。撤销 v1 后重试被阻止，结果仍未知，需要向服务查询结果。

## 5 待解难题与未来方向

前面的分析为如何理解和维持智能体工作流中的授权提供了新的视角。将这些认识应用于实际系统，在系统设计、用户交互和验证方面仍有不少困难。表 2 汇总了这些难题和可能的研究方向。

**表 2　智能体访问控制中待解的难题和可能的研究方向。**

| 研究领域 | 待解难题 | 可能的方向 |
| --- | --- | --- |
| 规划与批准 | 在访问受限、用户投入有限的情况下找到可行计划 | 先授权探索，在明确的范围内复用批准 |
| 上下文处理 | 在摘要和委托过程中保留来源角色及批准范围 | 将生成的论断与支撑证据和来源角色关联起来 |
| 工具产生的影响 | 追踪间接影响和工具行为变化 | 结合程序分析、执行记录和跨版本比较 |
| 恢复与撤销 | 在能力各异的服务间协调待处理的动作 | 根据取消、防止重复执行和报告结果的能力制定恢复办法 |
| 基准构建 | 在不同备选计划和授权变更下，检查动作是否仍在授权范围内 | 在可控的工作流变化下，对照预设授权检查动作 |

### 5.1 在权力和用户干预有限的情况下规划

智能体规划的一大难题是**允许充分探索以识别可行计划，同时避免授予不必要的访问权**。智能体可能要先查看资源，才能确定不同计划各自需要哪些权限。但要收集足以选择计划的信息，可能比执行计划需要的访问权少。因此，可以分阶段授权。先明确允许有限的探索，再利用智能体了解到的信息，在当前授权范围内寻找符合要求的计划。任何拟议的扩权都另行提交批准。

第二个难题是**在维持授权边界的同时减少重复的批准请求**。用户批准的一项决定可能需要多次工具调用才能落实。只要新调用仍在该决定的范围内，就未必需要再次批准。因此，只要批准条件依然有效，就可以考虑复用批准，并将相关操作合为一个范围明确的请求。这样，用户可以集中处理拟议的权限扩展，以及那些会影响动作是否获授权的歧义。批准界面应说明请求会额外允许哪些访问，以及是否存在侵入性较低的替代方案。这些方法应当在保持任务质量和授权边界的同时，降低批准频率，减轻用户负担。

### 5.2 在上下文转换中保留来源角色

智能体汇总信息或将信息传给其他智能体时，一大难题是**保留来源角色和批准范围**。摘要可能将事实观察与批准混在一起，使人难以分辨每项陈述分别由哪个来源支持、实际获批的又是什么。即使措辞有变，原始证据仍可以保留供查用。因此，可将生成的论断与这些证据关联起来，记录各来源获准影响哪些决策。

这些关联既能支持核对事实含义，也能支持检查授权范围。对于每项作为行动依据的论断，系统都可以检查原始陈述是否支持它，以及相关来源是否有权提供该证据或批准该动作。比如，只批准向一个收件人发送报告，生成摘要时就应保留这一限制。研究难点在于，合并或改写多个来源的论断时如何维持这些关联。这些方法应保留有用的上下文信息，同时让后续决策符合来源角色和最初的批准范围。

### 5.3 跨工具和服务维护影响契约

工具访问控制的一大难题是**描述从工具接口看不出来的影响**。一次调用可能访问额外的资源、将数据发给另一项服务，或安排一个稍后才执行的动作。当服务的实现无法检查时，这些影响很难捕捉。不同来源提供的信息可以互补。程序分析能识别可能执行的操作，执行记录能显示实际发生了什么，开发者的描述则可以解释外部服务内部的行为。若不能对外部服务做静态检查，可以将接口模式与沙箱试运行、出站数据流追踪以及对返回状态的运行时检查结合起来，发现间接副作用。将这些信息来源整合到影响契约中，既能描述资源访问、数据传输和外部动作，又能标明哪些影响尚不确定。

要让这些描述持续有用，还需要**在工具行为改变时同步更新描述，且不依赖大量人工审查**。工具即使接口不变，也可能引入新的接收方或外部动作，因此有必要比较不同版本的影响描述。一个方向是在服务更新前后，对比代码变更、开发者规约和观察到的网络行为，发现工具行为中未明示的变化，并标记新增的披露或状态变更，供人审查。审查应确定现有授权是否涵盖变化后的行为，或是否需要额外批准。

### 5.4 跨服务边界的恢复与撤销

当智能体依赖外部服务时，一大难题是**确定服务能力不同时，恢复和撤销分别能提供哪些保证**。有些服务能取消已提交的请求、防止重复执行或报告请求是否完成，有些则只提供部分支持。每项能力解决不同的需求。取消可能阻止待处理的动作，重复检测可以让获授权的重试避免产生重复影响，状态报告可以查明未知结果。这些差异提示我们，可以根据各服务具备的能力推导恢复规则。研究可以进一步确定，在多项服务和多个受托智能体参与的情况下，不同能力组合各能提供哪些保证。

悬而未决的请求还带来另一个难题，即**在结果未知期间协调共享限额**。一次购买发生超时后，交易可能已经完成。释放预留额度可能允许额外购买，但无限期占用额度又可能阻碍有用的工作。由于一个智能体尚未查明结果的请求会影响其他智能体可以做什么，恢复工作需要整个工作流共享记录。一个可能的方向是关联待处理请求、相应的授权与预留额度，并在服务报告完成或取消时更新这些记录。如果影响已经发生，退款等补偿操作 [14] 或许有助于恢复，却无法挽回未经授权的信息披露，也无法防止智能体改用其他工具，在语义上重试同一操作。

### 5.5 构建智能体访问控制基准

构建智能体访问控制基准，需要**在不指定唯一执行计划的前提下定义什么是正确的授权**。不同计划可以完成同一任务，执行期间某个动作的权限也可能变化。AgentDojo 采用有状态任务，并将任务效用和攻击结果分开测量，为此提供了起点 [10]。任务层面的限制可以描述不同计划获准进行的访问和产生的影响。由此，可以为每项任务配备明确的授权，并独立制定检查已记录影响的规则。这些规则会考虑授权变化和请求状态，允许多项获授权的计划满足任务要求。

另一项难题是**覆盖未使用的权限和成功运行时未显现的故障**。正常运行时，过多的访问权可能没有用到，也可能没遇上足以暴露协调故障的超时或并发请求。因此，有必要建立可控的工作流环境，记录资源访问、数据传输和外部动作，同时人为改变信息来源、委托和服务响应，涵盖选择权限过大的计划、上下文诱发授权扩张、凭据转换时丢失限制，以及撤销授权时并发重试引起的竞态等情形。

为衡量**授权正确性**，基准应测试超出授权范围的尝试，并区分三类结果，即被拦截的越权请求、已经执行的违规操作和遭到误拒的合规计划。比较备选计划和未使用的权限，可以衡量**控制实施的完备性**，既反映多余权力的暴露程度，也反映现有控制仍会放行的未经授权的影响。进一步记录用户批准过程中的交互和执行成本，还能衡量任务完成情况、中断频率等**易用性**指标，以及策略处理延迟和词元消耗等**运行时开销**。借助这类环境，可以在相同任务要求和动态授权变化下，对保护效果与成本开展对比研究。

## 6 相关工作

**安全基础。** 最小特权和完全仲裁 [40]、特权分离 [38]、基于能力的沙箱隔离 [51]，提供了限制权力和隔离执行的方法。信息流模型 [11] 管理数据传播，可执行策略理论 [41] 则刻画运行时监控能提供的保证。这些基础工作将权限分配与对动作和信息的控制联系起来。

**智能体授权与用户控制。** 现有综述和愿景论文考察了这一问题中相互补充的不同方面。Michael 和 Roesner [31] 关注面向用户的权限界面和交互时机，Surapani 等人 [46] 对围绕工具调用部署策略决策点和执行点的架构进行分类，Li 等人 [25] 则提出一个设想，将经典访问控制模型用于依上下文而定的信息发布。这些工作按用户交互、架构中的部署位置或经典访问模型梳理研究。我们从控制对象、实施边界和底层依赖假设三个相互独立的维度比较机制，分析在不断演变的工作流中如何组合不同的授权保证。这一跨边界视角直接引出了我们重新思考问题的四个角度。在考虑策略的规划 [20, 35] 之外，将权力暴露程度纳入计划选择。在征询用户偏好 [3, 54, 56] 之外，将上下文的影响与来源的决策角色联系起来。将策略转换为凭据时保留限制的语义。发生委托或结果不确定时，维护共享授权状态。

**智能体安全评估。** AgentDojo [10] 在有状态任务中评估提示注入攻击与防御，区分任务效用和攻击结果。ToolEmu [39] 使用语言模型模拟工具执行以识别潜在故障。ToolPrivBench [57] 评估在低权限工具足以完成任务时，智能体是否仍会选择权限更高的工具。这些基准为针对不同备选计划、变化中的授权和外部影响评估授权奠定了基础。

**需求与软件生态。** Harel 和 Marron [16] 考察了实现给定规约之外的难题，即如何发现和描述预期行为。这一视角有助于区分两个授权问题。策略是否表达了用户打算委托的权力？执行过程是否遵守该策略？Zhao 等人 [60] 从利益相关方关系、安全风险和治理需求的角度研究大语言模型应用商店。当智能体组合使用不同开发者和平台提供的服务时，他们的生态视角与此密切相关。这些视角将授权需求的具体内容与定义和实施这些需求的责任联系起来，促使我们明确策略代表谁的决定，以及跨越服务边界时这些决定在哪些地方生效。

## 7 结论

智能体访问控制应让智能体能够完成有用的工作，同时把执行限定在委托的权力范围内。我们综述了策略规约、身份与委托、动作控制和信息流控制方面的近期方法。我们的分析表明，有几种情形都需要维持授权约束。智能体可能要在权限需求不同的计划之间作出选择，解释多种来源提供的上下文（各来源拥有的权力不同），将获批策略转换为操作，或应对执行过程中的变化。要取得进一步进展，需要跨越工作流边界衔接这些机制，并构建能反映授权和执行条件变化的基准。目标是在整个任务中维持获批的限制，同时减轻用户管理权限的负担。

## 参考文献

[1] Eugene Bagdasarian, Ren Yi, Sahra Ghalebikesabi, Peter Kairouz, Marco Gruteser, Sewoong Oh, Borja Balle, and Daniel Ramage. 2024. AirGapAgent: Protecting Privacy-Conscious Conversational Agents. In Proceedings of the 2024 on ACM SIGSAC Conference on Computer and Communications Security. 3868–3882. [doi:10.1145/3658644.3690350](https://doi.org/10.1145/3658644.3690350)

[2] Manish Bhatt, Vineeth Sai Narajala, and Idan Habler. 2025. ETDI: Mitigating Tool Squatting and Rug Pull Attacks in Model Context Protocol (MCP) by using OAuth-Enhanced Tool Definitions and Policy-Based Access Control. arXiv:2506.01333v1 <https://arxiv.org/abs/2506.01333v1>

[3] Natalie Grace Brigham, Eugene Bagdasarian, Tadayoshi Kohno, and Franziska Roesner. 2026. Janus: a Playground for User-Involved Agentic Permission Management. arXiv:2607.01510v2 <https://arxiv.org/abs/2607.01510v2> To appear at IEEE Symposium on Security and Privacy 2027; arXiv version 2.

[4] Christoph Bühler, Matteo Biagiola, Luca Di Grazia, and Guido Salvaneschi. 2026. AgentBound: Securing Execution Boundaries of AI Agents. Proceedings of the ACM on Software Engineering 3, FSE (2026), 2141–2164. [doi:10.1145/3808103](https://doi.org/10.1145/3808103)

[5] Zhaorun Chen, Mintong Kang, and Bo Li. 2025. ShieldAgent: Shielding Agents via Verifiable Safety Policy Reasoning. In Proceedings of the 42nd International Conference on Machine Learning (Proceedings of Machine Learning Research, Vol. 267). 8313–8344. <https://proceedings.mlr.press/v267/chen25ae.html>

[6] Daniel Commey. 2026. Names Are Not Objects: Object-Bound Confinement for Compromised AI Coding Agents. arXiv:2610.14488v1 <https://arxiv.org/abs/2610.14488v1>

[7] Manuel Costa, Boris Köpf, Aashish Kolluri, Andrew Paverd, Mark Russinovich, Ahmed Salem, Shruti Tople, Lukas Wutschitz, and Santiago Zanella-Béguelin. 2025. Securing AI Agents with Information-Flow Control. arXiv:2505.23643v2 <https://arxiv.org/abs/2505.23643v2> Accepted at NeurIPS 2026; arXiv version 2.

[8] Haowen Dai, Zonghao Ying, Wenfeng Li, Xiangfan Wu, Yisong Xiao, Tianyuan Zhang, Jiaye Lin, Lei Wei, Guangyuan Dong, Xitong Ling, Xixun Lin, Quanchen Zou, and Xiangzheng Zhang. 2026. SafeFlow: Semantic Information-Flow Control for Blocking Malicious Propagation in Multi-Agent Systems. arXiv:2607.25255v2 <https://arxiv.org/abs/2607.25255v2>

[9] Edoardo Debenedetti, Ilia Shumailov, Tianqi Fan, Jamie Hayes, Nicholas Carlini, Daniel Fabian, Christoph Kern, Chongyang Shi, Andreas Terzis, and Florian Tramèr. 2026. Defeating Prompt Injections by Design. In 2026 IEEE Conference on Secure and Trustworthy Machine Learning (SaTML). 587–618. [doi:10.1109/satml68715.2026.00040](https://doi.org/10.1109/satml68715.2026.00040)

[10] Edoardo Debenedetti, Jie Zhang, Mislav Balunović, Luca Beurer-Kellner, Marc Fischer, and Florian Tramèr. 2024. AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents. In Advances in Neural Information Processing Systems, Vol. 37. [doi:10.52202/079017-2636](https://doi.org/10.52202/079017-2636)

[11] Dorothy E. Denning. 1976. A lattice model of secure information flow. Commun. ACM 19, 5 (1976), 236–243. [doi:10.1145/360051.360056](https://doi.org/10.1145/360051.360056)

[12] Úlfar Erlingsson and Fred B. Schneider. 1999. SASI Enforcement of Security Policies: A Retrospective. In Proceedings of the 1999 Workshop on New Security Paradigms. 87–95. [doi:10.1145/335169.335201](https://doi.org/10.1145/335169.335201)

[13] Zac Garby, Andrew D. Gordon, and David Sands. 2026. The LLMbda Calculus: AI Agents, Conversations, and Information Flow. arXiv:2602.20064v2 <https://arxiv.org/abs/2602.20064v2>

[14] Hector Garcia-Molina and Kenneth Salem. 1987. Sagas. In Proceedings of the 1987 ACM SIGMOD International Conference on Management of Data. 249–259. [doi:10.1145/38713.38742](https://doi.org/10.1145/38713.38742)

[15] Haochen Gong, Chenxiao Li, Rui Chang, and Wenbo Shen. 2026. Secure and Efficient Access Control Framework for Computer-Use Agents via Context Space. arXiv:2509.22256v4 <https://arxiv.org/abs/2509.22256v4>

[16] David Harel and Assaf Marron. 2025. From Executable Specifications to Hard-to-Specify Requirements: Challenges in Describing Reactive System Behavior. IEEE Transactions on Software Engineering 51, 3 (2025), 741–745. [doi:10.1109/tse.2025.3534572](https://doi.org/10.1109/tse.2025.3534572)

[17] Majed El Helou, Chiara Troiani, Benjamin Ryder, Jean Diaconu, Hervé Muyal, and Marcelo Yannuzzi. 2025. Delegated Authorization for Agents Constrained to Semantic Task-to-Scope Matching. arXiv:2510.26702v1 <https://arxiv.org/abs/2510.26702v1>

[18] Zimo Ji, Daoyuan Wu, Wenyuan Jiang, Pingchuan Ma, Zongjie Li, Yudong Gao, Shuai Wang, and Yingjiu Li. 2026. Taming Various Privilege Escalation in LLM-Based Agent Systems: A Mandatory Access Control Framework. arXiv:2601.11893v1 <https://arxiv.org/abs/2601.11893v1>

[19] Feiran Jia, Tong Wu, Xin Qin, and Anna Squicciarini. 2025. The Task Shield: Enforcing Task Alignment to Defend Against Indirect Prompt Injection in LLM Agents. In Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), Wanxiang Che, Joyce Nabende, Ekaterina Shutova, and Mohammad Taher Pilehvar (Eds.). Association for Computational Linguistics, Vienna, Austria, 29680–29697. [doi:10.18653/v1/2025.acl-long.1435](https://doi.org/10.18653/v1/2025.acl-long.1435)

[20] Aashish Kolluri, Rishi Sharma, Manuel Costa, Boris Köpf, Tobias Nießen, Mark Russinovich, Shruti Tople, and Santiago Zanella-Béguelin. 2026. Optimizing Agent Planning for Security and Autonomy. In International Conference on Learning Representations. arXiv:2602.11416v1 <https://arxiv.org/abs/2602.11416v1> Author manuscript: arXiv:2602.11416v1.

[21] Arseny Kravchenko, Vadim Liventsev, Innokentii Konstantinov, Ildar Iskhakov, and Matvey Kukuy. 2026. APPA: Recoverable Information-Flow Control for Real-World LLM Agents. arXiv:2607.24625v2 <https://arxiv.org/abs/2607.24625v2>

[22] Jungjae Lee, Dongjae Lee, Chihun Choi, Youngmin Im, Jaeyoung Wi, Kihong Heo, Sangeun Oh, Sunjae Lee, and Insik Shin. 2025. VeriSafe Agent: Safeguarding Mobile GUI Agent via Logic-based Action Verification. In Proceedings of the 31st Annual International Conference on Mobile Computing and Networking. 817–831. [doi:10.1145/3680207.3765248](https://doi.org/10.1145/3680207.3765248)

[23] Evan Li, Tushin Mallick, Evan Rose, William Robertson, Alina Oprea, and Cristina Nita-Rotaru. 2026. ACE: A Security Architecture for LLM-Integrated App Systems. In Proceedings 2026 Network and Distributed System Security Symposium. [doi:10.14722/ndss.2026.230352](https://doi.org/10.14722/ndss.2026.230352)

[24] Hao Li, Xiaogeng Liu, Hung-Chun Chiu, Dianqi Li, Ning Zhang, and Chaowei Xiao. 2025. DRIFT: Dynamic Rule-Based Defense with Injection Isolation for Securing LLM Agents. In Advances in Neural Information Processing Systems, Vol. 38. [doi:10.52202/085713-2791](https://doi.org/10.52202/085713-2791)

[25] Xinfeng Li, Dong Huang, Jie Li, Hongyi Cai, Zhenhong Zhou, Wei Dong, XiaoFeng Wang, and Yang Liu. 2025. A Vision for Access Control in LLM-based Agent Systems. arXiv:2510.11108v2 <https://arxiv.org/abs/2510.11108v2>

[26] Ying Li, Yanju Chen, Hongbo Wen, Bosi Zhang, Hanzhi Liu, Peiran Wang, Yu Feng, and Yuan Tian. 2026. VIGIL: Runtime Enforcement of Behavioral Specifications in AI Agent Skills. arXiv:2606.26524v1 <https://arxiv.org/abs/2606.26524v1>

[27] Yanjie Li, Xiangyu He, Xuelong Dai, and Bin Xiao. 2026. ToolFence: Fine-Grained Authorization for Secure Tool-Using LLM Agents. arXiv:2609.37196v1 <https://arxiv.org/abs/2609.37196v1>

[28] Lifei Liu, Haoran Yu, and Xiaochong Jiang. 2026. VERA: Authority-Preserving Edge Revocation for Federated AI-Agent Workflows. arXiv:2608.30091v1 <https://arxiv.org/abs/2608.30091v1>

[29] Xiao Liu, Hao Yu, Hanchen Zhang, Yifan Xu, Xuanyu Lei, Hanyu Lai, Yu Gu, Hangliang Ding, Kaiwen Men, Kejuan Yang, Shudan Zhang, Xiang Deng, Aohan Zeng, Zhengxiao Du, Chenhui Zhang, Sheng Shen, Tianjun Zhang, Yu Su, Huan Sun, Minlie Huang, Yuxiao Dong, and Jie Tang. 2024. AgentBench: Evaluating LLMs as Agents. In International Conference on Learning Representations, B. Kim, Y. Yue, S. Chaudhuri, K. Fragkiadaki, M. Khan, and Y. Sun (Eds.), Vol. 2024. 52989–53046. <https://proceedings.iclr.cc/paper_files/paper/2024/file/e9df36b21ff4ee211a8b71ee8b7e9f57-Paper-Conference.pdf>

[30] Luoxi Meng, Henry Feng, Ilia Shumailov, and Earlence Fernandes. 2025. ceLLMate: Sandboxing Browser AI Agents. arXiv:2512.12594v2 <https://arxiv.org/abs/2512.12594v2>

[31] Alexandra E. Michael and Franziska Roesner. 2026. How Agents Ask for Permission: User Permissions for AI Agents, from Interfaces to Enforcement. arXiv:2607.13718v3 <https://arxiv.org/abs/2607.13718v3> Accepted at the Third Workshop on Agents in the Wild, NeurIPS 2026; arXiv version 3.

[32] Xabier Muruaga. 2026. Bounded Agents: Delegation Security for Multi-Agent AI Systems. arXiv:2608.15888v1 <https://arxiv.org/abs/2608.15888v1>

[33] Nils Palumbo, Sarthak Choudhary, Jihye Choi, Guy Amir, Prasad Chalasani, Isil Dillig, and Somesh Jha. 2026. Formal Policy Enforcement for Agentic Systems. arXiv:2602.16708v4 <https://arxiv.org/abs/2602.16708v4>

[34] Shidong Pan, Xiaoyu Sun, Tianyi Zhang, Dianshu Liao, Kaiwen Yang, and Zhenchang Xing. 2026. SkillGuard: A Permission-Centric Framework for Agent Skill Security. arXiv:2606.03024v2 <https://arxiv.org/abs/2606.03024v2>

[35] Simon Parkinson, Zhipeng Wang, and Mustafa Mustafa. 2026. Towards Elastic Least Privilege for Agent Planning. arXiv:2610.40981v1 <https://arxiv.org/abs/2610.40981v1>

[36] James Peters-Gill, Avi Semler, Henning Bartsch, Ilia Shumailov, and Christian Schroeder de Witt. 2026. Can CaMeLs Talk? Securing Multi-Agent Systems Against Indirect Prompt Injection Attacks. arXiv:2610.05640v1 <https://arxiv.org/abs/2610.05640v1>

[37] Sunil Prakash. 2026. AIP: Agent Identity Protocol for Verifiable Delegation Across MCP and A2A. arXiv:2603.24775v1 <https://arxiv.org/abs/2603.24775v1>

[38] Niels Provos, Markus Friedl, and Peter Honeyman. 2003. Preventing Privilege Escalation. In Proceedings of the 12th USENIX Security Symposium. <https://www.usenix.org/legacy/events/sec03/tech/full_papers/provos_et_al/provos_et_al.pdf>

[39] Yangjun Ruan, Honghua Dong, Andrew Wang, Silviu Pitis, Yongchao Zhou, Jimmy Ba, Yann Dubois, Chris J. Maddison, and Tatsunori Hashimoto. 2024. Identifying the Risks of LM Agents with an LM-Emulated Sandbox. In The Twelfth International Conference on Learning Representations. <https://openreview.net/forum?id=GEcwtMk1uA>

[40] J.H. Saltzer and M.D. Schroeder. 1975. The protection of information in computer systems. Proc. IEEE 63, 9 (1975), 1278–1308. [doi:10.1109/proc.1975.9939](https://doi.org/10.1109/proc.1975.9939)

[41] Fred B. Schneider. 2000. Enforceable security policies. ACM Transactions on Information and System Security 3, 1 (2000), 30–50. [doi:10.1145/353323.353382](https://doi.org/10.1145/353323.353382)

[42] Reshabh K Sharma and Dan Grossman. 2026. AC4A: Access Control for Agents. arXiv:2603.20933v1 <https://arxiv.org/abs/2603.20933v1>

[43] Tianneng Shi, Jingxuan He, Zhun Wang, Hongwei Li, Linyu Wu, Wenbo Guo, and Dawn Song. 2026. Progent: Securing AI Agents with Privilege Control. arXiv:2504.11703v3 <https://arxiv.org/abs/2504.11703v3>

[44] Tobin South, Samuele Marro, Thomas Hardjono, Robert Mahari, Cedric Deslandes Whitney, Dazza Greenwood, Alan Chan, and Alex Pentland. 2025. Authenticated Delegation and Authorized AI Agents. arXiv:2501.09674v1 <https://arxiv.org/abs/2501.09674v1>

[45] Robert Sorab Stanley, Avi Verma, Lillian Tsai, Konstantinos Kallas, and Sam Kumar. 2026. An AI Agent Execution Environment to Safeguard User Data. arXiv:2604.19657v3 <https://arxiv.org/abs/2604.19657v3>

[46] Rakesh Kumar Surapani, Pradeep Kumar Dolabehera Kakitapelli, Arun Morampudi, and Praveena Padi. 2026. Authorization Architectures for Tool-Using AI Agents. arXiv:2609.15906v1 <https://arxiv.org/abs/2609.15906v1>

[47] Georgios Syros, Anshuman Suri, Jacob Ginesin, Cristina Nita-Rotaru, and Alina Oprea. 2026. SAGA: A Security Architecture for Governing AI Agentic Systems. In Proceedings 2026 Network and Distributed System Security Symposium. [doi:10.14722/ndss.2026.230869](https://doi.org/10.14722/ndss.2026.230869)

[48] Lillian Tsai and Eugene Bagdasarian. 2025. Contextual Agent Security: A Policy for Every Purpose. In Proceedings of the Workshop on Hot Topics in Operating Systems. 8–17. [doi:10.1145/3713082.3730378](https://doi.org/10.1145/3713082.3730378)

[49] Rasmus Moorits Veski, Rachid Guerraoui, and David Froelicher. 2026. CAPMAS: Capability-Based Delegation of Privileges in Multi-Agent Systems. arXiv:2609.06500v1 <https://arxiv.org/abs/2609.06500v1>

[50] Haoyu Wang, Christopher M. Poskitt, and Jun Sun. 2026. AgentSpec: Customizable Runtime Enforcement for Safe and Reliable LLM Agents. In Proceedings of the 2026 IEEE/ACM 48th International Conference on Software Engineering. 2938–2950. [doi:10.1145/3744916.3764546](https://doi.org/10.1145/3744916.3764546)

[51] Robert N. M. Watson, Jonathan Anderson, Ben Laurie, and Kris Kennaway. 2010. Capsicum: Practical Capabilities for UNIX. In Proceedings of the 19th USENIX Security Symposium. <https://www.usenix.org/legacy/events/sec10/tech/full_papers/Watson.pdf>

[52] Jiangrong Wu, Yuhong Nan, Yixi Lin, Huaijin Wang, Yuming Xiao, Shuai Wang, and Zibin Zheng. 2026. SkillScope: Toward Fine-Grained Least-Privilege Enforcement for Agent Skills. arXiv:2605.05868v3 <https://arxiv.org/abs/2605.05868v3> Accepted at ACM CCS 2026; full version, arXiv version 3.

[53] Yuhao Wu, Franziska Roesner, Tadayoshi Kohno, Ning Zhang, and Umar Iqbal. 2025. IsolateGPT: An Execution Isolation Architecture for LLM-Based Systems. In Proceedings 2025 Network and Distributed System Security Symposium. [doi:10.14722/ndss.2025.241131](https://doi.org/10.14722/ndss.2025.241131)

[54] Yuhao Wu, Ke Yang, Franziska Roesner, Tadayoshi Kohno, Ning Zhang, and Umar Iqbal. 2026. Towards Automating Data Access Permissions in AI Agents. In 2026 IEEE Symposium on Security and Privacy (SP). 2609–2627. [doi:10.1109/sp63933.2026.00018](https://doi.org/10.1109/sp63933.2026.00018)

[55] Zhen Xiang, Linzhi Zheng, Yanjie Li, Junyuan Hong, Qinbin Li, Han Xie, Jiawei Zhang, Zidi Xiong, Chulin Xie, Carl Yang, Dawn Song, and Bo Li. 2025. GuardAgent: Safeguard LLM Agents via Knowledge-Enabled Reasoning. In Proceedings of the 42nd International Conference on Machine Learning (Proceedings of Machine Learning Research, Vol. 267), Aarti Singh, Maryam Fazel, Daniel Hsu, Simon Lacoste-Julien, Felix Berkenkamp, Tegan Maharaj, Kiri Wagstaff, and Jerry Zhu (Eds.). PMLR, 68316–68342. <https://proceedings.mlr.press/v267/xiang25a.html>

[56] Ting Yan. 2026. Do User-Authored Permission Policies Improve Protection Against AI Agent Overreach? arXiv:2608.27443v1 <https://arxiv.org/abs/2608.27443v1>

[57] Kaiyue Yang, Yuyan Bu, Jingwei Yi, Yuchi Wang, Biyu Zhou, Juntao Dai, Songlin Hu, and Yaodong Yang. 2026. When Lower Privileges Suffice: Investigating Over-Privileged Tool Selection in LLM Agents. arXiv:2606.20023v2 <https://arxiv.org/abs/2606.20023v2>

[58] Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, and Yuan Cao. 2023. ReAct: Synergizing Reasoning and Acting in Language Models. In The Eleventh International Conference on Learning Representations. <https://openreview.net/forum?id=WE_vluYUL-X>

[59] Xiaohang Yu, Hejia Geng, Xinmeng Zeng, and William Knottenbelt. 2026. SUDP: Secret-Use Delegation Protocol for Agentic Systems. arXiv:2604.24920v4 <https://arxiv.org/abs/2604.24920v4>

[60] Yanjie Zhao, Xinyi Hou, Shenao Wang, and Haoyu Wang. 2025. LLM App Store Analysis: A Vision and Roadmap. ACM Transactions on Software Engineering and Methodology 34, 5 (2025), 1–25. [doi:10.1145/3708530](https://doi.org/10.1145/3708530)

[61] Jinhao Zhu, Xiao Huang, Kevin Tseng, Gil Vernik, Shishir G. Patil, Vivian Fang, and Raluca Ada Popa. 2026. MiniScope: Authorizing Agents with Least-Privilege Permissions. arXiv:2512.11147v2 <https://arxiv.org/abs/2512.11147v2>

[62] Egor Zverev, Juhee Kim, Leon Trampert, Boris Köpf, Aashish Kolluri, Shruti Tople, and Santiago Zanella-Béguelin. 2026. SPIDES: Information-Flow Control for Browser Agents. arXiv:2610.24277v1 <https://arxiv.org/abs/2610.24277v1>
