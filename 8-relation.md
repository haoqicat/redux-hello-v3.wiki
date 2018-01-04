# 文章显示各自评论

评论要知道自己属于哪一篇文章，看看如何来实现两类数据之间的关联。

### 显示当前文章评论


reducers/comments.js

```js
const initialState = [
  {
    id: 'wewe2122',
    text: 'hello',
    post: '1'
  },
  {
    id: 'wqewqeq23',
    text: 'hi',
    post: '2'
  }
]
```

最关键的一步是数据自己要知道自己的从属关系，所以给每一个评论对象添加一个新属性 post ，对应自己所在的文章的 id 。

Post.js

```js
  <Bottom>
    <CommentBox postId={id} comments={comments} />
  </Bottom>
```

Post 组件中把文章 id 传递给 CommentBox 。

CommentBox.js

```js
 const reversedComments = [...comments].reverse()
    const { comments, postId } = this.props
    const currentComments = comments.filter(
      t => t.post === postId
    )
    // FIXME：重构到 selecters 函数中比较好
    const reversedComments = [...currentComments].reverse()
```

CommentBox 中拿到 postId ，定义 currentComments 保存当前这篇文章的评论，对所有评论进行 filter 操作，找到 post 属性等于当前文章 id 的。下面在进行逆序操作的时候，也使用当前文章评论。

浏览器中，打开不同的文章，可以显示各自的评论了。
