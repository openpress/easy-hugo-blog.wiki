Easy Hugo Blog（EHB）是一个使用 Hugo 创建的 template 仓库。帮助你在 GitHub 上通过 GitHub Pages 功能快速创建一个静态的博客。只需要点击 [Use this template](https://github.com/openpress/easy-hugo-blog/generate) 按钮即可创建一个自己的仓库，快速开始，免除你从头开始配置调试一个 Hugo 博客的工作。

通过集成一些 GitHub Actions 的`最佳实践`，可以很方便地发布/更新博客内容：

* 集成 [gitfx 插件](https://gitx.io/post/hugo-with-gitfx-zh_cn/)，方便在博客中插入代码文件，同时自动显示代码执行的输出
* 集成 [hugo-with-github-issues](https://github.com/skyfe79/hugo-with-github-issues) Action，可以在 issues 中写博客，自动发布到 GitHub Pages 站点
* 集成 [peaceiris/actions-gh-pages](https://github.com/peaceiris/actions-gh-pages) Action，可以自动发布到 <你的 GitHub 用户名/组织名称>.github.io 的站点
