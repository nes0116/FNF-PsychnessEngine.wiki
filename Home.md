Welcome to the FNF-PsychnessEngine wiki!

# よくありそうな質問
### Q: 新しいLuaの関数を知りたいです。
A: [Click me!](https://github.com/nes0116/FNF-PsychnessEngine/wiki/Psychness-Lua-Functions)

### Q: 例となるPortなどはありませんか？
A: Psychness Engnineの機能をたくさん使ったPortなどを公開しました。

   コードは好きに取ってもらって構いません。

   [17_Yen](https://www.mediafire.com/file/qt9b4bv3ffo6lgx/17_Yen.zip/file#)からダウンロードできます。

   [VS Impostor Secrets!](https://www.mediafire.com/file/7jlr1g3jqg93p61/VS+Impostor+Secrets!.zip/file)

### Q: 今まで`scripts/`に入れていたScriptはどこに入れればいいのでしょうか？
A: Psychness Engineでは、`scripts/states/PlayState/`がPsych Engineの`scripts/`と同じ役職を持っています。
   
また、Psychness Engineでの`scripts/`内に入っているScriptは、以下のState全てで動作します。
   
- psychlua.CustomState

- states.FreeplayState

- states.MainMenuState

- states.PlayState

- states.TitleState

### Q: Main MenuのScriptの影響で、Mods Menuが開けなくなってしまいました。
A: `modsList.txt`の中にある、`mod名|1`を全て`mod名|0`に置き換えてください。