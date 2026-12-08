# 09_transformの種類と順序を実演で確認する

## 個別プロパティと変形関数

`transform` は、複数の**変形関数**を値として指定できるプロパティです。独立したプロパティに対応する関数がありますが、ショートハンド・ロングハンドの関係ではありません。

[個別プロパティと変形関数を比べる](../../../08_%E5%AE%9F%E6%BC%94/html-css/02_09_09_transform-basic.html)

## rotate()の回転方向

[rotate()の回転方向を操作する](../../../08_%E5%AE%9F%E6%BC%94/html-css/02_09_09_rotate-direction.html)

## transformの適用順序

**座標系を変形するという観点では、左から右です。**

- [回転してから、回転後のY方向に移動する](../../../08_%E5%AE%9F%E6%BC%94/html-css/02_09_09_transform-coordinate-step.html)：`transform: rotate(-45deg) translateY(10px);`
- [真下に移動してから、移動後の原点を中心に回転する](../../../08_%E5%AE%9F%E6%BC%94/html-css/02_09_09_transform-coordinate-step-reverse.html)：`transform: translateY(10px) rotate(-45deg);`

ただし、実際にブラウザが回転してから移動するという2段階のアニメーションを行うわけではありません。変形を合成して結果を描画します。
