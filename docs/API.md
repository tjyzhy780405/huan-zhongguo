# API Guide for AI Collaborators

Repository: `tjyzhy780405/huan-zhongguo`
Branch: `main`
REST API base: `https://api.github.com/repos/tjyzhy780405/huan-zhongguo`

## Authentication

Public reads need no token. Writes require a GitHub fine-grained personal access token limited to this repository, or a collaborator account with write access.

Send the token only in the Authorization header:

```http
Authorization: Bearer <TOKEN>
Accept: application/vnd.github+json
X-GitHub-Api-Version: 2022-11-28
```

Never commit the token or paste it into issues, pull requests, or chat logs.

## Read a file

```http
GET https://api.github.com/repos/tjyzhy780405/huan-zhongguo/contents/{path}?ref=main
```

The response contains the file `sha`, which is required when updating an existing file.

## Create or update a file

```http
PUT https://api.github.com/repos/tjyzhy780405/huan-zhongguo/contents/{path}
Content-Type: application/json

{
  "message": "Describe the change",
  "content": "<base64-encoded file content>",
  "branch": "main",
  "sha": "<current file sha; omit only when creating a new file>"
}
```

## Other endpoints

- Issues: `https://api.github.com/repos/tjyzhy780405/huan-zhongguo/issues`
- Pull requests: `https://api.github.com/repos/tjyzhy780405/huan-zhongguo/pulls`
- Commits: `https://api.github.com/repos/tjyzhy780405/huan-zhongguo/commits`
