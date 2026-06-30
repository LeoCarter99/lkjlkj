# lkjlkj
# IdC 认证方式分析

## 问题发现

上传的文件 `authMethod` 是 **"IdC"**（Identity Center），这与之前的 "social" 认证方式不同。

## 文件对比

### kiro-idc-sjcong-20260121.json
```json
{
  "authMethod": "IdC",
  "provider": "BuilderId",
  "clientId": "UTRu14XcA06rGYE7WANWjHVzLWVhc3QtMQ",
  "clientSecret": "eyJraWQiOiJrZXktMTU2NDAyODA5OSIsImFsZyI6IkhTMzg0In0...",
  "refreshToken": "aorAAAAAGnnHsIGaNyjhrT0viGItUG7rlQ3EwxulrJgGA-4IJzPHpahC68WneFQxEt3DIpuRzjb8tEGS_WHMmdcwcBkc0:MGQCMF4kdnt7V6zeh66X78WQyFmOkbJEB5Er919h4xyhYKDroZoFh/4Aaw7uxWO8DYPUbAIwQi9VziyekXzUw4wppzn5CkiRvBEVvUhPC0zZ33Er1r3n7MM58czHHlTtJIhnKUxg"
}
```

### 旧格式（social认证）
```json
{
  "authMethod": "social",
  "provider": "Google",
  "refreshToken": "..."
}
```

## 可能的问题

### 1. 刷新 Token API 不同
IdC 认证可能需要：
- 不同的 API 端点
- 或者需要在请求中包含 `clientId` 和 `clientSecret`

### 2. 请求格式不同
IdC 认证的刷新请求可能需要：
```json
{
  "refreshToken": "...",
  "clientId": "...",
  "clientSecret": "..."
}
```

而不是只发送：
```json
{
  "refreshToken": "..."
}
```

## 解决方案

需要修改 `refreshAndGetFullToken` 函数，根据 `authMethod` 使用不同的刷新逻辑：

### 方案1：添加 clientId 和 clientSecret 到请求
```go
type RefreshRequest struct {
    RefreshToken string `json:"refreshToken"`
    ClientId     string `json:"clientId,omitempty"`
    ClientSecret string `json:"clientSecret,omitempty"`
}
```

### 方案2：使用不同的 API 端点
```go
const (
    RefreshTokenURL_Social = "https://prod.us-east-1.auth.desktop.kiro.dev/refreshToken"
    RefreshTokenURL_IdC    = "https://prod.us-east-1.auth.desktop.kiro.dev/refreshToken/idc"  // 假设的URL
)
```

### 方案3：在 UploadAccount 中传递完整信息
修改 `UploadAccount` 方法，在刷新 token 时传递 `clientId` 和 `clientSecret`。

## 需要确认

1. IdC 认证的刷新 token API 是否与 social 认证相同？
2. 是否需要在刷新请求中包含 `clientId` 和 `clientSecret`？
3. 是否有其他特殊的请求头或参数？

## 建议的修改

修改 `service.go` 中的 `UploadAccount` 方法，在调用 `refreshAndGetFullToken` 时传递 `clientId` 和 `clientSecret`。
