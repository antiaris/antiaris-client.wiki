
### 同构JavaScript的要求

1. UI层模块，即能在Server端渲染又能在前端渲染；
2. 支持前端静态资源常规优化

### 模块化规范的讨论

一个 `.js` 文件，近期在业界较常见的方式是使用 ES6 的语法书写源代码，进而用 [Babel](http://babeljs.io/) 转换为 ES5 的语法运行。在 ES6 中，模块的引用方式是 _import_ 语法，这在目前最新的 Nodejs（5.8.0）中还无法使用，因此仍然需要退化成 CommonJS 的 _require_ 引用方式。这有两种实现：

1. 直接书写 CommonJS；
2. Babel 将 ES6 转换为 CommonJS

对于 Server 端运行的脚本来说，方式（2）似乎显然略显多余。如果使用方式（1），即 CommonJS 规范，这是一种匿名的模块组织方式，要运行在浏览器，需要使用 browserify 或 webpack 进行针对单个页面的打包，显得不够灵活；亦或将 CommonJS 规范转换为AMD、CMD、SystemJS规范。目前对于 Babel 或 rollup 的插件来讲都还无法做到。

还有一个问题是，Nodejs 引用模块使用相对路径，而在浏览器端使用的是全局命名，因为模块已被 Combo。

似乎要实现同构 JavaScript，必须要做出一些牺牲。