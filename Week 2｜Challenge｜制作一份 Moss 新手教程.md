> [!example]  教程方向
>
>- **Moss 入门指南**          √
>- 第一次提交 Pull Request 教程
>- Moss 协议接入实践
>- AI Agent Demo 搭建教程
>- Moss 项目环境配置指南
>- 常见问题（FAQ）整理


	参考文档：新手教程 getting-started.zh-CN.md
	逐步拆解：新手上路 — 从零到一笔通过验证的 swap 
### 0 准备 Moss 仓库
在仓库首页点击`绿色 Code`，选择 HTTPS，复制 Clone 地址。
![[Pasted image 20260724153050.png]]
在终端运行：
```Plain
  git clone https://github.com/nishuzumi/moss.git
  cd moss
  pnpm install
  pnpm build
  pnpm test:offline
```
#### **TypeScript** **是什么？**
TypeScript（TS）是给 JavaScript 增加了类型检查能力的编程语言。

JavaScript 写法：
```TypeScript
function add(a, b) {
  return a + b;
}
```
TypeScript 写法：
```TypeScript
function add(a: number, b: number): number {
  return a + b;
}
```
**TypeScript** **=** **JavaScript** **+ 类型系统 + 更强的开发工具支持**。大部分合法 JavaScript 代码也可放进 TypeScript 文件中。计算机最终通常运行的是 JavaScript，因此项目会经历：
```
TypeScript 源码 .ts
    ↓ 
构建、转译
    ↓ 
JavaScript 文件 .js
    ↓ 
Node.js 执行
```
Moss 中 `packages/mcp-server/src/cli.ts` 经过 `pnpm build` 可能生成 `cli.ts` 。

运行`play.ts` 时使用： pnpm --filter @themoss/example-simple-flow exec **tsx** src/play.ts 其中 `tsx` 是一个可以直接运行 TypeScript 文件的工具，所以不需要先手动把 `play.ts` 编译成 JavaScript。

### 01. 先运行完整流程
参考 README 两个示例，作为 `discover → load → action → simulate` 的快速入门路径。

### 02. 在临时文件中组装 Moss

这里的“临时文件”不是 Windows 自动生成的缓存文件，而是为了学习、试验或分步骤运行 Moss，自己临时创建的一份 TypeScript 脚本。

创建 `examples/simple-flow/src/play.ts` 后，可以逐步加入代码：

```PowerShell
第1步：组装 Registry 和 Simulator
第2步：调用 discover
第3步：调用 load
第4步：调用 action
第5步：调用 simulate
```

每完成一节，就运行：

```PowerShell
pnpm --filter @themoss/example-simple-flow exec tsx src/play.ts
```

官方文档给出的代码正是上述 **“第1步：组装 Registry 和 Simulator”**：

```ts
import { NATIVE, Registry } from "@themoss/core";
import * as erc from "@themoss/erc";
import * as kuru from "@themoss/protocol-kuru";
import { createTraceSimulator } from "@themoss/simulator";
import * as system from "@themoss/system";
import { monadRuntime, USDC_ADDRESS } from "@themoss/system";

const ACCOUNT = "0xcccccccccccccccccccccccccccccccccccccccc";
const runtime = await monadRuntime({
  ...(process.env.MOSS_RPC_URL ? { rpcUrl: process.env.MOSS_RPC_URL } : {}),
});

const registry = new Registry(runtime).use(system, erc, kuru);
const simulator = createTraceSimulator(runtime, {
  receipt: (capability, changes) => registry.parseReceipt(capability, changes),
});
```

运行后，之所以看起来什么也没发生，是因为当前的 `play.ts` 只做了初始化——创建了 Monad 运行环境、Moss Registry、Simulator。可以在文件最后一行后面加上：

```TypeScript
console.log("Moss 初始化成功");
console.log("Registry 和 Simulator 已创建");
```

运行结果如下图。

![[Pasted image 20260724114339.png]]


### 03. 调用工具前先记录用户意图

**为什么不能直接让 Moss 去做？**

后面 Moss 生成的交易会变成一段十六进制数据 `0xa9059cbb000000000000000000000000...`
这个数据叫`calldata` ，我们人是看不懂的，只有机器能读懂。怎么检查 Moss 生成的交易有没有跑偏呢？这就需要在让 Moss 生成交易之前，先把用户的自然语言需求整理成一张 **“需求确认单”**，这就是所谓的**记录用户意图**。

`用户请求：在 Kuru 上，把 1 native MON 换成 USDC，最多允许 0.5% 滑点。`

**记录用户意图（示例）：**

| 项目       | 用户的要求      |
| -------- | ---------- |
| 操作       | Swap，兑换    |
| Protocol | Kuru       |
| 输入资产     | native MON |
| 输出资产     | 官方 USDC    |
| 数量       | 1 MON      |
| 限制       | 最大滑点 0.5%  |
| 发送方      | 用户的钱包地址    |
```Plain
const userIntent = {
    operation: "swap",
    protocol: "kuru",
    sender: ACCOUNT,
    tokenIn: NATIVE,
    tokenOut: USDC_ADDRESS,
    amountIn:"1",
    maxSlippageBps: 50,
};
```


从用户原话输入，到 Moss 交易信息生成，这个流程可以理解为：
- 用户原话：一份中文/英文订单 
- 结构化意图：填写完整的订单表格 
- calldata：工厂机器最终读取的条形码

如果完整流程是：
```Plain
用户提出需求
    ↓
Agent 保存结构化意图
    ↓
Moss 构建交易
    ↓
Moss 模拟交易
    ↓
得到 Receipt
    ↓
将 Receipt 与用户意图逐项比较
```
模拟结果显示：
```Plain
协议：Kuru
支付：1 MON
收到：23.149 USDC
接收地址：0x用户地址
Warnings：无
```
Agent 就可以逐项比较：

| 用户原始要求     | 模拟结果      | 是否一致 |
| ---------- | --------- | ---- |
| 使用 Kuru    | Kuru      | 是    |
| 支出 1 MON   | 支出 1 MON  | 是    |
| 得到 USDC    | 得到官方 USDC | 是    |
| 滑点不超过 0.5% | 满足最低到账量   | 是    |
| 资产给用户      | 接收地址正确    | 是    |


**Moss 之后无法从 calldata 中还原用户原话。**

“最多允许 0.5% 滑点” 不会原样写成 `slippage = 0.5%`，而可能被换算成`amountOuMinimum = 23.149 USDC`。calldata 中最终保存的是最低到账金额。
所以必须在生成 calldata **之前**单独保存用户意图，用于**模拟后的对照检查**。


### 04. discover——发现操作

追加：
```TypeScript
const candidates = registry.discover({ verb: "swap" });
console.log(candidates);
```
`discover` 返回轻量坐标和选择所需 metadata。它不会返回完整参数 schema，也不会构建交易。

![[Pasted image 20260724120737.png]]尝试其他过滤条件：

也就是对 `const candidates = registry.discover({ verb: "swap" });`语句的等号右边进行替换。

```TypeScript
registry.discover({ verb: "transfer" });
registry.discover({ category: "token" });
registry.discover({ protocol: "kuru" });
```
verb 描述用户操作，例如 `swap`、`wrap` 或 `approve`。

![[Pasted image 20260724121925.png]]

### 05. load — 加载调用契约

```TypeScript
const [swap] = registry.load([{ protocol: "kuru", method: "swap" }]);
console.dir(swap, { depth: null });
```
`load` 返回 intent、risk label，以及每个参数的两类独立描述：

- `type` 是生成的 JSON Schema 和可复用的值描述；
    
- `description` 说明该字段在当前操作中的用途。

![[Pasted image 20260724155440.png]]

### 06. 执行 Query

```TypeScript
const quote = await registry.action("kuru", "quote", ACCOUNT, {
  tokenIn: NATIVE,
  tokenOut: USDC_ADDRESS,
  amountIn: "1",
});

if (quote.kind !== "query") throw new Error("expected a Query result");
console.log("quote", quote.data);
```

![[Pasted image 20260724155659.png]]


### 07. 构建 Capability tree
```TypeScript
const result = await registry.action("kuru", "swap", ACCOUNT, {
  tokenIn: NATIVE,
  tokenOut: USDC_ADDRESS,
  amountIn: "1",
  slippage: 50,
});

if (result.kind !== "capability") throw new Error("expected a Capability");
const capability = result;
console.dir(capability, { depth: null });
```

	第一部分：请Moss 使用Kuru的Swap能力，以ACCOUNT为发送方，准备一笔用1个原生MON换取官方USDC的交易，最大滑点为0.5%。等待构建完成后，把结果保存到result。

**await：**

	`registry.action()` 调用一个已注册的 Protocol 方法。可能需要：查询Kuru市场、读取报价、读取链上状态、构建交易数据，这些操作需要时间，所以它返回的不是立即得到的普通结果，而是一个异步任务。 `await` 表示先等待这项工作完成，再把返回结果放进 `result`。 没有 `await`，`result` 得到的可能只是一个尚未完成的 `Promise`，而不是实际的 Capability。

	第二部分：
	`result.kind`相当于结果上的类型标签。如果返回不是Capability就报错。如果程序还能继续运行，那么`result.kind`一定是Capability。这叫类型收窄Type narrowing。
	然后给结果换一个更明确的名字。
	打印完整的Capability tree。`console.dir` 用于在终端打印一个对象的内部结构，比普通的`console.log(capability)`更适合查看复杂嵌套对象。`{depth: null}` 表示打印对象时展开多少层，这里不限制展开深度。

![[Pasted image 20260726155318.png]]

_**1.每一项写操作，必须明确对应一笔由它自己负责的未签名交易。**_

TransactionNode 相当于 Capability tree 最底层真正可以拿去模拟、最终交给钱包去签名的未签名交易。通常包含：

	  from：发送方    to：目标合约    data：calldata    value：附带的原生MON

官方定义 TransactionNode 是 Capability tree 的叶子节点，里面恰好装一笔未签名交易；即使合约内部使用 multicall，一次链上交易仍然只算一个 TransactionNode。

每个 Capability 自己只有一笔直接交易，但它可以包含其他 Capability，因此整棵树可能有多笔交易。

例如，ERC-20 Approve Capability 有一笔直接交易；Kuru Swap Capability 也有一笔直接交易；整棵树合计两笔交易。

	Kuru Swap Capability 
	├─ ERC-20 Approve Capability 
	│ └─ Approve TransactionNode 
	└─ Swap TransactionNode


_**2.直接交易不能是零笔或多笔**_

零笔：假设一个写操作叫`transfer`，但里面没有任何 TransactionNode，那它只是宣称要转账，并未提供 “调哪个合约、传什么calldata、发送多少资产”，Moss无法执行或模拟它，所以拒绝。

多笔：假设一个 Capability 内部偷偷塞入三笔直接交易： Swap Capability ├─ Approve 交易 ├─ Swap 交易 └─ Transfer 交易

这会导致责任边界模糊：哪一笔属于 Swap 本身？每笔交易应该使用哪个 Receipt parser？某笔交易失败时，对应哪个操作？其中是否混入了用户没有要求的转账？

Moss 要求开发者把额外操作显式建成嵌套 Capability：这样每个节点都有清楚的语义、参数、风险和 Receipt。

```TypeScript
错误思路：
Swap Capability
├─ Approve Transaction
└─ Swap Transaction

正确思路：
Swap Capability
├─ Approve Capability
│  └─ Approve Transaction
└─ Swap Transaction
```

_**3.Registry 为什么根据**_ _**`protocol + method`**_ _**找 Receipt**_ _**parser**__**？**_

Receipt parser 把模拟观察到的**原始链上变化**解释成结构化、可阅读的**操作结果**。

| 模拟完成后Moss观察到的原始链上变化：                                                              | 解析后的Receipt：                                                     | 不同操作需要不同的 parser：                                                                                                                                  |
| --------------------------------------------------------------------------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| USDC Approval Event <br>USDC Transfer Event <br>MON Transfer <br>Kuru Trade Event | 操作：swap <br>协议：Kuru <br>发送者：0x... <br>输入：10 USDC <br>输出：0.42 MON | protocol: kuru <br>method: swap <br>→ 使用 Kuru Swap Receipt parser<br><br>protocol: erc20 <br>method: approve<br>→ 使用 ERC-20 Approve Receipt parser |
Registry 看到 Capability 节点上的 protocol+method 就知道应该调用哪个已经注册的解析器。 一个 Capability 在 Moss 中代表某个 protocol 的写意图，并拥有一笔**直接**未签名交易及对应的 **Receipt 解析逻辑**。

_**4.**__**tree**_ _**里不让调用者自己写 Receipt 名称**_

Agent 或外部调用者不能在交易树里随便写“请用这个解析器解释我的交易”。Moss 不信任调用者自报的 parser 名称，它只相信已经注册的映射：`kuru + swap` → `固定对应 Kuru Swap parser`

> 你提交的是“Kuru Swap 业务”，验收部门由系统根据业务类型自动指定，不能由申请人自己选择一个更容易通过的验收员。

_**5.ERC-20 输入时，为什么会嵌套 Approve Capability？**_

ERC-20 合约有一个权限规则：其他合约不能默认从你的钱包里拿走 Token。 因此在Kuru使用你的USDC之前需要先授权：`允许Kuru合约使用一定数量的USDC`。 于是，整个需求 “用 10 USDC 换 MON。”被拆解为 Approve + Swap，Capability tree 表示为： 

	Kuru Swap Capability
	│	
	├─ ERC-20 Approve Capability
	│ └─ TransactionNode
	│ ├─ to：USDC 合约
	│ └─ data：approve(Kuru, 10 USDC)
	│
	└─ TransactionNode
	├─ to：Kuru 合约
	└─ data：执行 Swap
如果输入资产是原生 MON，则通常不需要 ERC-20 Approve.

_**6.执行顺序来自深度优先遍历：遇到子任务时，先把子任务做完，再回来执行父任务自己的交易。**_

_**7.Capability 参数为什么必须是 JSON-safe？**_

JSON-safe 表示数据必须能够被安全、无损地转换成 JSON，再传输或保存。Capability tree 可能需要通过 MCP 传给 Agent、序列化后在不同进程之间传递、保存下来供后续模拟、被其他语言或客户端读取……所以它不能依赖只在当前 JavaScript 内存中才存在的复杂对象。

_**8.Protocol 构造 calldata 时可以使用 bigint，但**__**序列化**__**数量要使用字符串。**_

链上金额通常非常大，而且必须是精确整数。
在 Protocol 内部计算时，使用 bigint 很合理。但 JSON 本身不支持 bigint，所以在需要序列化时，应转换成字符串 "amount": "1000000000000000000" 。

>**Capability** **tree** **明确记录了每笔交易属于什么意图、为什么存在、先后顺序，以及模拟之后应该由谁来解释结果。**


### 08. simulate — 模拟并检查 Receipt

同官网教程。

### 09. 用结构化 Outcome 对齐用户意图

零 Warning 只说明观察到的每个 Change 都已被解析，并不说明结果满足用户请求。
对于本次 swap，要检查最终**结构化 Outcome**：
- `operation === "swap"` 且 `protocol === "kuru"`；
- sender、`tokenIn` 和 `tokenOut` 与请求一致；
- `amountIn` 等于 1 MON 的 base unit 数量；
- `amountOut` 大于零。

![[Pasted image 20260726172914.png|200|center]]


**Receipt text** 就是最下面这一整行 “Kuru Swap ……” 把结构化结果压缩成一句方便人类阅读的话。
只适合展示，不能作为证据。绝不能只因为字符串里包含 “Kuru Swap” 就批准交易。