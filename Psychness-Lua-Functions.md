# makeBackDropLuaSprite
### makeBackDropLuaSprite(tag:String, ?image:String = null, ?x:Float = 0, ?y:Float = 0, ?repeatAxes = 'xy', ?spacingX:Float = 0, ?spacingY:Float = 0)

無限ループするスプライトを作成します。

`tag` - スプライトのタグ。

`image` - 使用する画像。

`x` - スプライトのX座標。

`y` - スプライトのY座標。

`repeatAxes` - ループする方向。 ('x', 'y', 'xy')

`spacingX` - ループ間隔のX座標。

`spacingY` - ループ間隔のY座標。

### 例

> **1秒間でX座標が-3移動する縦横に無限ループする星のスプライトを作成。**

`makeBackDropLuaSprite("starBG", "starBG", 0, 0, "xy", 0, 0)`

`setProperty("starBG.velocity.x", -3) `

# makeLuaAlphabet
### makeLuaAlphabet(tag:String, ?text:String = '', ?x:Float = 0, ?y:Float = 0, ?bold:Bool = true)

タイトル画面のイントロで使用されるAlphabetのテキスト(スプライト)を作成します。

`tag` - Alphabetのタグ。

`text` - 表示されるテキスト。

`x` - スプライトのX座標。

`y` - スプライトのY座標。

`bold` - よく使われてるのはtrueの方です。

### 例

> **Friday Night Funkin' と表示されるAlphabetを作成、追加。 (テキストではなくスプライトとして扱うように！)**

`makeLuaAlphabet("alphabet", "Friday Night Funkin'", 0, 0, true)`

`addLuaSprite("alphabet") `

# setAlphabetAlignment
### setAlphabetAlignment(tag:String, alignment:String = 'left')

**AlphabetのAlignmentを変更します。**

`tag` - Alphabetのタグ。

`alignment` - Alignment ('left', 'center', 'right')

### 例

> **タグが'alphabet'のAlphabetテキストのAlignmentを'center'に設定する。**

`setAlphabetAlignment("alphabet", "center")`

# setAlphabetScale
### setAlphabetScale(tag:String, scale:Float)

AlphabetのScaleを設定します。

`tag` - Alphabetのタグ。

`scale` - AlphabetのScale。(1がデフォルト)

### 例

> **タグが'alphabet'のAlphabetテキストのScaleを0.5に設定する。**

`setAlphabetScale("alphabet", 0.5)`

# setAlphabetString
### setAlphabetString(tag:String, text:String)

Alphabetの文字列を変更します。

`tag` - Alphabetのタグ。

`text` - Alphabetの文字列。

### 例

> **タグが'alphabet'のAlphabetテキストの文字列を'Boyfriend'に設定する。**

`setAlphabetString("alphabet", "Boyfriend")`

# switchState
### switchState(?state:String = null, ?variables:Array<Dynamic>, ?skipTransition:Bool = false)

現在のStateを変更します。

![](https://github.com/nes0116/FNF-PsychnessEngine/blob/main/docs/img/package_1.png)
![](https://github.com/nes0116/FNF-PsychnessEngine/blob/main/docs/img/package_2.png)

Stateのパッケージ名を確認するには、**ソースコードを確認し、移動したいStateの一行目にある`package`を確認してください。**

`state` - Stateのクラス名。(パッケージ名も必要！)

`variables` - Stateを生成する際に使用するVariables。

`skipTransition` - Transitionをスキップするかどうか。

### 例

> **MainMenuStateに移動する。**

`switchState("states.MainMenuState", {})`

> **`shouldReset`をtureに設定し、ChartingStateに移動する。**

`switchState("states.editors.ChartingState", {true})`

↓ [ChartingState](https://github.com/nes0116/FNF-PsychnessEngine/blob/main/source/states/editors/ChartingState.hx)の203行目

![image](https://github.com/user-attachments/assets/8a808a3b-afa8-4e48-be78-7e9c0aa05ae8)

> **StateMapの'FreeplayState'に登録されているClassのStateに移動する。**

`switchState(getClassFromStateMap("OptionsState")[1], getClassFromStateMap("OptionsState")[2])`

# setClassFromStateMap
### setClassFromStateMap(name:String, state:String, ?variables:Array<Dynamic>)

StateMapに登録されているClassを変更します。

`name` - StateMap内で変更する領域名。

`state` - Stateのクラス名。(パッケージ名も必要！)

`variables` - Stateを生成する際に使用するVariables。

### 例

> **StateMapの'FreeplayState'の領域のClassを名前がAmongFreeplayStateのCustomStateに変更する。**

![among_freeplay](https://github.com/user-attachments/assets/536bace3-7161-4ff7-95f8-b2c883e32f5b)

`setClassFromStateMap("FreeplayState", "psychlua.CustomState", {"AmongFreeplayState"})`

**これにより、FreeplayStateをロードする時に、名前がAmongFreeplayStateのCustomStateをロードするようになります。**

CustomStateでなくても、上のコードの`"psychlua.CustomState"`の部分を`"states.StoryMenuState"`、`{"AmongFreeplayState"}`の部分を`{}`に変更した場合、MainMenuでFreeplayを選択した時にStoryMenuをロードするというFreeplay大好きくん涙目の状況を作り上げることができます。

![story_menu](https://github.com/user-attachments/assets/b8a732f9-14ee-40cc-ab07-5dba7b918230)

[このスクリプト](https://pastebin.com/raw/1bQK6zHK)をscripts/states/MainMenuStateに入れる事で、この状況を再現することができます。

# getClassFromStateMap
### getClassFromStateMap(name:String)

StateMapに登録されているClassを取得します。

`name` - StateMap内で取得する領域名。

### 例

> StateMapの'StoryMenuState'の領域のClass名を取得する。

getClassFromStateMap("StoryMenuState")

# resetStateMap
### resetStateMap()

StateMapをデフォルトにリセットします。

# openCustomState
### openCustomState(name:String, ?skipTransition:Bool = false)

Custom Stateをロードします。

Custom Stateについて詳しく知るには、[これ](https://github.com/nes0116/FNF-PsychnessEngine/wiki/State-Map%E3%81%A8Custom-State#custom-state%E3%81%A3%E3%81%A6%E3%81%AA%E3%81%AB)を読んでください。

`name` - ロードするCustom Stateの名前。

`skipTransition` - Transitionをスキップするかどうか。

### 例

> `CustomMainMenu`をロードする。

`openCustomState("CustomMainMenu")`

# setStaticVariable
### setStaticVariable(name:String, variable:Dynamic)

Luaで使用できるStatic Variableを設定します。

Static Variableの初期値を設定するには、設定する値に`getStaticVariables("Static variableの名前", 初期値)`を使用してください。

`name` - Static Variableの名前。

`variable` - 設定する値。

### 例

> `CustomMainMenu_curItem`を1に設定する。
> **(他のStatic Variableと混同しないように、前にCustom State名を入れるなどの対策を取ることをおすすめします！)**

`setStaticVariable("CustomMainMenu_curItem", 1)`

> `CustomMainMenu_curItem`の初期値を設定する。(1の場合)
> **(初期値が既に設定されている場合、この処理は無視されます！)**

`setStaticVariable("CustomMainMenu_curItem", getStaticVariables("CustomMainMenu_curitem", 1))`

# getStaticVariable
### getStaticVariable(name:String, ?defaultValue:Dynamic)

Luaで使用できるStatic Variableを取得します。

`name` - Static Variableの名前。

`defaultValue` - Static Variableの初期値。([setStaticVariable](https://github.com/nes0116/FNF-PsychnessEngine/wiki/Psychness-Lua-Functions#setstaticvariable)と併用してください。)

### 例

> `CustomMainMenu_curItem`を取得する。

`getStaticVariable("CustomMainMenu_curItem")`

> `CustomMainMenu_curItem`の初期値を設定する。(1の場合)
> **(初期値が既に設定されている場合、この処理は無視されます！)**

`setStaticVariable("CustomMainMenu_curItem", getStaticVariables("CustomMainMenu_curitem", 1))`

# mouseOverlaps
### mouseOverlaps(object:String)

Mouseカーソルが`object`に触れている場合、trueを返す。

`object` - Objectのタグ。

# makeLuaCamera
### makeLuaCamera(tag:String = null, ?x:Float = 0, y:Float = 0, width:Int = null, height:Int = null, zoom:Float = 1)

Luaで管理できるCameraを作成します。

`tag` - Cameraのタグ。
`x` - Cameraのx座標。
`y` - Cameraのy座標。
`width` - CameraのWidth。
`height` - CameraのHeight。
`zoom` - Cameraのズーム値。

### 例

> `タグが'upper'のCameraを作成、追加。`

`makeLuaCamera("upper")`

`addLuaCamera("upper")`

> タグが'upper'のCameraを作成、`camHUD`の前に追加。 (`states.PlayState`でのみ動作。)

`makeLuaCamera("upper")`

`setCameraOrder("upper", getCameraOrder("hud") - 1)`

# addLuaCamera
### addLuaCamera(tag:String = null, defaultDrawTarget:Bool = false)

Luaで管理できるCameraを追加します。

`tag` - Cameraのタグ。
`defaultDrawTarget` - このCamera(`tag`)をデフォルトとして使用するか。

### 例

> タグが'upper'のCameraを作成、追加。 (デフォルトとして使用する。)

`makeLuaCamera("upper")`

`addLuaCamera("upper", true)`

# getCameraOrder
### getCameraOrder(tag:String = null)

CameraのOrderを取得します。

`tag` - Cameraのタグ。

### 例

> `camOther`のOrderを取得。 (states.PlayStateでのみ動作。)

`getCameraOrder("other")`

# setCameraOrder
### setCameraOrder(tag:String = null, position:Int, defaultDrawTarget:Bool = false)

CameraのOrderを設定します。

`tag` - Cameraのタグ。
`position` - CameraのOrder。
`defaultDrawTarget` - このCamera(`tag`)をデフォルトとして使用するか。

### 例

> タグが'upper'のCameraを`camHUD`の前に追加。 (`states.PlayState`でのみ動作。)

`setCameraOrder("upper", getCameraOrder("hud") - 1)`

# loadWeek
### loadWeek(?name:String = null, ?difficultyNum:Int = -1)

Weekをファイルからロードします。

`name` - ロードするWeekファイルの名前。
`difficultyNum` - `Difficulty.list`内のIndex。

### 例

> `Difficulty.list`内の2番目(0, 1, 2...と続く。)の難易度でWeek1をロード。(デフォルトは['Easy', 'Normal', 'Hard'])

`loadWeek("week1", 2)`

> 難易度BuckでWeek3をロード。

`setPropertyFromClass("backend.Difficulty", "list", {"Buck"})`

`loadWeek("week3", 0)`