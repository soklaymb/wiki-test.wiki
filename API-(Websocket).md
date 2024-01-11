This document of websocket events for `api`.

# Server Info ![Socket.io V4](https://img.shields.io/badge/Socket.io%20V4-black?logo=socketdotio)

| Host | Stage |
| ---- | ----- |
| `ws://localhost:8000` | ![Local](https://img.shields.io/badge/Local-blue)


# Server specific information

Auth

| Name | Type | Data Type | Description |
| ---- | ---- | --------- | ----------- |
| token | optional (required for auth user) | `string` | Access token of user <br/> Format: `bearer token`

Query

| Name | Type | Data Type | Description |
| ---- | ---- | --------- | ----------- |
| lang | optional | `string` | specify language (`en` or `ja`) |

##### Example

```jsonc
{
  auth: {
    token: "bearer token"
  },
  query: {
    lang: "ja"
  }
}
```