# POST post/create
method: _POST_
url: _https://api.misskey.xyz/post/create_

## Overview
タイムラインに記事を投稿します。

## Parameters
* _String_ **text** テキスト
* _Number_ **in_reply_to_post_id**? 返信先投稿ID
* _String_ **image**? 添付画像

## Response
Post object