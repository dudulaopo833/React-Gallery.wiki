# 慕课网站　http://www.imooc.com/learn/507 & http://www.imooc.com/learn/652
# Commands to setup the Project.

### npm install -g yo

### yo --version

### npm install -g generator-react-webpack // 首先必须先安装generator 才能用yo访问得到

### npm ls -g --depth=1 2>/dev/null | grep generator- //查看安装的树状历史纪录，npm ls -g --depth=1 访问能一层的安装， 2>/dev/null 过滤错误消息, grep generator- 查找generator 开头的包

### yo react-webpack React-Gallery

### npm install --save-dev json-loader(必须在项目路径下有package.json)
在webpack配置文件中cfg/default.js 引用json-loader. 并且在require的时候需要用json!. eg:require('json!../data/imageData.json');

### npm install -g webpack 需要安装webpack, 才能默认可以webpack2.0　不需要引用json-loader. 如果没有做这一步，即使做了下一步也还不是不行；且需要看package.Json 引用的版本到底是哪个(因为yo react-webpack 一直没有更新，webpack 一直用的是1.12.0的版本，所以需要自己另外安装json-loader)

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

### 加载json数据时，webpack 2.0 已经自动引入了json-loader 所以不再需要自己引用了

### warning  'imageDatas' is defined but never used 
.eslintrc文件里面的修改如下
"no-unused-vars": 0,

### 现在安装的没有gruntfile.js，而且webpack.config.js和webpack.dist.config.js中好多东西都扔到了cfg中，老师讲的这个loader的配置在cfg/default.js中