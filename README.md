> [!IMPORTANT]
> このリポジトリは [samples-web-frontend](https://github.com/kiyo7447/samples-web-frontend/tree/main/angularjs-typescript) に統合しました。今後の更新は統合先で行います。

# AngularJS + TypeScript のサンプル集

AngularJSの機能を、1機能1ページで試したサンプル集です。一部はTypeScriptで書いています。

## 構成

- `AngularJS/`: 画面側のサンプル
  - `basic01`〜`basic03`: 単方向・双方向データバインディング、コントローラー
  - `router.html`、`http.html`、`promise.html`: ルーティング、HTTP通信、Promise
  - `validation.html`、`customFilter.html`、`storage.html`、`cookies.html` など
- `AngularJSServer/`: ASP.NET製のサーバー側プロジェクト
- `AngularJSServer.Tests/`: サーバー側のテスト

## 環境

- .NET Framework 4.5.1
- AngularJS / TypeScript / ASP.NET MVC / ASP.NET Web API

## 開き方

`AngularJS.sln`（画面側）または `AngularJSServer.sln`（サーバー側）をVisual Studioで開きます。
