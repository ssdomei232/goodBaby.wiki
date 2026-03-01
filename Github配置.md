# Github 配置

```json
"github_config": {
        "owner": "example",                                 // github用户名
        "repos": ["example-repo1", "example-repo2"],        // 要公开的 github 仓库
        "token": "ghp_xxxx"                                 // github token
    },
```

举个例子，如果你要公开的仓库为 `https://github.com/ssdomei232/napcat-http-go-sdk`  
那么 `owner` 就应该填写 `ssdomei232`, `repos`就应该填写 `napcat-http-go-sdk`

## token

访问 [Github 设置](https://github.com/settings/tokens) 生成一个 `Personal access tokens (classic)` 填写到 `token` 中  
