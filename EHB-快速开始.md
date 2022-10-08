使用 Easy Hugo Blog 可以快速建立一个博客。你可以把本模版的程序代码和发布 GitHub Pages 的站点的仓库放在同一个仓库，也可以分别放在两个独立的仓库里。我们先说一下放到同一个仓库的步骤：

1. 点击仓库右上角 [Use this template](https://github.com/openpress/easy-hugo-blog/generate) 按钮即可创建一个自己的公开仓库，并命名为 `<你的 GitHub 用户名/组织名称>.github.io`，比如我们以一个名为 `gitx-io` 的组织为例，那我的站点仓库则为 `gitx-io.github.io` 

2. 在 `content/post` 目录下发布新的文章，推送到仓库后，会自动发布到 `gh-pages` 分支

3. 在仓库的 setting 里找到 Pages 配置页，将分支设置为 `gh-pages` 

![WX20221008-081853@2x](https://user-images.githubusercontent.com/1658618/194678227-1bd97f07-46e6-4d76-b3db-b77d9ef78b82.png)

4. 稍过一两分钟，打开站点页面，会看到已经发布的内容