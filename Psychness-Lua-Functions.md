# makeBackDropLuaSprite
### makeBackDropLuaSprite(tag:String, ?image:String = null, ?x:Float = 0, ?y:Float = 0, ?repeatAxes = 'xy', ?spacingX:Float = 0, ?spacingY:Float = 0)

無限ループするスプライトを作成します。

`tag` - スプライトのタグ。

`image `- 使用する画像。

`x` - スプライトのX座標。

`y` - スプライトのY座標。

`repeatAxes` - ループする方向。

`spacingX` - ループ間隔のX座標。

`spacingY` - ループ間隔のY座標。

### 例

1秒間でX座標が-3移動する縦横に無限ループする星のスプライトを作成。

`makeBackDropLuaSprite("starBG", "starBG", 0, 0, "xy", 0, 0)`

`setProperty("starBG.velocity.x", -3) `
