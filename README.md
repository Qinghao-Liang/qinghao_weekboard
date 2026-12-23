# weekboard
同步说明：
建数据仓库：在 GitHub 新建一个 Private 仓库，比如 weekboard-data，勾选 "Add a README"。
生成令牌：Settings（这里是点击github头像的settings） → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token。
Repository access 选 "Only select repositories"，只勾 weekboard-data。
Repository permissions 里把 Contents 设为 "Read and write"。
复制生成的 github_pat_...，它只显示一次。
托管页面：再建一个 Public 仓库，比如 weekboard，上传 index.html，然后在 Settings → Pages 里选 "Deploy from a branch" → main / root。免费账号的 Pages 需要公开仓库；页面里只有代码，不含你的日程和令牌。网址会是 https://logicavae0105.github.io/weekboard/。
先在 Mac 上迁移现有数据：用原来的浏览器打开桌面上的本地文件，点右上角 "Set up sync"，填 logicavae0105/weekboard-data 和令牌。现有数据会上传。
其他设备：打开第 3 步的网址，点 "Set up sync" 填同样的仓库和令牌。手机和 iPad 可以"添加到主屏幕"。

在 iPhone / iPad 上：

用 Safari 打开你部署好的网页网址（不是本地 HTML 文件）。
点 分享按钮——一个方框上有向上箭头的图标。iPhone 通常在底部，iPad 通常在顶部。
在分享菜单中向下滑，选择 “添加到主屏幕”。
