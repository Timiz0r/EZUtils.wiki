# Manual
## Overview
This tool is meant to take any unity gameobject, prefab or not, plus a base prefab asset, and create a prefab variant from that GameObject using the prefab asset as a base. This can be used on VRChat avatars, or really any GameObject and prefab asset. Reasons to use this tool include:
* A newly acquired avatar that is not using prefab variants can be quickly turned into one.
* You typically unpack your avatars but want to start experimenting with the improvements that come with prefab variants.

By using prefab variants correctly, it becomes easier to manage different variations of an avatar.
* When changing the base fbx model in Blender, avatars in Unity receive the changes automatically.
* A common prefab can be used between PC and Quest versions of an avatar.
* Undesired changes to an avatar can be reverted to how things are in the prefab variant, or desired changes can be applied to the prefab variant and thusly other instances of it.

For more information on prefab variants, see [the official Unity documentation](https://docs.unity3d.com/Manual/PrefabVariants.html) on the feature.

## How to use
The tool can be accessed by opening the top menu's EZUtils menu and clicking `Repack prefab`. The first item should be a GameObject from your scene (such as a VRChat avatar), and the second item should be the prefab asset to use as the base (such as the fbx of the avatar). 

Upon clicking `Recreate as prefab`, two things will happen:
1. A new prefab variant will appear in the `Project` window in the same place as the base prefab asset.
2. A new object will appear in the scene -- an instance of the new prefab variant.

![](Repack-Prefab-manual-説明書/tool.png)

Verify that the new GameObject is setup as intended. Since it's not normally possible to turn a GameObject back into a prefab, it's possible that the operation was not entirely successful.

# 説明書
## 紹介
このツールは、UnityのGameObjectとベースとなるプレハブアセットを使って、プレハブアセットをベースとしてそのGameObjectからプレハブバリアントを生成するためのツールです。VRChatのアバター、あるいはどんなGameObjectやプレハブアセットにも使用できます。このツールを使用する理由は例えば…
* プレハブバリアントを使用していない新しく手に入れたアバターは、すぐにプレハブバリアントにすることができます。
* アバターは通常アンパックしますが、プレハブバリアントにして試してみたい。

プレハブバリアントを使用することで、アバターの様々なバリエーションを簡単に管理することができます。
* Blenderでベースとなるfbxモデルを改変すると、Unityのアバターが何もせずに反映されます。
* PC版とQuest版のアバターで共通のプレハブを使用することができます。
* アバターへの必要のない変更はプレハブバリアントの状態に戻すことができて、必要のある改変はプレハブバリアントとそのインスタンスに適用することができます。

プレハブバリアントの詳細については、[Unityの公式ドキュメント](https://docs.unity3d.com/Manual/PrefabVariants.html)を参照してください。

## 使用方法
トップメニューからのEZUtilsを開いて、Repack prefabをクリックしてください。1つ目の所はシーンからのGameObject（VRChatのアバターなど）で、2つ目の所はベースとなるプレハブアセット（アバターのfbxなど）。

`Recreate as prefab`をクリックすると、2つのことが起こります。
1. 新しいプレハブバリアントは`Project`のウインドウにベースプレハブバリアントの同じ場所に生成されます。
2. この新しいプレハブバリアントからの新しいGameObjectがシーンで生成されます。

![](Repack-Prefab-manual-説明書/tool.png)

GameObjectをプレハブに戻すことは通常できなくて、操作が完全に成功していない可能性がありますので、この新しいGameObjectが同じ用に設定されたことを確認してください。