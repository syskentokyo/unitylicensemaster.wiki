# Version
1.2.0

# About
このライブラリは、AssetStoreからダウンロードしたなどの外部ライブラリなどのライセンスをメモしておける機能を搭載しています。

また、ライセンス一覧をルートフォルダに出力

ライセンス表記が必要なライブラリのみをHTML,Markdwon,テキストファイルとして出力する機能が搭載されています。


# HowTo


## ライセンスファイルの作り方

1. メニューのSyskenTLib > LicenseMaster > CreateConfigを押します
2. コンフィグファイルの保存先を選択(日時付きのファイルが作成されます


### ライセンスファイルの設定の変更の仕方

<img width="558" alt="スクリーンショット 2023-04-21 1 13 47" src="https://user-images.githubusercontent.com/6370321/233425826-e8300198-b5ef-45e5-a5cf-efd1ff1c6327.png">


* ライブラリ名
* メモ
  * 管理用のメモ。UnityEditor上からのみ読みだせます
* 作成日時
* ライセンス
  * MITやAssetStoreなどを選べます
* ライセンス表記が必要か？
  * アプリには、ライセンス表記が必要としたものだけ含まれるようになります。
* ライセンス表記する場合の優先度
* ライセンスの表記内容
  * MITのライセンスなどを記載してください


## ライセンス一覧を更新する仕方

1. メニューのSyskenTLib > LicenseMaster > Outputを押します
2. ファイルが更新されます

Unityプロジェクトからすべてのライセンスファイルを検索します

* 更新されるファイル
  * Assets/SyskenTLib/LicenseMaster/LicenseShowOnlyHtml
    * ライセンス表記が必要なライセンス一覧が表記されたHTMLファイルです。
  * Assets/SyskenTLib/LicenseMaster/LicenseShowOnlyMarkdown
    * ライセンス表記が必要なライセンス一覧が表記されたMarkdownファイルです。
  * Assets/SyskenTLib/LicenseMaster/LicenseShowOnlyTxt
    * ライセンス表記が必要なライセンス一覧が表記されたテキストファイルです。
  * Unityプロジェクトのルートフォルダ/LICENSE_LIST.md
    * このプロジェクトにあったライセンスをすべて表記されます。



## ライセンス表記が必要な一覧をアプリ実行中に取得する仕方

1. LicenseManagerプレファブをシーンに追加します
2. 追加したPrefabのLicenseManagerクラスを別のスクリプトから呼び出せるようにします
3. LicenseManagerクラスのGetLicenseConfigsHTML,GetLicenseConfigsMarkdown,GetLicenseConfigsTxtでそれぞれのファイルを取得できます
4. LicenseManagerクラスのGetLicenseConfigsで個別のライセンスファイルを取得できます。


サンプル

<img width="1185" alt="スクリーンショット 2023-04-21 2 20 17" src="https://user-images.githubusercontent.com/6370321/233441155-c07872bd-066a-4689-9741-c77fe7a34ee3.png">


## ライセンスメモ作成機能

ライセンス設定ファイルと同じフォルダにマークダウンでライセンスの情報を記載します。

すでにファイルが有る場合は作成しません。更新したい場合は、ファイルを削除してから行ってください

1. メニューのSyskenTLib > LicenseMaster > OutputEachLicenseMemoを押します

![スクリーンショット 2023-07-27 0 15 13](https://github.com/syskentokyo/unitylicensemaster/assets/6370321/c1cdada3-b723-4b68-aa8f-a8a167e6fd24)





