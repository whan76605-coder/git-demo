# GitHub 使用笔记

### git 说明

git 本质是一个创建存档/仓库/项目的一个工具，用这个可以像创建游戏存档一样创建仓库。

Terminal清屏命令为`cls`。

### 流程

在GitHub上建立仓库，本地建立文件夹，里面写好代码，然后点击git模块分支，初始化仓库，选择要提交本地的文档，命名本次提交指令的名字然后`Commit`提交，如果要提交到GitHub上需要push，本地Commit和push可能不同步，记得同步push。

push需要开魔法，指定git代理端口，我的是127.0.0.1：7897，clash verge 自动的混合端口。

### 查看提交记录

如果要查看当前仓库的**提交记录**的话，通过Terminal的命令`git log`，

这个日志上会出现唯一标识，这个可以用来回滚，

看完log页面，需要退出这个界面，按键盘`q`就好了。

### 修改GitHub上仓库的名字

在GitHub上打开仓库，右上有settings，可以修改仓库名字。

但是改完名字之后需要本地的仓库同步一下地址信息，不然后续push不上去。

在Terminal里面输入指令：
`git remote set-url origin https://github.com/你的用户名/新仓库名.git`

检验是否更新成功，输入指令：

`git remote -v`

出现新的push地址和fetch地址。

### 当然可以在GitHub上先建立仓库，然后提交文档，最稳的方法

点击 `+` 新建仓库。

### settings里的一些说明

#### 一、

**General-Repository name**：很明显，重命名。

​	**Template repository**：是否确定为模板，后面协作或者再创建仓库的时候可以直接套用这个模板，分支一样。

#### 二、

**Default branch**：仓库代码页面默认展示该分支的文件，发起合并时，默认的 “合并目标”，执行 `git clone <地址>` 后，本地自动生成并切换到该分支，对于个人项目或普通开发，保持 **`main`** 即可。

#### 三、

**Releases-Enable release immutability **：防止被篡改，项目正式成熟了可以开启。

#### 四、

**Social preview**：社交预览，当你把仓库链接分享到微信、微博、Twitter/X、Discord 等平台时，会显示的卡片封面图

​	**Download template**：下载官方模板，方便你按规范制作预览图，必须是 **2:1 宽高比**

​	**edit**：编辑按钮，点击即可上传 / 更换预览图

#### 五、

**Features**：GitHub用于控制是否启用 **Wiki（维基文档）** 功能及编辑权限。

​	**Wiki** ：是独立于代码仓库的文档空间，用于存放项目说明、开发手册、使用教程等。需要详细文档的开源项目 / 团队协作；禁用后则隐藏 Wiki 入口。

​		**Restrict editing to collaborators only**：限制 Wiki 的编辑权限，仅允许**协作者**（Collaborators）编辑。

​	**Issues** ：开启后，仓库会启用「议题」功能，相当于一个轻量的**任务 / BUG / 需求跟踪系统**。可以用来记录 Bug 反馈、功能需求、待办任务、问题讨论等。用来跟踪项目进度、收集用户反馈。

​		**「Set up templates」**：设置议题模板，给提交 Issue 的用户预设标准化的填写模板，避免无效反馈，提高沟通效率。

​	**Sponsorships**（赞助）：总开关，勾选后启用仓库的赞助功能。

​		**「Set up sponsor button」**：点击后可配置赞助链接，支持绑定 **GitHub Sponsors** 官方打赏，或支付宝、微信、Patreon 等第三方赞助渠道。

​	**Preserve this repository **：关联 GitHub Archive Program（GitHub 存档计划），是开源代码的「千年备份」功能。

​	**Discussions** ：勾选后，仓库会启用 Discussions 模块；不勾选则隐藏该入口。

​		**「Set up discussions」**：点击后可快速配置讨论分类、类别模板，让社区讨论更规范。

​	**Projects**：GitHub Projects 是一个**轻量项目管理工具**，相当于一个可自定义的看板（类似 Trello、飞书项目），用来跟踪任务、管理开发进度。

​	**Pull requests**：合并请求，简称 PR。

​		**Creation allowed by: All users**： 所有能看到仓库的用户都可以发起 PR。

​		**Collaborators only**：仅仓库协作者可发起 PR。

#### 六、

**Pull Requests**：合并请求控制页面，基本用不到。。

#### 七、

**Commits**： 提交相关的权限设置。

​	**Require contributors to sign off on web-based commits** ：强制要求贡献者在 GitHub 网页端提交代码时，**签署 DCO（开发者原创声明）**

​	**Allow comments on individual commits**：允许所有能查看仓库的用户，对**单条 Git 提交记录**添加评论。

#### 八、

**Archives**：归档，核心是控制 **Git LFS（大文件存储）** 文件是否包含在仓库的下载归档中。

​	Git LFS 是 Git 的大文件存储扩展，用来解决 Git 不适合管理大文件（如视频、模型、数据集、二进制文件）的问题：普通 Git 会把大文件完整存在仓库里，导致仓库体积臃肿、克隆极慢；Git LFS 只在仓库里存大文件的**指针**，真实文件存在 GitHub 的远程存储服务器上。

​	**Include Git LFS objects in archives**：勾选后，当用户下载仓库的 ZIP 归档（比如点击 `Code → Download ZIP`）时，会**把 Git LFS 管理的大文件一起打包进 ZIP**；不勾选则 ZIP 里只有指针文件，没有真实大文件。

#### 九、

**Pushes**：用于控制单次 `git push` 操作能更新的**分支（Branch）和标签（Tag）数量**。

​	**Limit how many branches and tags can be updated in a single push**：当你勾选并设置数值后，**单次 `push` 操作若试图修改超过该数量的分支 / 标签**，GitHub 服务器会直接**拒绝**这次推送。

#### 十、

**Issues**： 议题模块的**自动关闭功能**设置。

​	**Auto-close issues with merged linked pull requests**：当关联的合并请求（PR）被合并时，自动关闭对应的议题（Issue）。

#### 十一、

**Danger Zone**：危险区

​	**Change repository visibility**：切换仓库可见性（public 公开， private 私有）

​	**Disable branch protection rules**：关闭分支保护规则，会直接移除 main 等分支的所有保护，任何人可直接强制推送主分支

​	**Transfer ownership**：转移仓库所有权，无法自行恢复

​	**Archive this repository**：归档仓库（设为只读），冻结所有开发活动

​	**Delete this repository**：删除仓库

