# 实现Webpack loader

loader实际上就是一个函数。

```javascript
// 同步写法
module.exports = function(source, map) {
  // do something
  return target;
}

// 异步写法
module.exports = function(source) {
  this.callback(err, values...)
}
```

另外可以利用webpack中提供的`loader-utils`来处理一些情况。

```javascript
import {getOptions} from 'loader-utils';

export default function(source) {
  // 可以解析得到使用loader过程中传入的query参数
  const options = getOptions(this);
  // then use options ...
  
}
```

## 加入依赖

如果loader需要处理外部依赖，需要使用addDependency方法

```javascript
import path from 'path';

export default function(source) {
  var callback = this.async();
  var headerPath = path.resolve('header.js');

  this.addDependency(headerPath);

  fs.readFile(headerPath, 'utf-8', function(err, header) {
    if(err) return callback(err);
    callback(null, header + "\n" + source);
  });
};
```



# 使用loader

使用的时候由于webpack并不知道这个自己写的Loader,所以需要在配置文件中写入：

```javascript
resolveLoader: {
  alias: {
    'parent-scope-loader': path.join(__dirname, 'utils', 'parent-scope-loader')
  }
}
```

另外，由于loader是从右向左链式调用的，所以需要注意顺序。



# 测试

核心就是使用一个测试文件，然后传入我们编写的webpack配置程序中，执行，再比对结果。具体可以参考官方文档上的[测试章节](https://webpack.js.org/contribute/writing-a-loader/#testing)。



# *参考*

https://webpack.js.org/contribute/writing-a-loader/#setup