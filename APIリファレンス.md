## 管理者専用
### 記事
|メソッド|uri|コメント|
|---|---|---|
|POST|/article|記事投稿|
|PUT|/article/:id|記事編集|
|DELETE|/article/:id|記事削除|

### タグ
|メソッド|uri|コメント|
|---|---|---|
|GET|/tags|タグ一覧取得|
|POST|/tag|タグ追加|
|PUT|/tag/:id|タグ編集|
|DELETE|/tag/:id|タグ削除|

## 管理者・読者兼用
|メソッド|uri|コメント|
|---|---|---|
|GET|/articles|記事一覧取得|
|GET|/article/:id|記事閲覧|