# 增量解析规格（v0.1 草案）

> 日期：2026-12-01
> 状态：草案，待用户确认后开工
> 关联：`app/src/lesson/parse.ts`（现有整篇解析）、`plans/backlog.md`

## 目的

课件文本可以一段一段到达，增量解析把它一块一块交给播放器。用在两个场合：

1. **Agent 流式写课件**：模型边写，画面边长出来。
2. **学生点"下一步"**：已有全文，每点一下多交出一块。

对播放器来说这两件事相同，都是"再交出下一块"，所以只做一套。

不改课件语法，不加组件，`components.lock.json` 不变，老课件照常解析。

## 分期

| 期 | 内容 | 动哪些文件 |
|---|---|---|
| 一 | 流式解析器：纯函数，不碰渲染 | 新增 `app/src/lesson/streamParse.ts` 和它的测试；`parse.ts` 只改成导出内部函数，逻辑不动 |
| 二 | 播放器边收边渲染：骨架、等待依赖、单块兜底 | `LessonView.tsx`、`store.tsx` 等，读完代码后细化 |
| 三 | 逐块校验，以及在规范里加"逐块规则"一节 | `validate.ts`、`syntax-spec.md`、提示词快照 |

第一期在本文写到可以直接实现的程度。第二、三期这里只定行为，实现细节等第一期做完、读过代码后再补。

---

## 一、术语

- **片段**：一次 `push` 进来的文本，长度任意，可能在一行中间断开。
- **完整行**：已经收到换行符的行。
- **尾行**：最后一个还没收到换行符的行，可能是空字符串。
- **已完成块**：已经交给播放器的块。交出后永远不改、不撤回。
- **进行中**：还没完成的部分，只用来显示，不算结果。

## 二、接口

```ts
export interface StreamParser {
  /** 追加一段文本，返回这次的变化。 */
  push(chunk: string): StreamUpdate
  /** 文本结束。返回值必须与 parseLesson(全部文本) 深度相等。 */
  end(): Lesson
}

export function createStreamParser(): StreamParser

export interface StreamUpdate {
  /** 头信息；还没收完时为 null。确定后每次都带上，值不再变。 */
  meta: Record<string, unknown> | null
  /** 这次新完成的块，按顺序接在之前的后面。 */
  done: Block[]
  /** 累计已完成块数，等于之后这些块在最终 blocks 里的下标 + 1。 */
  doneCount: number
  /** 这次新出现的解析错误，格式和 parseLesson 的一样。 */
  errors: ParseError[]
  /** 进行中的部分；什么都没有时为 null。 */
  pending: Pending | null
}

export type Pending =
  | { kind: 'meta' } // 头信息还没收完
  | {
      kind: 'body'
      /** 还没成块的正文，包括尾行；尾行像组件标签开头时不放进这里。 */
      markdown: string
      /** 正在写的组件；没有时为 null。 */
      component: PendingComponent | null
    }

export interface PendingComponent {
  /** 组件名。尾行里只有 "<Plo" 这样的半截名字时，nameComplete 为 false。 */
  name: string
  nameComplete: boolean
  /** 开标签所在行，1 起算，和 Block.line 口径一致。 */
  line: number
  /** 'opening'：开标签还没写完；'body'：成对标签，开标签已完成，在等 </Name>。 */
  state: 'opening' | 'body'
  /** state 为 'body' 时有值，骨架可以用里面的 size 等属性决定占位。 */
  props?: Props
}
```

`Block`、`Lesson`、`ParseError`、`Props` 沿用 `parse.ts` 里的类型。

## 三、解析规则

总原则：**结果与 `parseLesson` 逐字相同**，包括块内容、行号、错误信息和错误顺序。

为了做到这一点，`parse.ts` 只做一处改动：把 `tryParseTag`、头信息正则 `FRONT_MATTER`、组件行判定正则导出给 `streamParse.ts` 复用，逻辑一行不改。流式解析器不另写一套标签解析。

1. **只按完整行做结构判断。** 尾行只用于显示（见 `pending`），不参与判断。`end()` 时把尾行当成最后一行，哪怕它是空字符串，这和 `source.split('\n')` 的最后一项一致。

2. **头信息**
   - 首行还没完整，而且是 `---` 的前缀（包括空串）：`pending = { kind: 'meta' }`，不处理正文。
   - 首行完整，而且是 `---`（允许带 `\r`）：一直等，直到某个**完整行**能让 `FRONT_MATTER` 在当前缓冲区上匹配成功。匹配后，用和 `parseLesson` 相同的方式取 `meta`、算 `lineOffset`，之后不再变。YAML 出错时报的错误也和 `parseLesson` 相同。
   - 首行完整但不是 `---`：没有头信息，`meta = {}`。
   - 头信息一直没闭合：流式期间一直是 `pending meta`；`end()` 时按"没有头信息"处理，全文都是正文，和 `parseLesson` 一致。代价见第八节。

3. **代码围栏**：和 `parseLesson` 一样，在行首遇到 ```` ``` ```` 或 `~~~` 就切换围栏状态。围栏里的标签按正文处理。

4. **组件标签**：组件行的判定和 `parseLesson` 相同。开标签可以跨多行，每收到一个完整行，就把从标签首行起累积的文本交给 `tryParseTag`：
   - 返回 `'incomplete'`：继续等。
   - 返回错误：记下错误，这几行并入正文，正文继续累积。
   - 成功且是自闭合标签：先把之前累积的正文作为一块完成（去掉空白后非空才算一块），再完成这个组件块。`rest` 不为空时报的错误和 `parseLesson` 相同。
   - 成功且是成对标签：进入"等结束标签"状态，`pending.component.state = 'body'`。等到某个完整行去掉首尾空白后等于 `</Name>`，完成这个组件块，`body` 是中间各行。
     - 注意：在 `parseLesson` 里，开标签成功时就先把之前的正文完成，再去找结束标签。流式也按这个顺序：开标签成功时立即交出之前的正文块。

5. **`end()`**
   - 开标签还没写完：报"组件标签没有闭合"，这几行按正文处理。
   - 在等结束标签：报"缺少 `</Name>`"，后文全部丢弃。这是 `parseLesson` 的现有行为，见第八节。
   - 把剩余正文作为最后一块完成。

6. **正文块什么时候完成**：要等到下一个组件的开标签解析成功，或者 `end()`。在那之前，它一直放在 `pending.markdown` 里显示。

7. **尾行的显示**：尾行不在围栏里，并且去掉开头空白后以 `<` 加大写字母开头时，不放进 `pending.markdown`，而是作为 `pending.component`（`state: 'opening'`）。名字取已到达的部分；还没遇到空白、`/` 或 `>` 时，`nameComplete: false`。这样屏幕上不会闪出半截的 `<ForceDia` 字样。

## 四、已完成块不变

- `done` 里交出的块永不修改、不撤回。块的下标就是它在最终 `blocks` 里的下标。
- 播放器可以放心用块的下标做 React 的 key。

## 五、第一期验收

全部写成 vitest 测试，放在 `app/src/lesson/streamParse.test.ts`。

1. **逐行切**：语料包括 `lessons/*.md`、`generated-grok/**/*.md`、`app/src/lesson/fixtures/` 里的课件。每篇都在每个换行符之后切开，一段一段 `push`，要求：
   - 每一步累计的 `done`，都是 `parseLesson(全文).blocks` 的前缀，逐个深度相等；
   - 每一步累计的 `errors`，都是 `parseLesson(全文).errors` 的前缀；
   - `end()` 的结果和 `parseLesson(全文)` 深度相等，包括 `meta`、`blocks`、`errors`。
2. **逐字切**：抽 5 篇，含最长的一篇和带多行开标签、`<Sim>` 的，每次只 `push` 一个字符，要求同第 1 条。
3. **随机切**：全部语料，固定随机种子，每篇随机切 20 种分法，要求同第 1 条。
4. **构造的边界用例**，每条一个测试：
   - 空文本；只有头信息；头信息首行 `---` 分成 `-`、`--`、`-\n` 三次到达；头信息没闭合；
   - 头信息 YAML 写错；
   - 围栏里写组件标签；
   - 开标签跨 3 行，每次只到半行；
   - 成对标签没有结束标签；
   - 属性值 JSON5 写错；
   - 标签后面还有多余内容；
   - `\r\n` 换行；
   - 文末没有换行。
5. **`pending` 的形状**：
   - 收到 `<ForceDiagram name="f"\n`（开标签未完）后，`pending.component` 是 `{ name: 'ForceDiagram', nameComplete: true, state: 'opening', ... }`；
   - 尾行是 `<Force` 时，`nameComplete` 是 `false`，`pending.markdown` 里不含 `<Force`；
   - 收到 `<Sim name="s">\n` 后，`state` 是 `'body'`，`props.name` 是 `'s'`。
6. **性能**：最长的一篇课件逐字符 `push` 全部完成，在 node 下总耗时不超过 1 秒。交回实测数字。
7. `cd app && npm run verify` 全部通过，现有 `parse` 相关测试不改、全通过。

## 六、第二期：播放器（定行为）

- 已完成块按顺序渲染，用块下标做 key，后面有块到达时，前面的块不重新挂载。
- `pending.markdown` 原样按 Markdown 显示，半截的格式符号可以接受。
- `pending.component` 显示该组件类型的**骨架**：一个占位框，标"生成中"。如果 `props` 里已有 `size` 等属性，就用它决定占位尺寸。
- `<Sim>`、`<Figure>` 的代码在块完成之前不执行。
- **等待依赖**：一个块引用的名字（用现有的 `symbolsOf` / `namesIn` 收集），在已完成块里还没有定义时，这块显示"等待 x、y"占位。每当有新块完成，就重新检查一次。`end()` 之后仍然缺失的，显示错误兜底。
- **注册表**：`buildRegistry` 先用最简单的办法，每次对已完成块整体重建；重建时保留滑块的当前值。
- **单块兜底**：每块包一层错误边界。某块渲染出错，只有这一块显示"这一块画不出来"，并附可折叠的源码，其他块不受影响。
- **学生"下一步"**：用同一个组件，数据来源换成"已有全文，按块逐个交出"。哪些块合成一步，由分步画布的规格决定，本规格不定。

## 七、第三期：逐块校验（定行为）

- 每块完成时立即检查：组件名是否存在、属性是否合法、表达式能否解析（`checkExpr`）、引用的名字是否已经定义。
- `end()` 之后跑全文的 `validateLesson`：答案核对、求解器验算、版面检查。
- **"先声明后使用"**：先统计现有课件有多少处违反。
  - 全部符合：直接作为错误加入校验。
  - 有违反：先作为提示，不让 `verify` 失败；按兼容规则把老课件迁移好之后，再升级为错误。
- 在 `syntax-spec.md` 加"逐块规则"一节，同时是给模型的写作要求：
  1. 每个组件标签单独成块；
  2. `Param`、`Define` 写在引用它们的组件之前；
  3. 成对标签里的代码整块到齐才运行。
- 改完文档后运行 `npm run prompts:update`，检查提示词快照的变化。

## 八、已知代价，以及这次不做的事

- 头信息没闭合时，流式期间什么都不显示，直到文本结束。实际中头信息很短，可以接受。
- 成对标签缺结束标签时，后文全部丢弃。这是 `parseLesson` 的现有行为，这次不改，因为改了会影响校验结果。如果要改，另立规格。
- 不做字符级的属性流式：开标签写完之前，不显示已到达的部分属性。
- 不改语法，不加组件。

## 九、待定

- 各组件骨架的样子和默认占位高度：等分步画布的形态定下来后，一起定审美。
- 在 MCP 宿主里，流式数据从哪里来（宿主是否会把"还没写完的工具参数"推给界面）：做 MCP 时核实。
