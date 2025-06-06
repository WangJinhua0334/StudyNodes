
Vue 脚手架（通常指的是 Vue CLI，全称 Vue Command Line Interface）是官方提供的一个命令行工具，它帮助开发者快速搭建 Vue.js 项目。通过 Vue CLI，你可以轻松创建、配置和管理基于 Vue 的前端应用，而无需从零开始编写所有配置文件。

# 一、安装与版本升级

## 1.1 安装

可以使用下列任一命令安装这个新的包：
```
npm install -g @vue/cli
# OR
yarn global add @vue/cli
```

>- 如果使用`npm`管理依赖，使用 `npm install -g @vue/cli`命令进行安装，`-g` 标志代表 "global"（全局），它指定了安装的包将被安装到全局环境中，而不是当前项目的本地节点模块 (`node_modules`) 中
>- 如果使用`yarn`管理依赖，使用`yarn global add @vue/cli`命令进行安装，`global`表示安装的包将安装到全局环境中
>- 如果安装了 `vue-cli`，使用命令查看当前版本：`vue --version`


安装之后，你就可以在命令行中访问 `vue` 命令。你可以通过简单运行 `vue`，看看是否展示出了一份所有可用命令的帮助信息，来验证它是否安装成功。

## 1.2 升级

如需升级全局的 Vue CLI 包，请运行：
```
npm update -g @vue/cli
# 或者
yarn global upgrade --latest @vue/cli
```

上面列出来的命令是用于升级全局的 Vue CLI。如需升级项目中的 Vue CLI 相关模块（以 `@vue/cli-plugin-` 或 `vue-cli-plugin-` 开头），请在项目目录下运行 `vue upgrade`：

```
用法： upgrade [options] [plugin-name]

（试用）升级 Vue CLI 服务及插件

选项：
  -t, --to <version>    升级 <plugin-name> 到指定的版本
  -f, --from <version>  跳过本地版本检测，默认插件是从此处指定的版本升级上来
  -r, --registry <url>  使用指定的 registry 地址安装依赖
  --all                 升级所有的插件
  --next                检查插件新版本时，包括 alpha/beta/rc 版本在内
  -h, --help            输出帮助内容
```

# 二、创建一个项目

创建项目有以下几种方式：
- 使用`vue create`命令创建
- 使用`图形化界面`创建

## 2.1  vue create

运行以下命令来创建一个新项目：

```
vue create hello-world
```

>警告
   如果你在 Windows 上通过 minTTY 使用 Git Bash，交互提示符并不工作。你必须通过 `winpty vue.cmd create hello-world` 启动这个命令。不过，如果你仍想使用 `vue create hello-world`，则可以通过在 `~/.bashrc` 文件中添加以下行来为命令添加别名。 `alias vue='winpty vue.cmd'` 你需要重新启动 Git Bash 终端会话以使更新后的 bashrc 文件生效。

你会被提示选取一个 `preset`。你可以选默认的包含了基本的 Babel + ESLint 设置的 preset，也可以选“手动选择特性”来选取需要的特性。
![[../../Pasted image 20250116132135.png| 1000]]
这个默认的设置非常适合快速创建一个新项目的原型，而手动设置则提供了更多的选项，它们是面向生产的项目更加需要的。

## 2.2 使用图形化界面

你也可以通过 `vue ui` 命令以图形化界面创建和管理项目：

```
vue ui
```

上述命令会打开一个浏览器窗口，并以图形化界面将你引导至项目创建的流程。
![[../../Pasted image 20250117102645.png|900]]






















