# 主流 Agent 的记忆架构：Muse、Hermes 与 Claude Code

<div align="center">

[English](README.md) | **简体中文**

</div>

本文整理一下近期在开发 Agent 的时候，对于各大主流 Agent 的记忆设计架构的拜读以及个人的见解。涉及的 Agent 有 Muse、Hermes、Claude Code。

## Muse

首先是近期国内外爆火的 Personal Agent——Meta 于 2026 年 9 月 8 日发布的以 Personal Agent 为主题的 Agent 产品，给每个用户配置一个 7×24 的云端电脑。发布上线 10 天，就登上了美国 App Store 免费榜第一，超过了 ChatGPT，也就此引发了 Personal Agent 的热点，国内的大厂争先模仿，字节有小豆，京东、蚂蚁应该也有对应的产品。

Muse 的记忆设计，总体上是一个金字塔式的三层架构。顶层是结论层 MEMORY.md，只写 durable 的事实、偏好和决定，每轮对话开始时以快照形式注入上下文，和它一起注入的还有 SOUL.md、IDENTITY.md、USER.md 等站立文件，以及对齐合成稿。Muse 在会话里觉得有东西值得记，会直接用文件工具写进 MEMORY.md。中层是日期笔记 ~/memory/YYYY-MM-DD.md，存完整经过和 claim 元数据，防丢。底层是原始会话记录，是最细的源头，也是后台整理和记忆溯源真正读的东西。

后台整理有两条线，都是读原始记录、同时更新日期笔记和 MEMORY.md，一般不动 SOUL.md。一条是每小时检查：有新信号才整理，没新信号就跳过，作用是兜底长会话，防止 transcript 攒太多、记忆长时间不更新；另一条是静默期收尾：一段内容够多的对话安静下来之后，做一次 episode 级别的整理，一天最多几次，作用是补短会话、让记忆及时落盘。两条线结合，既不怕一直聊不走，也不会等不到安静就一直不记。另外还有人物关系页等文件的归档。

除此之外还有 Dreaming 机制，每天夜间跑一次，主要写当天对话的复盘 ~/dreams/YYYY-MM-DD.md，维护一份总的对齐合成稿 ALIGNMENT_SYNTHESIS.md，以及摩擦修复线程。它蒸馏的是关系和状态，不是事实，所以不直接写 MEMORY.md，但会在下一轮对话开始时注入，影响 Muse 跟你相处的方式。需要回忆时，Muse 通过 memory_search 定位、memory_get 展开、memory_explain 溯源这一套工具来检索，返回的都是片段，靠这个控制成本。后台写入不会在本轮立即生效，要到下一轮重新注入时才带上新内容。

## Hermes

下一个我们讲一讲很早就开源的、以自进化为主题的 Personal Agent——Hermes。它的记忆设计相对来说就精简许多，主要给 Hermes 配置一个记忆管理工具，在会话过程中，如果 Hermes 觉得这个内容有必要记录，那么会实时地同步写入 memory.md。与 MEMORY.md 并列的还有 USER.md，专存用户画像（身份、偏好、沟通风格），上限 1375 字符；两个文件独立计账，同一条事实只进一个库。同时在同一个会话里，如果会话的轮次 >= 10，那么也会触发后台记忆整理任务，同样也是写入 memory.md。关于自进化，还是先规则判定，如果工具的迭代次数 >= 15 次，那么会 fork 一个线程来进行 skill 的复盘，可能会涉及到 skill 更新或者写一个新的 skill。

值得注意的是，为了防止 memory.md 无限大撑爆上下文，Hermes 的 memory.md 是有字符数限制的，大概是 2200 个字符，拉丁文下约 800 tokens，而纯中文大致 1 字 1 token，也就是 2200 tokens 左右。如果写入的时候超过阈值，那么会返回当前的 memory.md、字符数信息，来让 Hermes 决定记忆的去留。

## Anthropic / Claude Code

最后是 Anthropic 在 26 年 11 月 6 号公开的记忆架构，它的架构和 Muse 类似，也是金字塔式架构，不过它比 Muse 多一层。最底层是 transcript，保留完整的会话内容、工具执行轨迹和结果，供 Agent 参考；往上面一层是提炼出来的 memory notes，整体类似于一个底层会话的蒸馏；再往上，也就是第二层，是 memory representations，主要是 wiki，一堆互相连接的页面，用于把零散的笔记组织成一张可以导航的知识地图；最上面一层，也就是最精简的一层，即 memory.md，它是作为 injected context 注入到 Agent 的上下文里。

在 Anthropic 的这篇文章里，最值得关注的其实是它让 Agent 写入记忆的方法。Anthropic 认为，随着模型能力的迭代，我们不需要再写冗余沉重的记忆写入规则来「限制」模型的发挥，我们只需要给模型一个「眼睛」和一份说明书，让它能看到 memory 相关的文件以及对应的用途说明，模型自己决定哪些内容该写入，哪些内容该摒弃。效果反而会更好。

## 共同点

在读了这几家主流的 Agent 的 memory 架构之后，我们不难发现的一个共同点就是：无论记忆设计得多么复杂和精细，注入到上下文的永远是最精华、同时相对来说也是最小的一部分内容。除此之外，Hermes 和 Claude Code 都对注入的 memory.md 有长度内容限制；对于 Muse，目前全网的统计里，好像还没有发现它的 memory 存在着上限阈值。

---

[← 返回目录](../README.zh-CN.md)
