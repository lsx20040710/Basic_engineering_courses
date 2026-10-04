# 通过 Fork 与 Pull Request 贡献修改

> 状态：草稿
> 篇章级别：进阶篇
> 顺序编号：10
> 上一篇：[发布分支与同仓库协作](./09_发布分支与同仓库协作.md)
> 下一篇：[用 Issue 描述问题与有效提问](./11_用Issue描述问题与有效提问.md)
> 更新时间：2026-10-04
> 适用范围：Windows 本地 VS Code 的内置 Git 功能、GitHub 浏览器界面，以及允许 Fork 和外部贡献的仓库；不要求拥有原仓库的推送权限。

## 参考科普视频

[《傻子也能做开源》](https://www.bilibili.com/video/BV1oZAdeHEKx?vd_source=1258722847d668ee38ba5fdfaaa3d11b) 是本篇的参考科普视频，可以配合文章理解贡献修改的过程。本文的操作入口和行为以正文与官方资料为依据。

上一课把修改分支推送到同一个 GitHub 仓库，让另一份本地仓库取得它。现在换一种情况：你在一个项目的 README 中发现了一处拼写错误，能阅读和克隆这个公开仓库，却没有向它推送的权限。怎样把改好的内容交给维护者？

我们先在自己的 GitHub 账号下建立一份与原仓库有关联的副本，把修改推送到这份副本，再向原仓库提出**合并请求（Pull Request，简称 PR）**，请维护者审查是否接入这次修改。本篇沿着一处 README 改动，说明这几个位置怎样连接，以及维护者从哪里检查你的修改。

## 开始前需要会什么

先完成[克隆、拉取与推送](../入门篇/06_克隆拉取与推送.md)，知道本地与 GitHub 分别保存自己的提交，克隆后 `origin` 指向复制地址的仓库；再完成[创建和切换分支](./07_创建和切换分支.md)，能从指定起点建立分支，查看差异、暂存并提交。需要复习提交范围时，回看[第一次提交](../入门篇/03_在VSCode中完成第一次提交.md)。

本篇需要已经能用 VS Code 向自己的 GitHub 仓库推送。想复习新分支怎样关联远端，可以回看[发布分支与同仓库协作](./09_发布分支与同仓库协作.md)。下面会说明 PR 的来源、目标和创建步骤，不要求找到一名真实协作者才能学习。

先在浏览器阅读准备参与的项目：README 说明项目怎样使用，`CONTRIBUTING.md` 或贡献指南说明怎样提交修改，已有 Issue 和 PR 可以帮助你判断是否有人正在处理同一个问题。贡献指南还可能指定目标分支、文档语言或检查方法，应以项目自己的要求为准。

下面使用给定场景：原仓库是 `course-team/project-notes`，你的副本是 `your-account/project-notes`，目标分支是 `main`；README 中把 `VS Code` 写成了 `VS Cdoe`，这处错误尚未修复。账号名与仓库名只是示例，不是让你打开的真实地址。已有具体改动时，把它们替换为自己的项目；还没有找到真实问题时，先在自己的笔记仓库练习分支与提交，再完成文末的给定记录题。练习不需要向陌生项目发送 PR 或评论。

## 先在 GitHub 建立自己的副本

你能克隆公开仓库，说明可以取得它的文件与历史，却不表示能够把提交推送回去。现在需要一个自己有权限写入的位置。

在浏览器登录自己的 GitHub 账号，打开原仓库首页，点击页面右上角的 **Fork**。这里的 Fork 会在 GitHub 上建立一份新的仓库，并保留它与原仓库的关系；不是把文件下载到电脑。

先看官方截图中仓库页面右上方的 Fork 按钮：

![GitHub 官方仓库页面中标出的 Fork 按钮](../images/10_official_fork_button.png)

橙框圈出的是 Fork 入口；旁边的数字是官方示例仓库的数量，不需要与自己看到的一致。下方绿色的 Code 按钮用于取得地址，不能代替创建自己的 Fork。

在创建页面，检查 `Owner` 是否是自己的账号，确认仓库名称。若本次只向默认分支贡献，可以保留“只复制默认分支（Copy the default branch only）”的选择；若贡献指南要求另一分支，要确认那条分支也可用。然后点击 **Create fork**。

完成后，看新仓库标题中的账号名，应是自己的账号；标题附近还会显示 `forked from` 以及原仓库的位置。两个仓库可以都叫 `project-notes`，因此要一起看账号名，不能只凭仓库名称判断自己在哪一边。

若 Fork 不可用，先核对账号、仓库可见性和该项目的 Fork 限制。私有仓库或组织管理的仓库可能有不同要求，不能把公开项目的操作条件直接套过去。

## 克隆自己的 Fork，确认推送会去哪里

现在自己的副本还在 GitHub 上，本地没有它的工作目录。在**自己的 Fork 首页**点击 `Code → HTTPS`，复制地址，再按[第六篇的克隆步骤](../入门篇/06_克隆拉取与推送.md#从-github-复制地址在-vs-code-中克隆)，在 VS Code 新窗口的源代码管理中选择“克隆仓库（Clone Repository）”。选择现有练习仓库之外的父目录，克隆完成后打开新生成的仓库。

这次地址中的账号应是自己。克隆会把这个地址保存为远程连接 `origin`，以后可以将提交推送到自己的 Fork。若复制成原仓库的地址，本地 `origin` 就会指向原仓库，推送仍可能因为没有权限被拒绝。

沿着这次修改，我们会用到三个位置：

| 位置 | 本篇中的作用 | 怎样认出它 |
| --- | --- | --- |
| 原仓库，也叫上游仓库 | 维护项目，决定是否接受修改 | 网页账号是 `course-team`，Fork 中显示的 `forked from` 指向这里 |
| 自己的 Fork | 接收自己推送的分支，作为 PR 的来源 | 网页账号是自己，克隆后的 `origin` 指向这里 |
| 电脑上的本地仓库 | 编辑、检查差异并建立提交 | VS Code 打开的是克隆得到的文件夹 |

有些教程还会给原仓库建立一个名为 `upstream` 的远程连接。`origin` 和 `upstream` 都是本地给连接起的名字；在这种常见安排中，前者指自己的 Fork，后者指原仓库。**从 Fork 克隆时不会自动建立名为 `upstream` 的连接**，也不会因此获得原仓库的写入权限。

本篇稍后通过网页同步 Fork，因此现在只保留已有的 `origin` 就可以继续。需要在 VS Code 直接查看原仓库的提交时，可以打开原仓库的 `Code → HTTPS` 复制地址，再在源代码管理中选择“更多操作（`…`）→ 远程（Remotes）→ 添加远程（Add Remote）”，先粘贴 URL，再填写名称 `upstream`。这只是增加一个连接，不会上传提交，也不会自动合并原仓库的变化。

## 从默认分支开始，只改这处 README

在 Fork 网页的分支选择框中确认默认分支名称。本例是 `main`；项目使用其他名称时，按实际名称操作。回到 VS Code，先保存文件，检查“更改（Changes）”和“暂存的更改（Staged Changes）”中没有待提交文件，再点击左下角分支名，选择**本地** `main`。

这份 Fork 若已经建立了一段时间，先按后文的“同步 Fork”过程让它跟上原仓库，再开始新修改。Fork 不会因为建立过一次，就一直保持最新。

1. 从当前 `main` 点击左下角分支名，选择“创建新分支（Create new branch...）”。
2. 输入 `fix-readme`，按回车；确认状态栏已经变为这个名字。
3. 打开 `README.md`，找到给定的 `VS Cdoe`，将它改成 `VS Code`，保留其他内容。
4. 保存后，打开源代码管理，点击 README 查看差异。应只看到这一处替换，没有其他文件的修改。
5. 点击 README 行末加号暂存，再查看暂存后的差异，填写提交说明 `修正 README 中的 VS Code 拼写`，点击普通“提交（Commit）”。

创建分支的入口与[第七篇](./07_创建和切换分支.md#从当前版本创建一个分支)相同。关键是先回到目标分支的版本再创建；如果从之前另一项修改的分支起步，新分支也会带入那项修改，后面的 PR 就可能多出不相关内容。

提交成功后，工作区应恢复干净，当前分支仍是 `fix-readme`。这次修改只在本地，不会因为使用了 Fork 就直接出现在原项目里。

## 发布这条分支，再打开比较页面

在源代码管理中点击“发布分支（Publish Branch）”。如果看不到这个按钮，可从“更多操作 → 推送（Push）”开始；当前分支尚未设置跟踪关系时，VS Code 会提示发布。如果出现远程选择，应选指向自己 Fork 的 `origin`。

发布成功会把 `fix-readme` 及其提交送到已有的 Fork，并把本地分支与 `origin/fix-readme` 关联。以后继续修改这个任务时，提交后普通 Push 就沿这条关联上传。这里不需要使用“发布到 GitHub（Publish to GitHub）”再创建一个仓库。

“上游分支”指本地分支跟踪的远程分支，本例是 `origin/fix-readme`；它与名为 `upstream` 的远程连接不是同一件事。自己的修改分支可以跟踪自己的 Fork，同时向原仓库提出 PR。

在浏览器刷新自己的 Fork，选择 `fix-readme`，确认 README 的拼写和最新提交说明已经更新。这两处内容都对得上，才能说明刚才的本地提交已传到预期分支。

页面可能出现 **Compare & pull request** 提示，点击它进入比较页面。没有提示时，打开原仓库的 `Pull requests → New pull request`，再点击 **compare across forks**，让页面能够选择不同仓库里的分支。

比较页面要核对四个字段：

| 页面字段 | 本例应选择什么 | 它决定什么 |
| --- | --- | --- |
| `base repository` | 原仓库 `course-team/project-notes` | 希望修改进入哪个仓库 |
| `base` | 原仓库的 `main` | 希望修改进入哪条分支 |
| `head repository` 或 `head fork` | 自己的 `your-account/project-notes` | 修改来自哪份 Fork |
| `compare` | 自己的 `fix-readme` | 哪条分支包含这次修改 |

可以把这组选择读成：“请把我的 Fork 中 `fix-readme` 的修改，合并到原仓库的 `main`。”如果两边仓库都选成自己的账号，请求只会面向自己的仓库，原项目维护者不会因此收到贡献；若把 `compare` 选成尚未修改的 `main`，也可能根本没有差异。

再对照官方比较页面，按左边目标、右边来源读这四个字段：

![GitHub 官方跨 Fork 比较页面中的 base 与 head 选择](../images/10_official_pr_base_head.png)

图里的目标是 `octo-org/hello-world`，来源是 `octocat/hello-world`，两条分支都叫 `main`；本课按上表选择自己的 `fix-readme`，不要照抄截图名字。`Able to merge` 表示所选版本可以自动合并，还不代表 PR 已创建、检查已通过或维护者已批准。

确认页面下方的提交与文件差异：本例应只涉及 `README.md` 的一处拼写。如果出现整个笔记文件、无关配置或其他任务的提交，先核对起点与四个字段，回到本地查看历史，弄清这些内容从哪里来。不要为了消除异常差异反复创建 PR。

## 让维护者知道为什么改，以及检查过什么

PR 把来源、目标、文件差异和讨论放在同一个页面，让有权限的维护者审查。第六篇的 Pull 操作则把远端提交接入本地当前分支，不会替你向维护者提交请求。

确认比较范围正确后，点击 **Create pull request** 进入填写页面。如果项目提供 PR 模板，按模板填写；没有模板时，可以用短标题和几段说明，把问题、改动与验证联系起来。例如：

```text
标题：修正 README 中 VS Code 的拼写

README 的工具安装说明将编辑器名称写成了“VS Cdoe”，
与文中的官方下载链接和后续章节使用的名称不一致。

本次将该处改为“VS Code”，只修改 README 这一处文字。

验证：已逐行查看差异，并在 VS Code 的 Markdown 预览中
检查该段文字及原有链接。没有执行程序测试。
```

这里的验证说明对应一处文档修正。只有实际做过检查，才这样填写；如果改的是程序行为，还需要按贡献指南说明运行了什么测试、得到什么结果。“已经修复所有问题”不能让维护者判断具体改了哪里。

提交前再读一遍标题、说明和差异，准备好接受审查时点击 **Create Pull Request**。创建后，页面应位于原仓库的 `Pull requests` 中，显示来自自己的 `fix-readme`。再打开 **Files changed**，确认呈现的仍是计划中的那处修改。出现 PR 编号只证明请求已建立，不表示原项目已经采用它。

有权限的维护者会检查文件差异，也可能要求调整文字或补充验证。若需要修订，回到同一个本地 `fix-readme` 分支，修改、暂存、提交，再向自己的 `origin` 推送；已有 PR 会随来源分支更新，不必为同一项修订新建请求。

最终是否合并，由原仓库中有相应权限的人决定。页面上的检查任务、审查意见或分支保护要求可能阻止合并，应阅读具体状态再处理。维护者完成合并后，PR 才会显示 `Merged`；`Closed` 也可能表示关闭而没有合并。向原仓库发出请求，不会让你获得它的 Merge 权限。

## 原仓库更新后，分两步同步 Fork 和本地

即使 PR 已经合并，自己的 Fork 和电脑上的文件也不会自动跟着原仓库更新。以后开始下一项修改前，先让默认分支取得原项目的新提交，再从它建立新的任务分支。

本段采用一个明确起点：修改始终提交在 `fix-readme`，自己的 Fork 默认分支和本地 `main` 没有额外的独立提交，VS Code 工作区干净。

先在浏览器打开**自己的 Fork 首页**，选择默认分支 `main`，点击文件列表上方的 **Sync fork**。读提示中的原仓库和待接入提交，确认来源正确，再点击 **Update branch**。完成后，Fork 的这个分支会接入原仓库更新；若界面表示已经最新，就无需重复更新。

这个入口在官方图中位于文件列表上方右侧：

![GitHub 官方 Fork 页面中的 Sync fork 入口](../images/10_official_sync_fork.png)

橙框中的 Sync fork 是更新云端副本的入口。左侧 `commits behind` 描述当前分支落后于原仓库的状态；图里的 `4891` 和 `github/docs:main` 只是官方案例，自己的数量与来源要另行核对。

接着回到 VS Code：

1. 确认两组更改列表为空，从左下角分支入口切换到本地 `main`。
2. 在源代码管理选择“更多操作 → 拉取（Pull）”，从已有的 `origin/main` 接入更新。
3. 查看提交历史和文件，核对刚才在 Fork 中看到的新提交是否已进入本地。

顺着这两步看，变化先从原仓库进入 GitHub 上的 Fork，再从 Fork 进入本地。只执行本地 Pull，只能取得 `origin` 所指向的 Fork 已有的提交；如果 Fork 还停在旧版本，本地 Pull 不会顺便去原仓库替它同步。

GitHub 的 **Sync fork** 与 VS Code 的 **Sync Changes** 也处理不同位置：前者接入原仓库对 Fork 的更新，后者按当前本地分支的跟踪关系先拉取再推送。仅因为按钮都有“同步”，不能交换使用。

如果网页同步提示冲突，或者本地 `main` 已有自己的独立提交，就不再满足本段的顺序起点。保留现有提交与文件，先查看历史，按[合并分支与解决冲突](./08_合并分支与解决冲突.md)判断怎样整合。若 Pull 提示本地修改会被覆盖，先处理那些尚未提交的修改，不为完成同步直接点丢弃。

## 小练习：请求会送到哪里

下面是给定记录，只判断选择与说明，不需要建立真实 PR。

原仓库是 `course-team/project-notes`，贡献指南要求文档修改进入 `main`。你已克隆自己的 Fork `your-account/project-notes`，从同步过的本地 `main` 建立 `fix-readme`，提交并发布了一处 README 拼写修改。自己的 Fork 默认分支尚未包含这次修改。

1. 比较页面有三组候选，哪一组会把这次修改提交给原项目审查？其余两组哪里不符？

   | 候选 | base 仓库与分支 | head 仓库与 compare 分支 |
   | --- | --- | --- |
   | A | `your-account/project-notes` 的 `main` | `your-account/project-notes` 的 `fix-readme` |
   | B | `course-team/project-notes` 的 `main` | `your-account/project-notes` 的 `fix-readme` |
   | C | `course-team/project-notes` 的 `main` | `your-account/project-notes` 的 `main` |

2. 你确实查看了 README 差异和 Markdown 预览，没有执行程序测试。草稿说明只有“修复问题，测试通过”。将它改成两三句，让维护者能判断改动与检查范围。
3. 原项目后来增加一个提交；你只在 VS Code 的本地 `main` 执行 Pull，自己的 Fork 还没有同步。能否据此断定本地已包含原项目最新提交？还缺哪一步？

### 参考结果与解释

1. 选 B。目标是原仓库的 `main`，来源是自己的 Fork 中包含改动的 `fix-readme`。A 面向自己的仓库，不是向原项目贡献；C 比较的是尚未包含这次修改的 Fork 默认分支。
2. 可以写：“README 将 `VS Code` 写成了 `VS Cdoe`，本次修正这一处拼写。已查看差异并检查 Markdown 预览，没有执行程序测试。”它明确了问题、文件范围和实际检查，比没有依据的“测试通过”更有用。
3. 不能。普通 Pull 的来源是自己的 `origin`，这里指 Fork。应先在 Fork 默认分支执行 `Sync fork → Update branch`，确认云端副本取得原项目的新提交，再在干净、没有独立提交的本地 `main` 拉取并核对历史。

## 扩展资料

| 资料 | 获取位置 | 查询日期 | 用途 |
| --- | --- | --- | --- |
| GitHub 官方 Fork 说明 | [Fork a repository](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/fork-a-repo)；[固定版本](https://github.com/github/docs/blob/2bd66de8cea336061c9ea060c9b37385136e6ab3/content/pull-requests/how-tos/work-with-forks/fork-a-repo.md) | 2026-10-04 | 核对 Fork 按钮、Owner、默认分支选择、Create fork 与克隆自己的副本 |
| GitHub 官方跨 Fork PR 说明 | [Creating a pull request from a fork](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork)；[固定版本](https://github.com/github/docs/blob/2bd66de8cea336061c9ea060c9b37385136e6ab3/content/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork.md) | 2026-10-04 | 核对 compare across forks、base、head、compare 和创建步骤；按钮与标题说明同时核对同一提交的 `data/reusables/repositories/` 源文 |
| GitHub 官方 PR 说明与审查流程 | [帮助他人审查改动](https://docs.github.com/en/pull-requests/concepts/helping-others-review-your-changes)；[创建与继续更新 PR](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request)；[合并要求](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-a-pull-request) | 2026-10-04 | 核对说明中的问题背景、自查、同一来源分支追加提交，以及检查与审查可能阻止合并；源码固定提交同上 |
| GitHub 官方 Fork 同步与远程说明 | [Syncing a fork](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/syncing-a-fork)；[配置原仓库连接](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/configuring-a-remote-repository-for-a-fork) | 2026-10-04 | 核对网页 Sync fork、Update branch、冲突边界与 origin/upstream 的常见安排；源码固定提交 `2bd66de8cea336061c9ea060c9b37385136e6ab3` |
| Microsoft / VS Code 官方远程操作说明 | [Working with repositories and remotes](https://code.visualstudio.com/docs/sourcecontrol/repos-remotes)；[固定版本](https://github.com/microsoft/vscode-docs/blob/35e82eeecd596e95917037b296b1c83fb4a6be64/docs/sourcecontrol/repos-remotes.md) | 2026-10-04 | 核对内置克隆、添加远程、发布分支、跟踪关系与 Pull/Push；PR 主线使用浏览器 |
| GitHub 官方真实配图 | [Fork 按钮](https://github.com/github/docs/blob/2bd66de8cea336061c9ea060c9b37385136e6ab3/assets/images/help/repository/fork-button.png)、[base/head 选择](https://github.com/github/docs/blob/2bd66de8cea336061c9ea060c9b37385136e6ab3/assets/images/help/pull_requests/choose-head-fork-compare-branch.png)、[Sync fork 入口](https://github.com/github/docs/blob/2bd66de8cea336061c9ea060c9b37385136e6ab3/assets/images/help/repository/sync-fork-dropdown.png)；来源页为上方对应官方文档 | 固定提交 `2bd66de`，2026-10-04 获取 | 辨认三个网页入口；示例账号与分支不同于本课，原图未改动。署名 GitHub，许可见 [CC BY 4.0 声明](https://github.com/github/docs/blob/2bd66de8cea336061c9ea060c9b37385136e6ab3/README.md#license) |

## 下一篇

现在一处修改可以从本地分支送到自己的 Fork，再交给原项目审查。如果你发现的是运行问题，还不能确定应该改哪段代码，就先把现象、环境与复现过程描述清楚。继续读[用 Issue 描述问题与有效提问](./11_用Issue描述问题与有效提问.md)。
