# 产品术语速查

根据 [sorrycc 的 product-words 中文版](https://github.com/sorrycc/product-words/blob/7d3944ae8c2fc717a07ec90779525fc0fddb47ef/README.zh-CN.md) 改编。© sorrycc，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可使用和分享。保留原分组，调整部分译名，把定义和示例改写为口语线索。

每行是一种可能的对应关系。部分词是社区惯用说法，同一行的多个术语也可能描述不同概念。

## 1. 响应与速度感

- **感知延迟** (perceived latency)　点了以后感觉要等好久才有反应。
- **响应时间分档** (response time limits)　想区分即时反馈、短暂等待和长时间等待。
- **多尔蒂阈值** (Doherty threshold)　关注系统响应多快才能维持连续操作的节奏。
- **乐观更新** (optimistic UI)　点赞先显示成功，服务器拒绝再撤回。
- **骨架屏** (skeleton screen)　加载时先用灰块占住正文和图片的位置。
- **先旧后新（过期再验证）** (stale-while-revalidate)　缓存过期了也先显示，同时在后台更新。
- **意图预取** (prefetch on intent)　鼠标刚移到链接上，就提前加载目标页。
- **动结果，不动等待** (animate the result, not the wait)　等的时候不动，结果出来才动。

## 2. 动效

- **按频率限制动效** (frequency-gated motion)　越常用的操作，过渡动画越要克制。
- **缓出 vs 缓入** (ease-out vs ease-in)　起步快、收尾慢是缓出，起步慢、后面快是缓入。
- **可打断动画** (interruptible animation)　展开到一半再点关闭，能从当前位置转向。
- **空间连续性 / 变换原点** (spatial continuity / transform-origin)　弹层看起来从触发按钮展开，收起时回到原处。
- **橡皮筋回弹** (rubber-banding)　滚到头还能拉一点，越拉越费劲，松手弹回。
- **减弱动态效果** (reduced motion)　用户在系统里要求减少动效时，界面要跟随。
- **打击停顿 / 手感** (hitstop / juice)　击中时短暂停住是打击停顿，强化操作反馈是更广的手感设计。

## 3. 信息与导航

- **渐进式披露** (progressive disclosure)　常用设置先露出来，想看高级选项时再展开。
- **信息气味** (information scent)　点进去以前，光看入口名字就能猜到里面有什么。
- **可供性 / 指示符** (affordance / signifier)　能不能拖动是可供性，提示可以拖动的把手是指示符。
- **识别优于回忆** (recognition over recall)　把最近用过的选项列出来，免得用户自己记。
- **希克定律** (Hick's law)　选项一多，用户就要花更长时间做决定。
- **菲茨定律** (Fitts's law)　目标又远又小，指针移过去很难点准。
- **雅各布定律** (Jakob's law)　用户习惯了其他应用的操作方式，在这里也这么试。
- **心智模型** (mental model)　用户以为关掉窗口就会退出整个应用。
- **空状态** (empty state)　列表里还没有任何记录时该显示什么？
- **键盘优先 / 命令面板** (keyboard-first / command palette)　想全程用键盘操作，或在一个面板里搜索并执行命令。

## 4. 容错与信任

- **撤销优于确认** (undo over confirm)　可恢复的操作做完能撤回，省去事前反复确认。
- **防呆** (poka-yoke)　从操作上就让用户没法选出无效组合。
- **错误预防 / 错误恢复** (error prevention / recovery)　事前阻止误操作，或在出错后帮助用户恢复。
- **状态全覆盖** (complete state coverage)　正常有数据时做了，加载中、空白和失败时还没考虑。
- **优雅降级** (graceful degradation)　推荐服务不可用时，基本搜索仍然能用。
- **幂等性** (idempotency)　同一笔订单重复提交多次，也只产生一次下单效果。
- **自动保存 / 不丢工作** (autosave / no lost work)　没点保存就退出，再打开时希望刚写的还在。
- **本地优先** (local-first)　断网照常编辑本地数据，联网后再同步。

## 5. 视觉一致与稳定

- **布局偏移** (layout shift)　图片加载出来时把下面的按钮挤走了。CLS 是网页的累计指标。
- **稳定外观** (stable identity)　同一个条目切换状态后，仍能一眼认出来。
- **视觉层级** (visual hierarchy)　标题、正文和操作看起来一样重，分不清主次。
- **设计令牌** (design tokens)　不同页面的颜色和间距想共用同一套命名值。
- **光学对齐** (optical alignment)　图标按坐标居中了，肉眼看着还是歪。
- **同心圆角** (concentric radius)　内外两层的圆角弧线要围绕同一个圆心。
- **等宽数字** (tabular numerals)　计时器的数字从 1 变成 8 时，旁边的文字也在晃。
- **信息密度** (information density)　一屏能看到的内容太少，或者挤得难以扫读。

## 6. 文案

- **微文案** (microcopy)　按钮、提示和报错上那几句话需要改。
- **动词开头的按钮文案** (verb-first labels)　按钮开头就说清楚点下去会做什么。
- **一个动作一个说法** (one verb per action)　同一个操作别一会儿叫移除，一会儿叫删除。
- **让布局自己说明** (let the layout explain)　靠分组和位置就能看懂关系，省去重复解释。
- **关键信息前置** (front-loading)　消息被截断时，开头仍能看到最重要的信息。

## 7. 产品判断

- **用户要完成的任务（JTBD）** (job to be done)　用户打开这个产品，实际想完成哪件事？
- **价值到达时间 / 顿悟时刻** (time to value / aha moment)　多久能第一次得到有用结果？在哪一刻明白了它的价值？
- **成功之坑** (pit of success)　顺着最容易走的路径操作，自然就能做对。
- **合理默认值** (sensible defaults)　不改设置也能满足大多数人的需要。
- **备用操作路径** (escape hatch)　默认流程不够用时，允许高级用户手动接管。
- **低门槛，高上限** (low floor, high ceiling)　新手容易入门，熟练后也能完成复杂工作。
- **细碎的使用障碍** (paper cuts)　每次只麻烦一点，天天用就很烦。
- **摩擦日志** (friction log)　自己走一遍流程，逐步记下卡住或困惑的地方。
- **卡诺模型（兴奋型需求）** (Kano model (delighter))　没有也不失望，有了却让人惊喜的功能。
- **峰终定律** (peak-end rule)　想了解体验中最强烈的时刻和结尾如何影响事后评价。
- **自用（吃自己的狗粮）** (dogfooding)　团队在日常工作中持续使用自己做的产品。

## 8. 影响界面行为的系统机制

- **竞态条件 / 最后写入生效** (race condition / last-write-wins)　旧搜索结果晚到，反而盖掉新结果。按最新请求取结果与按最后写入解决冲突是两种规则。
- **防抖 / 节流** (debounce / throttle)　停下打字再触发是防抖，连续输入期间限制触发频率是节流。
- **尾延迟** (tail latency)　平时很快，少数请求特别慢。p99 是描述尾部的一种分位数。
- **冷启动** (cold start)　进程还没运行时打开应用特别慢。
- **背压** (backpressure)　下游处理不过来时，让上游放慢发送速度。
- **最终一致性** (eventual consistency)　写入后各副本暂时不同，停止写入后逐渐收敛。
- **带抖动的退避** (backoff with jitter)　失败后逐步延长重试间隔，再加入随机偏移，避免同时重试。
- **功能开关** (feature flag)　想在运行时切换功能是否开放。
