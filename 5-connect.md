# 动态订阅状态树

这集的任务是通过 react-redux 这个包，来让组件动态订阅状态树。也就是状态树一旦被修改，组件能自动刷新显示最新数据。

### 显示评论数

到 CommentBox 的兄弟组件 PostBody 中显示一下评论数。

PostBody.js

```js
        <CommentNo>
          {store.getState().length} 评论
        </CommentNo>
```

到 PostBody.js ，导入 store ，添加样式组件 CommentNo ，里面显示评论数量。这里通过 store.getState() 的形式来读取评论数据。

下面添加 CommentNo 相关样式，把评论显示到 PostBody 的右下角。

浏览器中，发现提交新评论之后，评论数是不会自动更新的。

### 动态读取

先来装包。

```
npm i react-redux
```

这个包负责把 react 和 redux 动态的连接起来。

src/index.js

```js
import { Provider } from 'react-redux'


```
