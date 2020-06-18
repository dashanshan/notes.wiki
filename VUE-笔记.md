## 启动VUE脚手架项目
- 终端输入：`vue create 项目名（自起）`
- 依次选择：Manually select features  -->  Babel & Router & Linter / Formatter(按空格选中) --> n --> Standard config -->  Lint on save --> In dedicated config files  --> 随意
- `cd` 进入项目所在的目录
- 输入：`npm run serve`
- [如果上一步报错了，则输入：`sudo rm -rf node_modules package-lock.json && npm install`。完成后再次输入：`npm run serve`]
- 完成后使用提示的地址在浏览器打开就可以了