# 用 Issue 描述问题与有效提问

> 状态：草稿
> 篇章级别：进阶篇
> 顺序编号：11
> 上一篇：[通过 Fork 与 Pull Request 贡献修改](./10_通过Fork与PullRequest贡献修改.md)
> 下一篇：[回到 Git 与 GitHub 模块入口](../README.md)
> 更新时间：2026-10-04
> 适用范围：Windows 11 的本地 VS Code、已安装的 Git 与 GitHub 网页；用给定推送失败记录练习描述问题，不要求制造故障或发布练习 Issue。

## 参考科普视频

[《傻子如何正确提问》](https://www.bilibili.com/video/BV1hodABTEeZ?vd_source=1258722847d668ee38ba5fdfaaa3d11b) 可配合本篇阅读。视频链接保留用户提供的原地址；本文的 Git 行为与网页入口按文末官方资料核对。

你已经保存并提交了笔记，点击推送后却看到 `rejected`。此时写一句“推送不了，赶紧帮我”，别人还不知道你推送的是哪个分支、文件是否已经提交，以及错误发生在认证还是历史检查阶段。

我们沿用自己的 `git-practice` 练习仓库，把这件事整理成别人能调查的问题。GitHub 中用于记录并跟踪具体问题、任务或建议的条目叫 **Issue**。写清问题不保证立即有人修复，但能让后续搜索、讨论和验证围绕同一份记录继续。

## 开始前需要会什么

必需前置是[第一次提交](../入门篇/03_在VSCode中完成第一次提交.md)和[克隆、拉取与推送](../入门篇/06_克隆拉取与推送.md)：你应会保存文件、查看差异、暂存和提交，知道 Push 传送提交，Fetch 只取得远端记录。网页操作还需要已登录的 GitHub 账号，账号与自己的练习仓库见[发布到 GitHub](../入门篇/05_把本地仓库发布到GitHub.md)。

上一篇介绍怎样提出具体修改；本篇也可以直接从第六篇进入，不要求先完成 Fork、PR 或 SSH 配置。没有实际推送失败时，直接使用下面的给定记录即可。先在本地文字文件中写草稿，能够完成本篇的核心练习。

## 先读错误，留下能解释现场的记录

假设 `git-practice` 的本地与远端原本一致。后来，你在 GitHub 网页修改并提交了 `README.md`；本地尚未接入这次提交，又给 `notes.txt` 增加一行并提交，然后执行 Push。给定错误如下，仓库 URL 已隐去：

```text
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to '[仓库 URL 已隐去]'
```

这是教学记录，不是要求你照做以制造拒绝。实际分支名若是 `master`，记录时保留自己的名字，不改成 `main` 去匹配例子。

`main -> main` 指出这次涉及的本地与远端分支，`non-fast-forward` 表示远端不能仅把分支向前推进到这次提交来接受更新。例子中两边各自增加了提交，直接用本地历史替换远端，可能把网页上的提交从远端分支历史中移走，因此普通 Push 拒绝了这次更新。

这个错误本身不证明 Git 软件有缺陷，也不表示刚才的本地提交消失。先保留提交，按第六篇的方法执行 **Fetch**，再查看源代码管理图，确认本地与远端各增加了什么。Fetch 更新你对远端历史的了解，不会把远端文件直接接入当前工作区；不确定怎样合并时，先停在这里，不用强制推送绕过拒绝。

需要复制错误时，打开 VS Code 左侧“源代码管理”，点击其标题旁的三个点“更多操作”，选择“显示 Git 输出（Show Git Output）”。在输出面板找到这一次 Push 对应的命令与错误，保留关键段落。面板还可能有状态查询等其他记录，不需要把全部输出都贴进问题正文。

同时记下当前环境。操作系统记录自己的实际版本，本例为 `Windows 11`；VS Code 的版本可从顶部“帮助 → 关于”查看。要取得 Git 实际版本，在 VS Code 顶部选择“终端 → 新建终端”，输入：

```powershell
git --version
```

预期会显示以 `git version` 开头的一行，后面的版本号取决于实际安装。把自己的输出原样记下，不复制教程作者或截图中的版本号。如果这里找不到 Git，而编辑器仍能调用它，也把这个差异写清楚，继续核对第二篇的[安装与识别条件](../入门篇/02_安装Git并让VSCode识别仓库.md)。

## 先决定这件事该问谁

同样一句“Push 被拒绝”，可能对应正常的历史保护、项目权限限制、教程步骤缺失，或软件在特定条件下的异常。发布之前，先看准备提问的仓库 `README.md`、`CONTRIBUTING.md` 等说明，寻找“反馈”“支持”“提问”或贡献入口。项目可能用 Issues 接收问题，也可能要求使用 Discussions 中的问答区或其他指定渠道。

| 你已经观察到什么 | 更合适的下一步 |
| --- | --- |
| 只是自己的练习仓库两边都有新提交，不知道怎样接入 | 先复习远程操作；需要别人帮助时，按课程允许的提问渠道描述学习问题，或在自己的仓库保存学习记录 |
| 教程某个步骤漏了条件，按给定条件无法得到所述结果 | 向课程仓库反馈，指出文章路径、相关步骤与实际差异 |
| 团队项目的权限或协作约定不清楚 | 查项目说明，再向该项目维护者询问；他们知道仓库的实际规则 |
| 在官方支持的条件下能稳定复现疑似软件异常 | 查软件官方排障与报告渠道，按其模板提供最小复现；本课的普通 `non-fast-forward` 还不足以支持这个判断 |

**Discussions** 是 GitHub 的讨论区，常用于开放讨论或问答；是否启用、哪些问题放进去，以项目自己的说明为准。不能看到一个软件的仓库就把所有使用问题都报为软件 Bug，也不要把学习练习发到无关项目。

Issue 中的回复通常异步到来，它不会像实时聊天一样要求对方立即在线。一次把背景和证据说清楚，比连续补发“在吗”“怎么还没回”更利于调查。

## 在已有问题里，搜索这段错误

在浏览器打开选定仓库，点击仓库名下方的 **Issues** 标签。先使用问题列表上方的搜索框，搜索关键错误：

```text
is:issue "non-fast-forward"
```

`is:issue` 只保留 Issue；引号把这段错误作为短语检索。如果搜索框原来带着 `is:open` 或 `state:open`，把这个“只看开放问题”的条件移除后再搜索，才能一并查看已关闭的问题。也可以再搜索 `rejected`，但这个词范围更大，需要结合上下文筛选。

打开相关结果后，比较操作系统、工具、触发动作和完整错误。同样出现 `rejected`，有的记录说权限不足，有的说分支规则，还有的像本例一样涉及提交历史；不能只凭标题相似就照抄处理命令。已经关闭的 Issue 也可能留下解决过程，但“已关闭”不表示其中的建议一定适合自己的版本和现场。

如果已有记录确实描述同一问题，先读已有结论，保留链接。仍需要补充时，按项目规则提供新的条件或证据，不只回复“我也一样”。如果没有找到适用记录，草稿中写明检索词和查过的材料，让对方知道哪些解释已经核对过。

## 把“推送不了”改成可以调查的问题

我们现在已经知道目标、操作与错误，不需要从一个空模板开始猜该填什么。标题可以写成：

```text
第 06 课练习：网页与本地分别提交后，Push 提示 non-fast-forward
```

这个标题指出了课程位置、触发条件和错误，读者不用打开正文就能判断自己是否了解相关问题。正文再把过程连起来，例如下面这份草稿；尖括号中的版本信息应在真实提问时换成自己的记录：

> 我想把 `git-practice` 本地 `main` 上的笔记提交上传到自己的 GitHub 仓库，并保留网页端已有的修改。环境是 Windows 11、本地 VS Code `<实际版本>`，`git --version` 显示 `<实际输出>`。仓库通过 HTTPS 连接，之前已成功推送。
>
> 按第 06 课练习后，我又在网页修改并提交了 `README.md`；没有拉取这次提交，就在本地修改并提交 `notes.txt`，然后从源代码管理执行 Push。预期两边的修改都能保留并出现在网页，实际 Push 显示下方的 `non-fast-forward` 错误，网页上没有我的本地笔记提交。
>
> 本地提交仍能在历史中找到。我已执行 Fetch，图中能看到本地笔记提交与远端 README 提交分别从原来的共同提交继续。查过第 06 课的“结果不符时”说明，并在该仓库 Issues 搜索过 `non-fast-forward`，尚未找到适用记录。没有强制推送，也没有丢弃本地内容。
>
> 我理解这可能是两边各自增加提交后的正常拒绝。请问接入远端提交时，还需要核对哪些状态，才能保留这两处修改？

正文中的错误仍使用前面给定的两行文字。别人的第一步就能围绕“怎样接入已分开的历史”继续，而不必先询问你是否只保存了文件、是否选错仓库，或者是不是登录失败。

让别人可以照着条件再次观察同类现象的最少步骤，叫**最小复现**。本例真正相关的条件是“共同起点、远端新增提交、本地另有提交、执行 Push”，不需要附上整个硬盘、全部笔记或所有扩展。若反馈教程错误，还要给出实际文章链接、步骤和版本范围，说明哪项预期与实际不一致；不要只写“教程不对”。

“最少”也不是删掉条件只留报错。比如不提网页那次提交，别人就难以判断为什么顺序练习突然出现分叉。已做的检查也要带结果：写“Fetch 后看到两边各自有提交”，比只写“试过 Fetch”更有用；尚未做的事情不写成检查通过。

## 日志保留什么，发出前隐去什么

错误原文最好复制为文字，便于搜索和引用。截图适合说明自己点了哪个按钮、当前分支和图中记录的关系；一张只有“操作失败”的弹窗，不能替代下方详细错误。

在正文编辑框中，用三枚反引号包住日志，后面写 `text`。例如可以把下面这段格式粘进描述框：

````text
```text
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to '[仓库 URL 已隐去]'
```
````

三枚反引号负责保留换行和空格，`text` 表示这段是普通文字。需要展示命令时，另放一个标为 `powershell` 的代码块，并明确这是输入；不要把命令、提示符、输出与自己的解释混成一段。

发出前检查是否含访问令牌、密码、带凭据的 URL、私有仓库地址、个人邮箱或无关的本机用户名。公开描述时可以将个人路径写成 `C:\Users\<用户名>\Code\git-practice`，把私人远端地址标为 `[仓库 URL 已隐去]`，并说明做过这些替换。保留 `main -> main`、`non-fast-forward`、错误类型和触发步骤，因为它们正是调查需要的内容。

如果错误恰好涉及路径或地址结构，保留与问题相关的结构和字符差异，隐藏能识别个人或凭据的部分；全删成“某路径报错”又会失去判断依据。不确定材料能否公开时，先按项目的支持规则说明限制，不直接上传整份私有仓库。查看的是私人仓库，也不能忽略截图中的其他窗口与账户信息。

## 在自己的练习仓库里打开填写页面

先在本地把草稿写完整。本课可以只检查给定文字；如果想熟悉网页入口，在浏览器登录 GitHub，打开**自己的** `git-practice`，核对地址中的账号与仓库名后再操作：

1. 点击仓库名下方的 **Issues**，先按前面的方法搜索已有记录。
2. 点击列表上方的 **New issue**，进入新问题入口。
3. 如果出现模板选择页，选择符合问题用途的模板，点击 **Get started**。模板是项目要求提供信息的说明；有的会用分开的表单字段，按实际提示填写。
4. 若自己的仓库提供 **Open a blank issue**，可进入空白描述页面；没有模板的仓库通常直接进入填写页。项目也可能禁用空白问题，或在此处提供问答渠道链接，继续按该项目说明选择。
5. 在 **Title** 填标题，在描述框填刚才的正文，保留预期结果、实际结果、步骤和错误。使用普通 Markdown 编辑框时，点 **Preview** 核对预览；表单模板的编辑布局可能不同，检查每个字段即可。

模板选择可以对照下面的官方截图，先找问题用途，再看底部的空白入口：

![GitHub 官方模板选择页面中的问题类别与空白 Issue 入口](../images/11_official_issue_template_chooser.png)

图中有 Bug Report、Feature Request 等类别，底部橙框是 Open a blank issue。它显示的是官方示例项目的安排；自己的仓库是否提供这些选项，由项目配置决定，不必为了练习新增模板。

进入填写页后，再对照标题、描述和预览的位置：

![GitHub 官方新 Issue 填写窗口中的标题、描述与预览](../images/11_official_issue_title_body.png)

图中的 Add a title 是标题框，Add a description 下方有 Write 和 Preview。示例描述谈的是游戏引擎，本课填写自己的推送记录。图右下角的绿色按钮是 **Create**；另一些页面与官方步骤文字使用 **Submit new issue**，它们都是提交入口，认准自己窗口的实际文字。

本课到草稿检查就能结束，未提交的文字先保存在自己的本地文件中，不把浏览器填写页当成唯一存档。若你确实希望在自己的仓库留下学习记录，可以核对内容后点击对应的提交按钮。提交后应进入有标题、正文和 Issue 编号的页面，这是记录已经建立的标志，不表示问题已解决或有人接手。

看不到 Issues 时，先确认自己打开的是仓库页面，再检查仓库是否启用了这个功能，以及账号是否有读取权限。没有符合条件的发布入口，就继续保留本地草稿，不为完成练习去其他项目随便新建一个 Issue。

后续若收到追问，在同一条记录中补充被询问的条件与检查结果；若已经解决，记录采用了什么办法、怎样确认原来的任务恢复，再按项目约定处理状态。这样，下一位遇到类似问题的读者也能知道结论依据。Issue 被关闭不等于你的本地故障已经验证解决，仍要回到原来的操作核对。

## 小练习：把一句催促改成可调查的问题

有人准备在 Git 软件的官方仓库发布：

```text
推送不了，赶紧帮我。
```

下面是给定现场，不需要制造实际失败：

- Windows 11，本地 VS Code；Git 与 VS Code 版本尚未记录。
- 练习仓库使用 HTTPS；当前分支 `main`，之前能成功推送。
- 网页端给 `README.md` 增加并提交了阅读提示；本地未接入它，又给 `notes.txt` 增加并提交了学习安排。
- Push 返回本篇给定的两行 `non-fast-forward` 错误。本地学习安排的提交仍在历史中。
- 已执行 Fetch，看到远端的阅读提示提交与本地的学习安排提交分别从共同起点继续；未合并，未强制推送。
- 已查阅第 06 课的相关说明；尚未搜索课程的问题记录，草稿中还复制了私人仓库 URL。

请写一个有用的标题和短正文，区分预期与实际，保留必要错误；指出发布前还需补哪几项信息，并选择提问渠道。只在本地文件中练习，不实际发到软件官方仓库。

### 参考结果与解释

标题可以是：

```text
第 06 课练习疑问：两边分别提交后，怎样处理 non-fast-forward 并保留笔记？
```

正文示范：

> 我在 Windows 11 的本地 VS Code 中使用自己的 HTTPS 练习仓库，当前分支是 `main`，之前推送成功。我希望网页端的阅读提示和本地的学习安排都保留下来。
>
> 网页修改并提交 README 后，我没有接入该提交，又在本地修改并提交了笔记，随后执行 Push。预期上传本地提交，实际得到下面的错误，网页上没有新的学习安排：

```text
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to '[仓库 URL 已隐去]'
```

> 本地提交仍在。我执行 Fetch 后看到本地与远端各有一个新提交，尚未合并，也没有强制推送。我已读第 06 课关于推送拒绝的说明。想请教接入远端提交前应核对哪些状态，以保留两边修改。

发布前，先补上 Git 与 VS Code 的实际版本，按课程说明选择提问渠道，搜索并记录已有问题的检索结果，再检查日志中的私人 URL 和其他个人信息。现有记录没有给版本号，也没有说已经搜索过，所以答案不能编造这些检查完成。

这段现场支持“远端与本地各自新增提交导致普通推送被保护性拒绝”的判断，尚不足以报告 Git 软件 Bug。若课程允许这类使用问答，可在那里提问；若课程只用 Issues 接收正文错误，就使用其指定的讨论或支持入口。也可以先在自己的仓库保存学习记录，再按[合并与冲突课](./08_合并分支与解决冲突.md)复习接入方法。标题和正文帮助对方明确要保留什么、已经知道什么，以及下一项需要帮助的判断。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| GitHub 官方 Issue 创建说明 | [Creating an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-an-issue)；[固定源文](https://github.com/github/docs/blob/2bd66de8cea336061c9ea060c9b37385136e6ab3/content/issues/tracking-your-work-with-issues/using-issues/creating-an-issue.md) | 2026-10-04 | 核对 Issues、New issue、模板与空白问题、标题与描述；同一提交的 `submit-new-issue.md` 写 Submit new issue，官方填写图写 Create，正文分别说明 |
| GitHub 官方 Issue 检索说明 | [Filtering and searching issues and pull requests](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/filtering-and-searching-issues-and-pull-requests)；[固定源文](https://github.com/github/docs/blob/2bd66de8cea336061c9ea060c9b37385136e6ab3/content/issues/tracking-your-work-with-issues/using-issues/filtering-and-searching-issues-and-pull-requests.md) | 2026-10-04 | 核对仓库问题列表搜索框、问题类型与状态筛选；本课只使用必要的基础检索 |
| GitHub 官方沟通与贡献指南 | [Communicating on GitHub](https://docs.github.com/en/get-started/using-github/communicating-on-github)；[项目规则固定源文](https://github.com/github/docs/blob/2bd66de8cea336061c9ea060c9b37385136e6ab3/content/get-started/exploring-projects-on-github/contributing-to-open-source.md) | 2026-10-04；`github/docs` 固定提交同上 | 区分 Issue 和 Discussions 的用途，以及先检查 README、贡献说明与问题报告渠道 |
| GitHub 官方非快进拒绝说明 | [Dealing with non-fast-forward errors](https://docs.github.com/en/get-started/using-git/dealing-with-non-fast-forward-errors)；[固定源文](https://github.com/github/docs/blob/2bd66de8cea336061c9ea060c9b37385136e6ab3/content/get-started/using-git/dealing-with-non-fast-forward-errors.md) | 2026-10-04 | 核对远端有未接入提交时拒绝普通 Push 的原因；本篇先保留现场与检查历史，不要求执行修复命令 |
| GitHub 官方代码块格式说明 | [Creating and highlighting code blocks](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-and-highlighting-code-blocks)；[固定源文](https://github.com/github/docs/blob/2bd66de8cea336061c9ea060c9b37385136e6ab3/content/get-started/writing-on-github/working-with-advanced-formatting/creating-and-highlighting-code-blocks.md) | 2026-10-04 | 核对围栏代码块、语言标记和嵌套显示反引号的方法 |
| GitHub 官方真实配图 | [模板选择](https://github.com/github/docs/blob/2bd66de8cea336061c9ea060c9b37385136e6ab3/assets/images/help/issues/blank-issue-link.png)、[标题与描述](https://github.com/github/docs/blob/2bd66de8cea336061c9ea060c9b37385136e6ab3/assets/images/help/issues/issue-title-body.png)；来源页为上方创建说明 | 固定提交 `2bd66de`，2026-10-04 获取 | 辨认空白入口、标题、描述、预览与 Create 按钮；原图未改动，示例内容不同于本课。署名 GitHub，许可见 [CC BY 4.0 声明](https://github.com/github/docs/blob/2bd66de8cea336061c9ea060c9b37385136e6ab3/README.md#license) |

## 这一轮进阶先学到这里

现在你可以从错误与操作记录中提取必要条件，判断提问对象，先查已有记录，再写出可调查的问题。回到[模块入口](../README.md)，按需要复习提交、远程操作、分支与协作课程。能完成这些练习是日常使用与继续实践的起点；更复杂的历史整理、发布流程和大型团队协作仍需另行学习。
