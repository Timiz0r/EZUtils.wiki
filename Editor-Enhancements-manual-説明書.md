# Manual
## Overview
This tool adds some useful features to the Unity editor.
* Showing file extensions in the project window, if set to the smallest size
* Automatically showing the Scene view when entering play mode or pausing in play mode
* Installing and selecting Unity Editor languages
* Scene auto-save

## How to use
By default, all features are enabled, but they can be disabled from the top menu's EZUtils menu via the `Editor Enhancements` menu.

### Auto-save
Currently, only scene auto-save is supported. Scenes are saved periodically,
and, if a crash is detected, they can be recovered when Unity is started again.  
![recover from auto save](editorenhancements/en/autosave-recover.png)

The number of auto-saves taken and how often they are taken can be configured.  
![auto save settings](editorenhancements/en/autosave-settings.png)

The scene header can be right-clicked to create auto-saves manually and revert to auto-saves.  
![right click a scene](editorenhancements/en/scene-right-click.png)

# 説明書
## 紹介
このツールは、Unityエディタにいくつかの便利な機能を追加します。
* プロジェクトウィンドウにファイル拡張子を表示する（最小サイズに設定した場合）
* 再生モードに入る時、または再生モードを一時停止する時に、自動的にシーンビューを開く
* Unityエディタの言語のインストールと選択
* シーン自動保存

## 使用方法
ディフォルトで、全部の機能は有効になっている状態ですが、トップメニューからのEZUtilsを開いて、`エディター強化`メニューで無効にすることができます。

### 自動保存
現在、シーンの自動保存のみがサポートされています。シーンは定期的に保存されます。
クラッシュが起こされた場合、Unityが再び起動された時にシーンが復元されます。  
![自動保存から復元する](editorenhancements/jp/autosave-recover.png)

自動保存の数、期間を設定できます  
![自動保存の設定](editorenhancements/jp/autosave-settings.png)

シーンのヘッダーを右クリックすると、手動的に自動保存を取ったり、自動保存から復元したりすることができます。  
![シーンの右クリック](editorenhancements/jp/scene-right-click.png)
