# 服务器端的java应用

java发展到现在，因为版权命名问题，逐步过渡到 ECMA、 ECMAScript的叫法，标准化工作慢慢的剥离某商业公司，由业界共同指定，新的 java script 标准称呼是 ECMAScript 了。

java对面向对象编程最大的贡献就是完美且方便的实现“接口”这个抽象概念的落地，继80年代的 C++ Corba 对象共享之后，java开发者可以自由的配置包来对接口编程，很简单就可以实现逻辑分离：抽象和实体的分离，接口与实现的分离，数据与呈现的分离，逻辑与控制的分离等等。

java在客户端（前端）的使用，主要是浏览器展现网页的java script。在实现浏览器与用户交互的过程中，引入了一个重要的 XMLHttpRequest 对象，来实现异步的与服务器（后端）交换数据。

随着前端JavaScript开发的盛行，很多套路化的操作，被封装出了各种框架，其中 jQuery 框架可以大大简化 java script 的开发，AJAX 框架在浏览器端异步数据与呈现的分离，其封装的异步控制接口简单易用。前端的其它流行框架还有如 vue、bootstrap 等。

Node.js 利用了可以在浏览器之外运行的 V8 JavaScript 引擎（Google Chrome 的内核），封装为组件的方式，利用异步IO处理的便利，跨界到服务器端实现功能的组件化开发。

由此衍生出的 npm 仓库开源包可以实现常见的所有开发功能，生态系统越来越完善。

随着npm相关开发在服务器端盛行，本来是作为客户端设计用的java script，随着各种框架的发展，在服务器端开发也非常方便了，跟早期的java语言开发LAMP相比，门槛越来越低，开枝散叶发展很快。

对语言运行的引擎来说，如果说 java 在服务器端的运行速度和标准依赖 jdk 的发展，那么 java script 在服务器端运行的速度和标准依赖 google V8 的发展，在手机端特殊一些，安卓设备本地运行使用 java，客户端框架用 HTML 5 实现数据、处理、呈现的逻辑分离。

## 从框架到架构

在java语言中，灵魂是接口分离，所以在语言基础上的接口框架封装，大量的实践了“模型-视图-控制器”MVC设计模式

    MVC 设计架构 https://docs.microsoft.com/zh-cn/aspnet/core/mvc/overview?view=aspnetcore-2.2#mvc-pattern

    领域驱动设计 https://www.yuque.com/liberty/rf322x

对 tomcat 来说，web 容器化部署就是把 将war包放置到webapps目录下，从而实现网页的自动发布。

对项目开发来说，不同的CI流程，用各级子目录目录来对应不同的功能

    一个基于 DDD 领域驱动设计的项目目录结构

    app
    ├── common
    │   └── adapter     # 外部服务调用
    ├── core
    │   ├── entity      # 核心模型，实现业务行为
    │   ├── event       # 异步事件定义，以及消费，串联业务
    │   ├── service     # 核心业务逻辑
    │   └── util
    ├── repository
    │   └── model      # ORM 模型，数据定义
    ├── port
    │   └── controller # HTTP Controller
    ├── schedule       # 定时任务
    └── test           # 单测

    目录结构强约束的基于koa的框架Egg https://cnodejs.org/topic/580a6a7e541dfb7b50f40a60

### 一个项目的开发框架搭建

    作者：知乎用户
    链接：https://www.zhihu.com/question/50526101/answer/144976947
    来源：知乎
    著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。

    用koa2也干过类似的东西：目录结构也是约定好routers, apis, services, middlewares等，也集成了http://socket.io的“路由”，所有service挂在在ctx上，然后ctx.$serviceName可以调用service，就一个json用于配置路由和中间件，使用者初始化完可以直接开始写逻辑，然后配置一下路由就行了搞定，有几个默认中间件比如parser，jwt等，parser也是像egg里面那样exports = require('koa-parser')的 2333，jwt的话自己用jsonwebtoken简单的写了一下，因为koa-jwt的2.x版本貌似有问题永不了...，也可以自行添加中间件module.exports = async midw(ctx, next) => {...}，“框架”会通过名字去自动加载内置一些的全局函数和对象：比如生成uuid的UUID()；NOW()获取当前时间戳；DB用来调用数据库，DB上又挂载了集合对象，不管在哪儿都可以DB.User.find()；自定义异常AppError；配置CONF；requireDir用于require多层目录异常之类的按照koa文档的try{ await next(); }catch(e){ ctx.body = {xxx} }在catch语句中自己写个统一的返回格式，自己封装一个异常类就统一搞定，返回值也是弄了个ctx.OK(data)统一返回格式模板渲染和日志单元测试就没做，因为前后端分离，后端基本只返回json和小公司野蛮开发习惯。不过基本都有成熟的第三方库，整合进去作为“框架”的一部分也不算麻烦，最后还然后加了eslint来规范编码不过我就没有重写koa(水平太菜)，只是把koa和一些常用中间件预装好，把项目结构和“框架”的基础设施放进去，在入口文件做一些初始化工作，目录建好放在公司内网的git上让人克隆着用，内容大概就上面那些，功能相对egg来说还是少很多的，称不上什么“框架”

## jQuery

## Node.js

Node.js 是 JavaScript 的运行时环境，允许在服务器端运行 JS 代码。简单说就是前端开发人员可以干后端开发的活了。

    https://nodejs.org/
        https://node.org.cn

    注意 https://nodejs.cn/ 是个假的
    https://www.zhihu.com/column/eggjs

官方页面的安装建议是优先 [使用 nvm 多版本切换工具] 安装 node，nvm 安装的包所有版本都装在 ~/.nvm/ 下，属于用户目录。执行 `npm install -g` 永远不需要 sudo，既安全又省心。

国内在这个页面安装 nvm，然后用 nvm 安装 node：

    # 先安装 [使用 nvm 多版本切换工具]

    # 安装只需要写明主要版本，会自动选择最新
    $ node install 24

也可单独下载安装 node + npm，不推荐这样，反而更麻烦：

    node 安装包 https://registry.npmmirror.com/binary.html?path=node/latest/

    npm 安装包一般不需要单独安装 https://registry.npmmirror.com/binary.html?path=node/npm/

查看版本

    node -v

    npm -v

    nvm list

不要系统级安装软件：

    当你执行 `sudo npm install -g xxx` 时，文件会被写入 /usr/lib/node_modules。

    这不仅需要 sudo 密码，而且一旦某个全局包出错，可能导致整个系统级 Node 目录权限混乱，甚至让你无法正常使用系统自带的工具。

升级

    # 升级 nvm 再次执行安装脚本即可

    # 升级 nvm 安装的 node
    #  先确认你目前在用什么版本
    node -v
    npm -v
    #  安装最新的 LTS 稳定版，推荐
    nvm install --lts

        # 或指定为你需要的版本号
        nvm install 22.14.0
        nvm use 22.14.0   # 切换到你要的版本号

    # 升级软件包，之前是安装过 npm install -g @openai/codex
    npm update -g @openai/codex

### 配置 npm 国内源

npm 默认镜像源是 <https://registry.npmjs.org/>，在国内访问可能会比较慢。

后来，淘宝做了一个镜像网站（npmmirror）以便国内开发者使用。使用 npm config 命令可以设置镜像源：

    $ npm config set registry https://registry.npmmirror.com/

    $ npm config get registry
    https://registry.npmmirror.com

        # 要是推送还得切换回官方源
        # npm config set registry https://registry.npmjs.org/

nrm（NPM registry manager）是 npm 的镜像源管理工具之一。

省事点，编辑你的 .bashrc 文件，添加如下内容：

```bash
# nvm 只用于快速安装 Node.js
export NVM_NODEJS_ORG_MIRROR="https://npmmirror.com/mirrors/node"

# 加速 npm 所有普通包的下载
export NPM_CONFIG_REGISTRY="https://registry.npmmirror.com"

# 有些 npm 包需要单独设置，比如 Hermes Agent 编译安装桌面版
# node-gyp (依赖：disturl)用于编译原生模块，加速 Node.js 源码和头文件的下载
export npm_config_disturl="https://npmmirror.com/mirrors/node/"
# Electron 镜像：加速 Electron 预编译二进制文件的下载（注意：不带末尾斜杠）
export ELECTRON_MIRROR="https://npmmirror.com/mirrors/electron/"

```

### 包管理工具 npm/npx Yarn

Node.js 的标准做法：项目级依赖 + 可选 Node 版本管理。每个项目天然就可以拥有独立的“环境”，不需要像 Python 那样额外创建虚拟环境。

npm：是 node.js 包管理器，主要用于安装、更新、卸载和管理依赖，它不能直接执行包，侧重于管理包。

可传统方式（全局安装）：

    $ npm install -g create-react-app
    $ create-react-app my-app

npx：由 npm（Node 包管理器）提供的命令行工具，用于直接运行 Node.js 包中的命令，而无需全局安装，避免全局安装带来的环境污染，解决版本冲突问题。

    # 使用 npx（无需安装）：
    $ npx create-react-app my-app

项目级安装你的包：

    $ cd your_project

    $ npm init -y   # 生成 package.json

    # 安装你的包，npm 自动就装在项目内的目录：
    #    包安装在当前项目的 node_modules/ 下。
    #    可执行命令放在 node_modules/.bin/ 中。
    #    这些依赖不会影响全局环境，也不被其他项目干扰。
    #
    $ npm install express          # 生产依赖
    $ npm install --save-dev jest  # 开发依赖

    # 使用你安装的包

    写代码里：require('express') 或 import 自动找本地的 node_modules。

    运行本地命令：

        # 执行项目内的 jest
        npx jest

        # 或定义在 package.json 的 scripts 里：
        npm run test

    直接运行脚本：node your-script.js

#### npm 安装包默认不执行后处理脚本

    https://juejin.cn/post/7655309559436181542

当你执行 `npm install`，npm 不只是下载文件，它还会自动执行包里的生命周期脚本。package.json 里声明的 preinstall、install、postinstall，npm 都会自动跑。

很多包用这些脚本来编译原生模块、下载二进制资源、做环境初始化。比如 node-sass 要编译 C++ addon，sharp 要下载预编译的二进制，不跑脚本这些包根本没法用。

npm V12 进行了一个"史上最大安全变更"：安装脚本以后不会自动执行，必须手动批准。

    JavaScript 生态里超过 72% 的供应链攻击，都是通过安装脚本植入恶意代码实现的。

    这不只是理论上的风险。 2025 年 9 月npm 投毒事件：朝鲜黑客组织 Sapphire Slet 利用被劫持的 npm 维护者账号，在恶意包里植入后门，通过 postinstall 脚本收集开发者的 credentials。这波攻击影响了超过 140 个 npm 包。

变更有三条，每条都是硬改：

第一条，allowScripts 默认关闭。

    这是最核心的变更。以后 npm install 不会再自动跑 preinstall、install、postinstall 脚本，包括 node-gyp 触发的隐式编译。

    也就是说，如果你的项目依赖 node-sass、sharp、canvas 这类需要编译原生模块的包，升级到 npm v12 之后，这些包装上了但没法用，因为编译脚本不跑了。

第二条，allow-git 默认值变成 none。

    以前你可以直接在 package.json 里写 "dependencies": { "some-lib": "github:username/repo" }，npm 会去 Git 拉代码。v12 之后这条路默认封死，必须显式开启。

第三条，远程 URL 依赖也砍了。

    "some-lib": "https://some-cdn.com/file.tgz" 这种直接下载 tarball 的方式，v12 也不认了。所有包必须来自官方 registry。

这三个变更加在一起，就是把 npm 变成一个默认不信任任何东西的包管理器。想让什么东西跑，必须说清楚为什么信任它。

先跑这个命令看看自己项目里有哪些包有安装脚本：

    npm approve-scripts --allow-scripts-pending

如果输出了某些包，然后你需要一个个决定：信任还是不信任。

    # 批准某个包的脚本
    npm approve-scripts <package-name>

    # 拒绝某个包的脚本
    npm deny-scripts <package-name>

批准的结果会写进 package.json，这个配置是项目级别的，意味着你的同事拉代码之后，npm 会自动识别哪些脚本是被批准过的。

如果需要系统级信任，需要在 ~/.npmrc 中显式添加：

    allow-scripts=@anthropic-ai/claude-code

### 包管理工具 pnpm 代替 npm

npm / pnpm / yarn：管理项目依赖包（根据 package.json 下载 React、Vite 这些库）。

    竞品 Yarn：一款新的JavaScript包管理工具。

        如何在 Fedora 38/37/36 Linux 上安装 Yarn
            https://www.linuxcapable.com/how-to-install-yarn-on-fedora-linux/

传统包管理器的问题

    想象一下，你参与了公司 10 个不同的前端项目，每个项目都依赖了 lodash@4.17.21。使用 npm 或 yarn，这个 lodash 包会被完整地下载和存储 10 次，在你电脑的 10 个不同的 node_modules 文件夹里。这造成了巨大的磁盘空间浪费。

pnpm 的革命性方案：内容可寻址存储与硬链接

    全局存储：当你安装一个包时，pnpm 会将其内容存储在一个全局的、单一版本的仓库中（通常位于 ~/.pnpm-store）。
    硬链接：在你项目的 node_modules 中，pnpm 不会复制包的完整文件，而是创建指向全局存储中那些文件的硬链接。你可以把硬链接理解为一个"高级的快捷方式"，它和原文件共享同一份磁盘数据。

    符号链接组织：为了保持 node_modules 的扁平化结构（便于 require 语句工作），pnpm 会创建一套精密的符号链接（软链接）来组织依赖树。

通过这个机制，无论你有多少项目依赖同一个包，这个包在物理磁盘上都只保存一份。

    全局仓库：~/.pnpm-store 目录

    项目仓库：项目目录下的 .pmpm 目录

#### 安装使用

安装有多种方式：

    # 使用 npm 安装
    npm install -g pnpm

    # macOS/Linux
    curl -fsSL https://get.pnpm.io/install.sh | sh -

    # Windows (PowerShell)
    iwr https://get.pnpm.io/install.ps1 -useb | iex

    pnpm --version

安装后是全局生效的，无论哪个 node.js 版本都使用它，依赖包也会用硬链接解决空间占用问题。

1、项目初始化项目创建包依赖文件 package.json 文件

    pnpm init -y

2、安装依赖包

pnpm 的安装命令是 pnpm add <package-name>，相当于 npm install <package-name>。

    # 安装所有依赖
    pnpm install

    # 添加依赖包
    pnpm add <package-name>

    # 添加开发依赖
    pnpm add -D <package-name>

    # 添加全局包
    pnpm add -g <package-name>

    # 安装指定版本
    pnpm add <package-name>@<version>

更新依赖

    # 更新所有依赖
    pnpm update

    # 更新指定包
    pnpm update <package-name>

    # 更新到最新版本(忽略 package.json 中的版本范围)
    pnpm update --latest
    删除依赖
    pnpm remove <package-name>

3、运行脚本

    # 运行 package.json 中定义的脚本
    pnpm run <script-name>
    # 一些常见的简写
    pnpm start
    pnpm test
    pnpm build

#### 配置文件

在项目根目录创建 .npmrc 文件可以自定义 pnpm 的行为：

    常用配置示例
    # 设置国内镜像源(淘宝)
    registry=https://registry.npmmirror.com

    # 自动安装 peer dependencies
    auto-install-peers=true

    # 严格模式
    strict-peer-dependencies=true

    # shamefully-hoist(提升依赖,兼容某些工具)
    shamefully-hoist=true

    # 指定 node_modules 目录结构
    node-linker=hoisted

    # 设置存储目录
    store-dir=~/.pnpm-store

查看当前配置

    pnpm config list

设置配置项:

    pnpm config set <key> <value>

## 使用 nvm 多版本切换工具

允许你在电脑上同时安装多个 node.js 版本，通过 nvm 进行切换使用。经常用于项目目录下自己建立一个 node.js 环境，执行项目会非常方便，不会干扰系统。

    https://github.com/nvm-sh/nvm

    Windows 下的竞品 https://github.com/coreybutler/nvm-windows

nvm 与 npm 的关系：

    nvm（选 Node 版本）
    └── Node.js（每个版本自带一份 npm）
            └── 项目里的包管理器（npm / pnpm / yarn 选一个）
                └── 下载项目依赖

注意 nvm 下没有全局概念了，只有你当前选定版本的全局这个概念：

    每个 Node 版本都是隔离的目录，你安装软件也是在这个版本目录下的。比如当你用 nvm use 26 切到 Node 26 时，npm 也跟着变成 Node 26 捆绑的那个版本。

    使用 lts、default、27 等标签，其实只是指向某个 node 版本的目录。

    pnpm 和 yarn 是独立安装的第三方工具，它们可以跨 Node 版本存在——你可以在 nvm 的不同 Node 版本下都用同一个 pnpm，也可以让 Corepack 按项目要求自动切换 pnpm 版本。

所以你安装的软件只存在于某个版本的目录下，如果想升级 node 后继续使用，必须执行一次迁移命令：

    # 假设原来你安装的 node 版本是 v26.14.0，现在你想升级到 v26.15.0
    # 其实 nvm 管理的 node 不存在升级这个概念，就是你再安装一个指定版本，然后设置 default 别名给他，作为默认执行 node 时的版本，原版本需要你手动删除否则继续存在。
    nvm install v26.15.0
    nvm alias default v26.15.0

    # 原版本下安装的软件想继续使用，显式迁移即可
    # 1. 先切换到目标版本（新版本）
    nvm use v26.15.0
    # 2. 然后从旧版本 v26.14.0 迁移全局包到当前版本
    nvm reinstall-packages v26.14.0

    # 或者在安装新版本时一并迁移
    nvm install v26.15.0 --reinstall-packages-from=v26.14.0

安装 nvm

    https://nodejs.org/zh-cn/download 有安装命令执行即可

    $ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

    $ \. "$HOME/.nvm/nvm.sh"

其实下载源代码即可安装，它完全使用 bash 脚本提供的 node 管理相关功能

    $ git clone https://github.com/nvm-sh/nvm.git ~/.nvm

    $ cd ~/.nvm
    $ git checkout v0.40.3

    确认 ~/.nvm/nvm.sh 存在

    将以下内容追加到你的 shell 配置文件中（~/.bashrc、~/.bash_profile 或 ~/.zshrc，取决于你使用的 Shell）：

        # nvm
        export NVM_DIR="$HOME/.nvm"
        [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
        [ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"

配置 nvm 国内源

    # 清华源 https://mirrors.tuna.tsinghua.edu.cn/help/nodejs-release/
    # echo 'export NVM_NODEJS_ORG_MIRROR=https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/' >> ~/.bashrc

    # 淘宝源 https://npmmirror.com/
    $ echo 'export NVM_NODEJS_ORG_MIRROR=https://npmmirror.com/mirrors/node' >> ~/.bashrc

    # 也可以用命令配置，但这样仅当前会话有效
    nvm node_mirror https://npmmirror.com/mirrors/node/

然后才可以安装指定 node 版本：

    # 可以同时安装多个版本的 node，版本号模糊会默认用最新版本号替换
    $ nvm install 22
    $ nvm install 24

    # 列出已安装node版本
    $ nvm ls
        v22.22.3
    ->  v24.15.0

    # 使用 Node.js 版本 22
    $ nvm use 22

    执行 `nvm use` 后，当前终端窗口的 Node.js 版本就切换了，后续任何命令都会在这个新版本下运行

        # 执行你的脚本或包
        $ node your-script.js

    # 也可以锁定执行 node 命令时默认使用的版本
    $ nvm alias default 24.15.0

    # 查看当前使用的版本
    nvm current

    # 卸载特定版本
    nvm uninstall 16.20.1

日常小版本升级场景，其实就是在新版本里把之前版本安装过的软件包迁移过来：

    $ nvm use 22.22.2

    $ nvm reinstall-packages 22.20.0

注意：nvm 迁移内部执行的是裸 npm install -g --quiet(nvm.sh:4674),而 npm 11.16+ 会拦截 claude 的 postinstall 脚本执行——不带 --allow-scripts 就装不进去。详见章节 [npm 安装包默认不执行后处理脚本]。

### 别名：node default current

为了多版本并行，引入了几个概念，注意区分：

'node'别名

    node 是 nvm 内置的别名，永远指向 nvm 所知道的最新版本 Node.js。

    `nvm install node` 时，nvm 会安装当前最新的 Node 版本，node 别名指向该版本

'default' 别名

    default 是用户自定义的别名，用来指定新开的终端默认使用哪个 Node 版本。

    它不会自动更新，除非你手动设置。

    如果你从未设置过 default，它可能不存在（或指向系统 Node）。

    # 指定版本
    nvm alias default v24.0.2

    # 取消设置
    nvm unalias default

'current' 别名

    当前使用的 node 版本

运行 `node` 命令时执行的是哪个版本？

    这取决于当前 shell 会话中 nvm 激活的是哪个版本，而不是 default 或 node 别名本身。

    当你打开一个新终端时，nvm 会尝试使用 default 别名指向的版本（如果设置了），并把它加入 PATH。

    如果你在当前终端执行了 nvm use <版本>，那么当前终端就会切换到这个版本，覆盖 default 的设置。

    如果你执行了 nvm install node，只是安装了一个新版本，并更新了 node 别名，但不会自动切换当前会话的 Node 版本。当前终端仍然使用之前的版本（或者 default 版本），除非你手动执行 `nvm use node`。

### lts 版本概念

为方便日常切换使用不同时期的大版本，引入了 lts 版本概念，每个大版本一个代号

    # 安装最新 LTS 版本的 Node.js，其实就是默认安装的当前最新版本
    $ nvm install --lts

    # 查看各个主要版本的代号
    $ nvm list
        v24.18.0
    ->     v24.20.0
    default -> v24.20.0
    iojs -> N/A (default)
    unstable -> N/A (default)
    node -> stable (-> v24.20.0) (default)
    stable -> 24.20 (-> v24.20.0) (default)
    lts/* -> lts/krypton (-> v24.20.0)  用 'lts/*'表示 最新的 LTS 版本
    lts/argon -> v4.9.1 (-> N/A)
    lts/boron -> v6.17.1 (-> N/A)
    lts/carbon -> v8.17.0 (-> N/A)
    lts/dubnium -> v10.24.1 (-> N/A)
    lts/erbium -> v12.22.12 (-> N/A)
    lts/fermium -> v14.21.3 (-> N/A)
    lts/gallium -> v16.20.2 (-> N/A)
    lts/hydrogen -> v18.20.8 (-> N/A)
    lts/iron -> v20.20.2 (-> N/A)
    lts/jod -> v22.23.2 (-> N/A)
    lts/krypton -> v24.20.0

    # 切换到大版本
    $ nvm use lts/argon

lts 版本升级跟日常使用区别，因为每个 lts 大版本只保留一个，升级时要迁移之前安装过的应用：

    # 把 node 别名指向的版本升级到最新版，并且迁移其已经安装的应用
    $ nvm install --reinstall-packages-from=node node

    # 从当前 shell 使用的版本升级到最新版，并且迁移其已经安装的应用
    $ nvm install --reinstall-packages-from=current node

    该操作默认不升级 npm，直接使用新 Node 自带的

    # 把你的默认 Node 版本(default)升级到最新版('lts/*')，安装后把 npm 升级到最新兼容版本
    $ nvm install --reinstall-packages-from=default --latest-npm 'lts/*'

始终使用最新 LTS 版本，升级时也自动迁移全局包，并让新终端默认使用该版本：

    nvm install 'lts/*' --reinstall-packages-from=current --latest-npm
    nvm alias default 'lts/*'
    nvm use 'lts/*'

注意：nvm 迁移内部执行的是裸 npm install -g --quiet(nvm.sh:4674),而 npm 11.16+ 会拦截 claude 的 postinstall 脚本执行——不带 --allow-scripts 就装不进去。详见章节 [npm 安装包默认不执行后处理脚本]。

## web server：Apache服务器和tomcat服务器区别

    https://zhuanlan.zhihu.com/p/116605973

Apache是Web服务器，而Tomcat是Java应用服务器，Tomcat是Java开发的一个符合JavaEE的Servlet规范的JSP服务器（Servlet容器），是 Apache 的扩展。Apache服务器只处理静态 HTML；tomcat服务器对静态 HTML、动态 JSP、Servlet 都能处理。

一般是把 Apache服务器与tomcat服务器 搭配在一起用。Apache服务器负责处理所有静态的页面/图片等信息，Tomcat只处理动态的部分。Tomcat本身也内置了一个HTTP服务器用于支持静态内容，可以通过Tomcat的配置管理工具实现与Apache整合。两者整合后优点：如果请求是静态网页则由Apache处理，并将结果返回；如果是动态请求，Apache会将解析工作转发给Tomcat处理，Tomcat处理后将结果通过Apache返回。这样可以达到分工合作，实现负载远衡，提高系统的性能。

### tomcat

    http://www.tomcat.org.cn/category/install/apache

    https://tomcat.apache.org/tomcat-8.5-doc/index.html

Tomcat的缺省端口是多少，怎么修改?

找到Tomcat目录下的conf文件夹
进入conf文件夹里面找到server.xml文件
打开server.xml文件
在server.xml文件里面找到下列信息
把Connector标签的8080端口改成你想要的端口

    <Service name="Catalina">
    <Connector port="8080" protocol="HTTP/1.1"
                connectionTimeout="20000"
                redirectPort="8443" />

Tomcat Connector的三种运行模式

Connector最底层使用的是Socket来进行连接的，Request和Response是按照HTTP协议来封装的，所以Connector同时需要实现TCP/IP协议和HTTP协议.

BIO：同步并阻塞 一个线程处理一个请求。缺点：并发量高时，线程数较多，浪费资源。Tomcat7或以下，在Linux系统中默认使用这种方式。 ​ 配制项：protocol=”HTTP/1.1”

NIO：同步非阻塞IO

利用Java的异步IO处理，可以通过少量的线程处理大量的请求，可以复用同一个线程处理多个connection(多路复用)。Tomcat8在Linux系统中默认使用这种方式。

Tomcat7必须修改Connector配置来启动。

    配制项：protocol=”org.apache.coyote.http11.Http11NioProtocol”

备注：我们常用的Jetty，Mina，ZooKeeper等都是基于java nio实现.

APR：即Apache Portable Runtime，从操作系统层面解决io阻塞问题。

AIO:异步非阻塞IO(Java NIO2又叫AIO)

主要与NIO的区别主要是操作系统的底层区别.可以做个比喻:比作快递，NIO就是网购后要自己到官网查下快递是否已经到了(可能是多次)，然后自己去取快递；AIO就是快递员送货上门了(不用关注快递进度)。

    配制项：protocol=”org.apache.coyote.http11.Http11AprProtocol”

备注：需在本地服务器安装APR库。Tomcat7或Tomcat8在Win7或以上的系统中启动默认使用这种方式。Linux如果安装了apr和native，Tomcat直接启动就支持apr。

在Tomcat中部署Web应用的方式主要有如下几种：

利用Tomcat的自动部署

    把web应用拷贝到webapps目录。Tomcat在启动时会加载目录下的应用，并将编译后的结果放入work目录下。

使用Manager App控制台部署

    在tomcat主页点击“Manager App” 进入应用管理控制台，可以指定一个web应用的路径或war文件。

修改conf/server.xml文件部署

    修改conf/server.xml文件，增加Context节点可以部署应用。

增加自定义的Web部署文件

    在conf/Catalina/localhost/ 路径下增加 xyz.xml文件，内容是Context节点，可以部署应用。

tomcat容器是如何创建servlet类实例？用到了什么原理？

当容器启动时，会读取在webapps目录下所有的web应用中的web.xml文件，然后对 xml文件进行解析，并读取servlet注册信息。

然后，将每个应用中注册的servlet类都进行加载，并通过 反射的方式实例化。（有时候也是在第一次请求时实例化） 在servlet注册时加上1如果为正数，则在一开始就实例化，如果不写或为负数，则第一次请求实例化。

Tomcat作为servlet容器，有三种工作模式：

1、独立的servlet容器，servlet容器是web服务器的一部分；

2、进程内的servlet容器，servlet容器是作为web服务器的插件和java容器的实现，web服务器插件在内部地址空间打开一个jvm使得java容器在内部得以运行。反应速度快但伸缩性不足；

3、进程外的servlet容器，servlet容器运行于web服务器之外的地址空间，并作为web服务器的插件和java容器实现的结合。反应时间不如进程内但伸缩性和稳定性比进程内优；

进入Tomcat的请求可以根据Tomcat的工作模式分为如下两类：

    Tomcat作为应用程序服务器：请求来自于前端的web服务器，这可能是Apache, IIS, Nginx等；

    Tomcat作为独立服务器：请求来自于web浏览器；

Tomcat顶层架构

Tomcat中最顶层的容器是Server，代表着整个服务器，从上图中可以看出，一个Server可以包含至少一个Service，即可以包含多个Service，用于具体提供服务。

Service主要包含两个部分：Connector和Container。

Tomcat 的心脏就是这两个组件，他们的作用如下：

    Connector用于处理连接相关的事情，并提供Socket与Request请求和Response响应相关的转化;

    Container用于封装和管理Servlet，以及具体处理Request请求；

一个Tomcat中只有一个Server，一个Server可以包含多个Service，一个Service只有一个Container，但是可以有多个Connectors，这是因为一个服务可以有多个连接，如同时提供Http和Https链接，也可以提供向相同协议不同端口的连接。整个 Tomcat 的生命周期由 Server 控制。上述的包含关系或者说是父子关系，都可以在tomcat的conf目录下的server.xml配置文件中看出。Tomcat 配置文件详解 <https://www.cnblogs.com/54chensongxia/p/13255055.html>

Container用于封装和管理Servlet，以及具体处理Request请求，在Container内部包含了4个子容器作用分别是：

    Engine：引擎，用来管理多个站点，一个Service最多只能有一个Engine；

    Host：代表一个站点，也可以叫虚拟主机，通过配置Host就可以添加站点；

    Context：代表一个应用程序，对应着平时开发的一套程序，或者一个WEB-INF目录以及下面的web.xml文件；

    Wrapper：每一Wrapper封装着一个Servlet；

### 常见的Spring MVC的执行流程，一个URL的完整调用链路

### electron

自带 chrome 引擎，用 js 封装，各种简单快速成型的应用程序，除了太大没别的不好

    https://www.electronjs.org/zh/docs/latest/tutorial/process-model
