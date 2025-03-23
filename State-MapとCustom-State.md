# State Mapで制御されるState, Class一覧。

これらのStateは、[setClassFromStateMap](https://github.com/nes0116/FNF-PsychnessEngine/wiki/Psychness-Lua-Functions#setclassfromstatemap)で移動先のStateを変更することが出来ます。

> OptionsState

Default - `"options.OptionsState", {}`

> FlashingState

Default - `"states.FlashingState", {}`

> CreditsState

Default - `"states.CreditsState", {}`

> AchievementsMenuState

Default - `"states.AchievementsMenuState", {}`

> FreeplayState

Default - `"states.FreeplayState", {}`

> MainMenuState

Default - `"states.MainMenuState", {}`

> StoryMenuState

Default - `"states.StoryMenuState", {}`

> TitleState

Default - `"states.TitleState", {}`

# State Mapってなに？

![image](https://github.com/user-attachments/assets/dec98e1c-d568-4c71-aa8f-58b08d9ef487)

State Mapとは、様々なStateに移動する時に使用されるMapです。

どういうことかと言うと、**このエンジンでは、特定のStateへ移動する時にこのState Mapを参照するようになってます。**

![image](https://github.com/user-attachments/assets/09d87f1a-2c23-4603-b521-44f6c54a0bc0)

例として、これはMain Menuのコード。
Freeplayを選択した際にState Mapの`"FreeplayState"`領域に登録されているClassを参照し、ロードするという処理です。

**そして、新しく追加されたLua Functionである[setClassFromStateMap](https://github.com/nes0116/FNF-PsychnessEngine/wiki/Psychness-Lua-Functions#setclassfromstatemap)を使用して、StateMapの好きな領域を、好きなClassに割り当てることが出来ます。**

`setClassFromStateMap("FreeplayState", "states.StoryMenuState", {})`

このコードはその[setClassFromStateMap](https://github.com/nes0116/FNF-PsychnessEngine/wiki/Psychness-Lua-Functions#setclassfromstatemap)を使用し、
StateMapの`"FreeplayState"`領域を`"states.StoryMenuState"`に割り当てるというコード。

このコードを実行するとどうなるかというと、

![story_menu](https://github.com/user-attachments/assets/7ecd42e4-200c-464a-af1a-344f45ed0be6)

な、なんと、これは...。

Freeplayを選択したら、Story Menuがロードされてしまいました。

このように、Freeplay Menuをロードする代わりにStory Menuをロードするようになります。(需要は...？)

というのも、このState MapはCustom Stateを制御する為に作られたと言っても過言ではないんです。

# Custom Stateってなに？

このエンジンのメインである、Custom Stateですが、

その名の通りで、StateをLuaで0から作成することができます。

## Custom Stateを作ってみよう。

![image](https://github.com/user-attachments/assets/d68267ba-9552-40a6-a282-2477d0470139)

下準備として、`scripts/states/MainMenuState`というルートに沿うようにフォルダを作成してみましょう。

その中に、`script.lua`を作成します。(拡張子が`.lua`だったら名前は自由。)

`function onCreatePost()
    setClassFromStateMap("FreeplayState", "psychlua.CustomState", {"CustomFreeplayState"})
end`

作成したLua Scriptにこのコードを貼り付けて、MainMenuでFreeplayを選択してみましょう！**(再読み込みを忘れずに！)**

![Screenshot-2025-03-23 113151](https://github.com/user-attachments/assets/0ae7dea7-dc30-4e3d-baf1-2de5f9f98fa7)

このような画面が出てくれば成功！

この画面は、**｢`CustomFreeplayState`の中にLua Scriptが1つもないよ！｣という警告画面**です。

では、このCustom StateでScriptをロードしてみましょう。

## Custom StateにScriptを追加。

![image](https://github.com/user-attachments/assets/c2a7a3a9-4535-4bf1-ab02-4ab49fb43416)

`scripts/states/CustomFreeplayState`というルートに沿うようにフォルダを作成し、`.lua`ファイルを作成します。

`CustomFreeplayState`という部分は、Custom Stateの名前が入ります。(今作っているCustom Stateの名前が`"CustomFreeplayState"`なので今回の場合そのままでOK)

まず、作成したLua Scriptに以下の処理を追加してください。

`function onUpdatePost(elapsed)
    if keyJustPressed("back") then
        switchState(getClassFromStateMap("MainMenuState")[1], getClassFromStateMap("MainMenuState")[2])
   　end
end`

追加をしたら、Psychness Engineに戻って、Custom Stateを再読み込みしてください。(警告画面で決定キーでもOK)

![Screenshot-2025-03-23 122746](https://github.com/user-attachments/assets/fd2a3991-5603-488f-bce8-33faa430e004)

**なにも見えねぇ...。**

しかしご安心を、さっき追加した処理があります。
Backキーを押してみてください。

![Screenshot-2025-03-23 122918](https://github.com/user-attachments/assets/fb16d409-c912-4d15-a076-94aae2ebd328)

無事に戻ってこれました。

これでCustom Stateを組み立てる作成する準備はできました！