# tangocho

英文から英単語を引き、セッションに保存した単語帳を使って意味を復習する ASP.NET Core アプリです。画面とドメインモデルには日本語の名前を使っています。

辞書検索は `Marimo.LinqToDejizo` を介して旧デ辞蔵 API を呼び出します。提供元は2026年4月に全サービスを終了しており、公開サービスから新しい辞書項目を取得できません。[提供元の案内](https://www.east-education.jp/supports/help/)

## ローカルで起動

.NET 11 SDK を使います。先に [LinqToDejizo のビルド手順](https://github.com/HrmsTrsmgs/LinqToDejizo) で、親ディレクトリの `marimo-packages` に `Marimo.ExpressionTreeParserCombinators` と `Marimo.LinqToDejizo` の 0.1.1 を用意してください。

```powershell
$feed = (Resolve-Path ../marimo-packages).Path
dotnet restore Tangocho/Tangocho.sln "-p:RestoreAdditionalProjectSources=$feed"
dotnet run --project Tangocho/Tangocho/Tangocho.csproj --no-restore
```

画面で使用する Bootstrap 5.3.9 の CSS とライセンスは [静的ファイル](Tangocho/Tangocho/wwwroot/vendor/bootstrap) に同梱しています。
