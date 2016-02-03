构建一个使用 Virtual-DOM 的前端模版引擎
==============================

作者：戴嘉华

转载请注明出处并保留原文链接（ https://github.com/livoras/blog/issues/14 ）和作者信息。

## 目录

* 前言
* 模板引擎和 Virtual-DOM 结合方案分析
* 模板引擎的实现
  * 编译原理相关
  * 模版引擎的EBNF
  * 词法分析
  * 语法分析与AST
  * 代码生成
* Virtual-Template
* 结语

## 前言

关键就在于如何生成 render 函数。我们知道 Virtual-DOM 是用 JavaScript 的对象来模拟 DOM 树的结构和信息。但是直接用 JavaScript 生成 Virtual-DOM 可读性很差，并且写起来异常困难：

```
function render(state) {
  var users = state.users.map(function(user) {
  return el('li', {class: 'user-item user-' + user.id}, [
    el('img', {src: '/avatars/' + user.id}, []),
    el('span', {}, 'This is my name' + user.name)
    ])
  })
  return el('ul', {class: 'users'}, users]
}
```

上面的代码会根据 state 中的 users 数据生成 Virtual-DOM，不同的 state 生成的 Virtual-DOM 不一样，就可以互相 diff 和 patch 。具体 Virtual-DOM 算法，可以参考这篇博客（ https://github.com/livoras/blog/issues/13 ）。

ReactJS 采用了 JSX 来减轻了我们编码上的负担，JSX 其实就是一个语法糖，可以用我们熟悉的 HTML 语法来构建 render 函数，所以上面的代码用 ReactJS 的组件形式来表示为：

```
var UserComponent = React.createClass({
  render: function () {
    return (
      <ul className="users">
        {this.state.users.map(function(user) {
          return (
            <li className={"user-item user-" + user.id}>
              <span>{'This is my name' + user.name}</span>
              <img src={'/avatars/' + user.id}/>
            </li>
          )
        })}
      </ul>
    )
  }
})
```

这种类似于 HTML 模版引擎的写法明显顺眼很多，写起来也比较方便。上面两者是等价的，JSX 会把下面的代码编译成上面的代码。
