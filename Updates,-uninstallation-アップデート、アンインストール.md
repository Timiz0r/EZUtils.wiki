# Updates, uninstallation
## Via VCC
In order to update packages, the package feed may need to be selected in VCC.
This is most easily done in the `Manage Project` page.
Selecting repositories here selects the repository for all of VCC, not just the single project.  
![selecting a repository](packagemanagement/select-a-repository.png)

When selected, updating and removing is done in the `Manage Project` page in VCC.  
![update, remove packages](packagemanagement/update-remove-packages.png)

## Old non-VCC versions
Previous EZUtils tools' versions used a different package manager,
and they must be updated in order to continue receiving updates via VCC.

The easiest way to perform this update is to get an updated package [from BOOTH](https://nyanmamu.booth.pm/)
and install that.
Also ensure that the project's `VRChat Package Resolver Tool` is version `0.1.21` or greater.
Adding the package for a single tool will update all tools in the project,
and this must be done once for each project.
There is no need to add the package from BOOTH for each tool you wish to update.

This can also be done manually by first removing every EZUtils package from the package manager,
accessible from the top menu via `Window->Package Manager`.
Then, in VCC, add `https://timiz0r.github.io/EZUtils/` as a user repository.
Finally, add the desired packages back to the project in VCC.

# アップデート、アンインストール
## VCCで
バージョンを更新するには、リポジトリを選択する必要があります。
リポジトリが追加される場合、バージョンの更新と別のパッケージのインストールするには、
ユーザーはVCCで追加されたリポジトリを選択する必要があります。  
![selecting a repository](packagemanagement/select-a-repository.png)

選択されている状態になったら、更新と削除はVCCの`Manage Project`ページで行われます。  
![update, remove packages](packagemanagement/update-remove-packages.png)

## 古いVCC対応していないバージョン
以前のバージョンのツールは別のパッケージマネージャーで管理されていましたが、
VCCで更新を継続できるようにするためにはアップデートする必要があります。

最も簡単な方法は[BOOTHからのパッケージ](https://nyanmamu.booth.pm/)をインストールすることになります。
プロジェクトの`VRChat Package Resolver Tool`がバージョン`0.1.21`以上を確認してください。
１つのパッケージだけで、プロジェクトの全部のパッケージがアップデートされます。
複数のパッケージをアップデートする必要がありませんが、
各プロジェクトでアップデートする必要があります。

手動的な方法もあります。トップメニューからの`Window->Package Manager`で全部のEZUtilsのパッケージを削除して、
VCCで`https://timiz0r.github.io/EZUtils/`のuser repositoryを追加して、VCCで必要なパッケージをインストールすることになります。
