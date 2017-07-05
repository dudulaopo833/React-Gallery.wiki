# Commands to setup the Project.

### npm install -g yo

### yo --version

### npm install -g generator-react-webpack // 首先必须先安装generator 才能用yo访问得到

### npm ls -g --depth=1 2>/dev/null | grep generator- //查看安装的树状历史纪录，npm ls -g --depth=1 访问能一层的安装， 2>/dev/null 过滤错误消息, grep generator- 查找generator 开头的包

### yo react-webpack React-Gallery

# 配置文件解析：

### .babelrc - babel的配置文件，用来解析ES6
### .editorconfig - 各IDE的文件格式配置文件，官网是 editorconfig.org
### .eslintrc - jsx 代码检测工具
### .yo-rc.jason - Yoeman 配置文件
### karma.conf.js - 自动化测试工具配置文件
### package.json - npm 包依赖配置文件
### server.js - ???
### webpack.config.js - webpack配置文件

# 启动项目
### 启动命令：npm start / npm run start
### build命令：npm run dist

# Other
### __REACT_DEVTOOLS_GLOBAL_HOOK__ = parent.__REACT_DEVTOOLS_GLOBAL_HOOK__ 是因为引用了React Developer Tool（chrome 应用商店）， 并且因为Yeoman把真实的代码用iframe嵌入进去，　所以需要parent!