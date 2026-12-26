# 開発ガイド

指定日からの経過日数を計算し、Misskey に投稿する単発 Go プログラムです。

## 検証

リポジトリルートで実行します。Go のバージョンは `go.mod`、golangci-lint のバージョンは `.github/workflows/test.yaml` を参照してください。

```sh
go mod tidy -diff
golangci-lint run
go test ./... -v -race -coverprofile=coverage.out
go build ./...
```

投稿の疎通には実サービスが必要です。ローカル QA では投稿せず、設定の読み込み、日数計算、投稿リクエストの組み立てをテストします。 手順は [README](README.md#外部認証なしのローカル-qa) を参照してください。
