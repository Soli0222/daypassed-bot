# Changelog

## [1.3.2](https://github.com/Soli0222/daypassed-bot/compare/v1.3.1...v1.3.2) (2026-12-27)


### バグ修正・依存関係の更新

* harden container and CronJob defaults ([#124](https://github.com/Soli0222/daypassed-bot/issues/124)) ([9931e58](https://github.com/Soli0222/daypassed-bot/commit/9931e58117bdc3b81629ada913a080f645ff89eb))

## [1.3.1](https://github.com/Soli0222/daypassed-bot/compare/v1.3.0...v1.3.1) (2026-10-16)


### バグ修正・依存関係の更新

* **ci:** restore Renovate status checks and surface errors ([#89](https://github.com/Soli0222/daypassed-bot/issues/89)) ([d49470d](https://github.com/Soli0222/daypassed-bot/commit/d49470d4c37cb96ab1402f15be01f0b3e83ee2c6))

## [1.3.0](https://github.com/Soli0222/daypassed-bot/compare/v1.2.1...v1.3.0) (2026-08-14)


### 新機能

* **ci:** rebuild the release pipeline as a DAG on shared workflows ([#66](https://github.com/Soli0222/daypassed-bot/issues/66)) ([e8e66f6](https://github.com/Soli0222/daypassed-bot/commit/e8e66f603fe2f2dfb0f18eaa67589f2e17cbfd36))

## [1.2.1](https://github.com/Soli0222/daypassed-bot/compare/v1.2.0...v1.2.1) (2026-08-08)


### バグ修正・依存関係の更新

* correct malformed golang builder image tag ([#61](https://github.com/Soli0222/daypassed-bot/issues/61)) ([b7dbd88](https://github.com/Soli0222/daypassed-bot/commit/b7dbd8895d40ce99cb3c0c91ea5aa075f7d0dd3d))

## [1.2.0](https://github.com/Soli0222/daypassed-bot/compare/v1.1.0...v1.2.0) (2026-08-08)


### 新機能

* publish helm chart as OCI artifact from this repo ([#59](https://github.com/Soli0222/daypassed-bot/issues/59)) ([e9f0346](https://github.com/Soli0222/daypassed-bot/commit/e9f034671e7b1ef28fa7222ede3d6b75b29e237e))


### バグ修正・依存関係の更新

* unpin daypassed-bot chart image tag from fixed 1.0.1 ([e9f0346](https://github.com/Soli0222/daypassed-bot/commit/e9f034671e7b1ef28fa7222ede3d6b75b29e237e))

## [1.1.0](https://github.com/Soli0222/daypassed-bot/compare/1.0.1...v1.1.0) (2026-07-29)


### 新機能

* **renovate:** automergeを有効に設定 ([8ba6ea5](https://github.com/Soli0222/daypassed-bot/commit/8ba6ea58c4b2c43f11a938113e5c15e4742b9b4b))
* **renovate:** Renovate設定ファイルを追加 ([ca44087](https://github.com/Soli0222/daypassed-bot/commit/ca44087ad99c6b5f7d46514af9a4924d6f1ef5b6))
* **test:** main.goをテスト可能にリファクタリングしCIでテスト実行 ([#8](https://github.com/Soli0222/daypassed-bot/issues/8)) ([38286a0](https://github.com/Soli0222/daypassed-bot/commit/38286a07aac87215b9235a0ff970fd2e6d3df240))
* **workflows:** Dockerイメージのビルドと公開プロセスを改善 ([f5008f8](https://github.com/Soli0222/daypassed-bot/commit/f5008f8448abc662ef60cdd2deb650a4034e84b2))
* **workflows:** GitHub Actionsのワークフローを追加 ([02cef86](https://github.com/Soli0222/daypassed-bot/commit/02cef86fd4d1582efccd2107b2af08da77234118))


### バグ修正・依存関係の更新

* move renovate workflow into workflows directory ([f368036](https://github.com/Soli0222/daypassed-bot/commit/f3680368b11903c00578555a53976e3830b1bd36))
* pass repository to renovate ([6ac5f48](https://github.com/Soli0222/daypassed-bot/commit/6ac5f4838e59c440968592d02c8e13f7c7915389))
* use renovate app client id secret ([bf341dd](https://github.com/Soli0222/daypassed-bot/commit/bf341dd82de728d36df95ea0515f7f952bc459af))
