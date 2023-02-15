# Installation
## Via booth.pm
The easiest way to install a package is via the respective booth.pm page. Simply download and install the .unitypackage, which will automatically install both the intended tool and the package manager that can be used to update it in the future.

[Booth](https://nyanmamu.booth.pm/)

## Via EZUtils Package Manager
If an EZUtils tool has been installed before, then EZUtils Package Manager was also likely installed, which can be found and opened from the EZUtils menu. Select the version of the package you would like to install, and click the Install button.

TODO: image

## Manual
Locate the intended package and version from [the package list](https://dev.azure.com/timiz0r/EZUtils/_artifacts/feed/EZUtils). 

In Windows, navigate to the Unity project's Packages folder. Open the `manifest.json` file in a text editor such as Notepad.

First, either add this `scopedRegistries` section, or add the scoped registry to the existing section.

```json
  "scopedRegistries": [
    {
      "name": "EZUtils",
      "url": "https://pkgs.dev.azure.com/timiz0r/EZUtils/_packaging/EZUtils/npm/registry/",
      "scopes": [
        "com.timiz0r.ezutils"
      ]
    }
  ]
```

Then, add the package to the `dependencies` section. For instance...

```json
{
  "dependencies": {
    "com.timiz0r.ezutils.ezfxlayer": "1.0.0"
  }
}
```

# インストール
## booth.pmから
パッケージのインストールは、BOOTHからのパッケージで最も簡単な方法です。

販売ページから.unitypackageをダウンロードして、インストールするだけです。そして、インストールしようとしているツールと今後アップデートするためのパッケージマネージャーが自動的にインストールされます。

[Booth](https://nyanmamu.booth.pm/)

## EZUtilsパッケージマネージャーから
If an EZUtils tool has been installed before, then EZUtils Package Manager was also likely installed, which can be found and opened from the EZUtils menu. Select the version of the package you would like to install, and click the Install button.

もしEZUtilsのツールがインストールされたことがある場合、EZUtilsパッケージマネージャーはすでにインストールされているはずです。EZUtilsのメニューからEZUtilsパッケージマネージャーを開けて、インストールしたいバージョンを選択してインストールボタンをクリックすると、パッケージがインストールします。

TODO: image

## Manual
Locate the intended package and version from [the package list](https://dev.azure.com/timiz0r/EZUtils/_artifacts/feed/EZUtils). 
[パッケージ一覧から](https://dev.azure.com/timiz0r/EZUtils/_artifacts/feed/EZUtils)目的のパッケージとバージョンを探してください。

Windowsで、UnityプロジェクトのPackagesのフォルダを開けて、 メモ帳などのテキストエディタであのフォルダにあるmanifest.jsonのファイルを開けます。

まず、この`scopedRegistries`のセクションを追加するか、すでに既存しているセクションにこのスコープ付きレジストリを追加してください。例えば…

```json
  "scopedRegistries": [
    {
      "name": "EZUtils",
      "url": "https://pkgs.dev.azure.com/timiz0r/EZUtils/_packaging/EZUtils/npm/registry/",
      "scopes": [
        "com.timiz0r.ezutils"
      ]
    }
  ]
```

そして、`dependencies`のセクションにパッケージを追加してください。

```json
{
  "dependencies": {
    "com.timiz0r.ezutils.ezfxlayer": "1.0.0"
  }
}
```