# Manual
## Overview
This tool generates .unitypackage files that, when imported into a Unity project, will install a VPM package to the project.
The user package feed will also become available in VCC.

This is useful for distributing VPM/VCC-compatible packages without having to instruct users on how to add one's
package feed to VCC and what package to install.

## How to use
The tool be accessed from the top menu bar via `EZUtils->VPM .unitypackage Creator`.
Enter in the URL for the index.json of the VPM repository, as well as the package name.
Finally, click `Create` to create a .unitypackage, which can be found in `Assets/EZUtils/Editor/VPMUnityPackage`.  
![create a package](VPM-VCC-.unitypackage-Creator-manual-説明書/create-a-package.png)

Note that users will need to select the newly-added repository in VCC
in order to be able to change versions and install other packages in the repository.
This is most easily done in the `Manage Project` page.
Selecting repositories here selects the repository for all of VCC, not just the single project.  
![selecting a repository](VPM-VCC-.unitypackage-Creator-manual-説明書/select-a-repository.png)

# 説明書
## 紹介
このツールは特別な.unitypackageファイルを生成する。Unityプロジェクトにこの.unitypackageをインポートすると、プロジェクトにVPMパッケージをインストールします。VCCのuser package feedも自動的に設定します。

このツールでは、VPM/VCCのパッケージを簡単に配布することができます。user package feedを追加する方法と、どのパッケージをインストールするかを、ユーザーに説明する必要がなくなります。

## 使用方法
トップメニューからのEZUtilsを開いて、MMD avatar testerをクリックするとツールが開きます。
VPMのリポジトリとパッケージの名前を入力して、`Create`のボタンをクリックすると
`Assets/EZUtils/Editor/VPMUnityPackage`のフォルダーに.unitypackageが生成されます。  
![パッケージの生成](VPM-VCC-.unitypackage-Creator-manual-説明書/create-a-package.png)

【注意】  
リポジトリが追加される場合、バージョンの変更と別のパッケージのインストールできるようにするため、
ユーザーはVCCで追加されたリポジトリを選択する必要があります。
`Manage Project`のページで最も簡単にできます。
ここでリポジトリを選択すると、単一のプロジェクトだけではなくて、VCC全体のリポジトリを選択します。  
![selecting a repository](VPM-VCC-.unitypackage-Creator-manual-説明書/select-a-repository.png)
