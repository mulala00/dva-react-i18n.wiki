[Roadhog](https://github.com/sorrycc/roadhog/blob/master/README_zh-cn.md) 是一个包含 dev、build 和 test 的命令行工具，他基于 react-dev-utils，和 create-react-app 的体验保持一致。你可以想象他为可配置版的 create-react-app。

# Mock
roadhog dev 支持mock功能， 在 .roadhogrc.mock.js 中进行配置

#Public
我们约定 public 目录下的文件会在 dev 和 build 时被自动 copy 到输出目录（默认是 ./dist）下。所以可以在这里存放 favicon, iconfont, html, html 里引用的图片等。

# 配置
 .webpackrc or  .webpackrc.js