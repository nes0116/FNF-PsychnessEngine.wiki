Welcome to the FNF-PsychnessEngine wiki!

# よくありそうな質問
### Q: アップデートのやり方(重要！)
A: Psychness Engine 0.2からアップデートの方法がちょっと変わります！
1. [Psychness Engine 0.1.3](https://github.com/nes0116/FNF-PsychnessEngine/releases/tag/0.1.3)をダウンロードしてください。
![image](https://github.com/user-attachments/assets/7363d64f-3518-4400-92dd-8e71fac68b57)
2. Psychness Engine 0.2以降の入手したいバージョンをダウンロード。
3. ダウンロードしたzipファイルを解凍し、[Psychness Engine 0.1.3](https://github.com/nes0116/FNF-PsychnessEngine/releases/tag/0.1.3)へ全て上書きする。
![image](https://github.com/user-attachments/assets/75055791-e62d-4e20-a9d6-5f10aecd925c)
![image](https://github.com/user-attachments/assets/67020677-4647-4ee6-a31f-ce269d3df0e9)
4. 完了！

### Q: 新しいLuaの関数を知りたいです。
A: [Click me!](https://github.com/nes0116/FNF-PsychnessEngine/wiki/Psychness-Lua-Functions)

### Q: 例となるPortなどはありませんか？
A: Psychness Engineの機能をたくさん使ったPortなどを公開しました。

   コードは好きに取ってもらって構いません。

 - [17_Yen](https://www.mediafire.com/file/qt9b4bv3ffo6lgx/17_Yen.zip/file#)

 - [VS Impostor Secrets!](https://www.mediafire.com/file/7jlr1g3jqg93p61/VS+Impostor+Secrets!.zip/file)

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