# Manual
This tool is meant to take any unity gameobject, prefab or not, plus a base prefab asset, and create a prefab variant from that GameObject using the prefab asset as a base. This can be used on VRChat avatars, or really any GameObject and prefab asset. Reasons to use this tool include:
* A newly acquired avatar that is not using prefab variants can be quickly turned into one.
* You typically unpack your avatars but want to start experimenting with the improvements that come with prefab variants.

By using prefab variants correctly, it becomes easier to manage different variations of an avatar.
* When changing the base fbx model in Blender, avatars in Unity receive the changes automatically.
* A common prefab can be used between PC and Quest versions of an avatar.
* Undesired changes to an avatar can be reverted to how things are in the prefab variant, or desired changes can be applied to the prefab variant and thusly other instances of it.

For more information on prefab variants, see the (official Unity documentation)[https://docs.unity3d.com/Manual/PrefabVariants.html] on the feature.

The tool can be accessed by opening the top menu's EZUtils menu and clicking `Repack prefab`. The first item should be a GameObject from your scene (such as a VRChat avatar), and the second item should be the prefab asset to use as the base (such as the fbx of the avatar). 

Upon clicking `Recreate as prefab`, two things will happen:
1. A new prefab variant will appear in the `Project` windows in the same place as the base prefab asset.
2. A new object will appear in the scene -- an instance of the new prefab variant.

Verify that the new GameObject is setup as intended. Since it's not normally possible to turn a GameObject back into a prefab, it's possible that the operation was not entirely successful.

# 説明書