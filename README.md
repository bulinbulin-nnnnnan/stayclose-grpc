# StayClose gRPC Contracts

独立的 protobuf 协议与 Go 生成代码仓库。业务服务通过 Go module 引用生成代码，不在各自仓库重复生成或保存 stub。

## 目录约定

```text
stayclose-grpc/
  base/
    proto/
  reminder/
    proto/reminder.proto
    reminder.pb.go
    reminder_grpc.pb.go
```

每个协议分类目录都必须包含 `proto/`。proto 源文件放在该目录下，生成的 Go 文件放在分类目录的上一层，也就是与 `proto/` 同级。

## 生成代码

```bash
cd stayclose-grpc
protoc -I reminder/proto \
  --go_out=. --go_opt=module=github.com/bulinbulin-nnnnnan/stayclose-grpc \
  --go-grpc_out=. --go-grpc_opt=module=github.com/bulinbulin-nnnnnan/stayclose-grpc \
  reminder/proto/reminder.proto
go mod tidy
```

新增协议时，按领域在 `base/` 或新的分类目录下创建 `proto/`，并使用相同的输出规则。

## 模块引用

`stayclose-api` 和 `stayclose-reminder` 通过 `go.mod` 的 `require` 引用本模块。当前父目录开发使用 `replace` 指向本地 `../stayclose-grpc`；发布到 GitHub 后删除 `replace`。
