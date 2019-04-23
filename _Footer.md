# 注意：
## 1.router自动收集。
e.g. 目录文件 ./shared/pages/productA/router.js 下的所有route path会自动加上前缀 /pages/productA, 可以通过 withoutPathName 为 ture，禁止自动加前缀

## 2.reducer自动收集
e.g. 目录文件 ./shared/pages/productA/reducer.js 自动挂载存储至 state.pagesProuductA 下

## 3.服务端渲染懒加载
服务端渲染支持sass，less，css等样式文件， 支持懒加载

## 4.支持客户端请求在服务端触发并渲染数据
e.g. 目录文件 ./shared/pages/productA/router.js 里添加 loaddata 请求处理函数，可在服务端触发。

## 5.支持模块选择性打包
e.g. 目录文件 ./react-file/config.js 设置 include 则只打包include模块

## 6.node端
router统一放置 ./server/router 文件夹下
middleware统一放置 ./server/middleware 文件夹下，并用index.js导出

## 7.集成开发工具
npm run dev:analyze

