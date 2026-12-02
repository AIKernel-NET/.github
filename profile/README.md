# AIKernel.NET

AIKernelは、モデルやツールの接続、実行条件の設定、処理結果の確認を.NETアプリに組み込むためのモジュール式SDKです。

AIKernel is a modular .NET SDK for connecting AI models and tools, controlling execution, and inspecting what ran.

**公開パッケージ / Published packages** [NuGet 0.3.x](https://www.nuget.org/profiles/AIKernel-NET) · [PyPI aikernel-net 0.3.0.1](https://pypi.org/project/aikernel-net/0.3.0.1/) · [公式サイト / Website](https://aikernel.net/) · [技術ブログ / Technical blog](https://aikernel.net/blog/)

## はじめる / Get started

| やりたいこと / Task | 日本語 | English |
| --- | --- | --- |
| 最初の.NETサンプルを動かす / Run a .NET sample | [クイックスタート](https://aikernel.net/docs/overview/quick-start-jp/) | [Quickstart](https://aikernel.net/docs/overview/quick-start/) |
| 利用例を探す / Explore use cases | [ユースケース一覧](https://github.com/AIKernel-NET/AIKernel.NET/blob/8fc72414df4ef97e91fcaba08ec5bab32b601466/docs/architecture/use-cases/AIKernel_UseCaseCatalog-jp.md) | [Use case catalog](https://github.com/AIKernel-NET/AIKernel.NET/blob/8fc72414df4ef97e91fcaba08ec5bab32b601466/docs/architecture/use-cases/AIKernel_UseCaseCatalog.md) |
| LangChainからの移行を検討する / Evaluate a move from LangChain | [構造と責務の比較](https://github.com/AIKernel-NET/AIKernel.NET/blob/8fc72414df4ef97e91fcaba08ec5bab32b601466/docs/architecture/6.AIKERNEL_VS_LANGCHAIN-jp.md) | [Architecture comparison](https://github.com/AIKernel-NET/AIKernel.NET/blob/8fc72414df4ef97e91fcaba08ec5bab32b601466/docs/architecture/6.AIKERNEL_VS_LANGCHAIN.md) |
| AIアシスタントと開発する / Build with an AI assistant | [開発者向け手引き](https://aikernel.net/ai/) | [Developer guide](https://aikernel.net/en/ai/) |
| ブラウザーで試す / Try a model in your browser | [チャットデモ](https://aikernel.net/demo/chat/) | [Chat demo](https://aikernel.net/en/demo/chat/) |

既存の.NET 10プロジェクトに実行基盤を追加する / Add the runtime to an existing .NET 10 project

```shell
dotnet add package AIKernel.Core --version 0.3.0.1
```

Pythonから利用する / Use the Python binding

```shell
python -m pip install aikernel-net==0.3.0.1
```

パッケージ別の正確な版はNuGetで確認できます。画像、分散アプリケーション、Hostingなど、モジュールごとに配布版が異なります。[AIKernelのNuGetパッケージ](https://www.nuget.org/profiles/AIKernel-NET)

Check each package’s NuGet page for its exact version. Image processing, distributed application, and Hosting modules have their own release versions. [AIKernel NuGet packages](https://www.nuget.org/profiles/AIKernel-NET)

## リポジトリ / Repositories

| リポジトリ / Repository | 責務 / Responsibility |
| --- | --- |
| [AIKernel.NET](https://github.com/AIKernel-NET/AIKernel.NET) | 共有インターフェース、DTO、列挙型 / Shared interfaces, DTOs, and enums |
| [AIKernel.Core](https://github.com/AIKernel-NET/AIKernel.Core) | 実行基盤、Kernel、配置、Hosting / Runtime, Kernel, placement, and Hosting |
| [AIKernel.Providers](https://github.com/AIKernel-NET/AIKernel.Providers) | 外部サービスとローカルエンジンの接続 / Adapters for external services and local engines |
| [AIKernel.Control](https://github.com/AIKernel-NET/AIKernel.Control) | 実行制御と診断 / Execution control and diagnostics |
| [AIKernel.Tools](https://github.com/AIKernel-NET/AIKernel.Tools) | `aik` CLI、実行記録、調査ツール / The `aik` CLI, execution records, and inspection |
| [AIKernel.Wasm](https://github.com/AIKernel-NET/AIKernel.Wasm) | WebAssembly実行とWebGPU接続 / WebAssembly runtime and WebGPU integration |
| [AIKernel.Demo](https://github.com/AIKernel-NET/AIKernel.Demo) · [AIKernel.Doom](https://github.com/AIKernel-NET/AIKernel.Doom) | 実行できるサンプルとブラウザーデモ / Runnable examples and a browser demo |
| [AIKernel.Monolith](https://github.com/AIKernel-NET/AIKernel.Monolith) | AIKernelの各層を統合する公式AIOSディストリビューション。外部公開日は調整中 / Official AIOS distribution that integrates the SDK layers. Its public release date is pending. |
| [AIKernel.Cuda13.0](https://github.com/AIKernel-NET/AIKernel.Cuda13.0) | 旧LibTorch参照実装。保守終了・アーカイブ済み / Legacy LibTorch reference implementation. Maintenance has ended and the repository is archived. |

[パッケージごとの責務](https://aikernel.net/docs/architecture/module-map-jp/) · [Package responsibilities](https://aikernel.net/docs/architecture/module-map/) · [APIリファレンス / API reference](https://aikernel.net/reference/) · [お問い合わせ / Contact](https://aikernel.net/contact/)
