# フッターの縦線は border と疑似要素のどちらで作る？

## 結論

線の高さが項目の高さと同じでよければ、まず `border` を使う。線の高さや位置を項目から独立させたい場合は疑似要素を検討する。

![borderと疑似要素の比較](../../../06_画像/02_img/html-css/02_17_18_footer-separator.svg)

## 1. 今回のデザイン

縦線の指定は幅1px、高さ30px。図では文字のテキストボックスと縦線の高さが同じに見える。

例えば `font-size: 20px; line-height: 1.5;` であれば、行の高さの指定値は `20 × 1.5 = 30px`。

1行の項目で、上下padding・borderや他の要素による高さの増加がなく、実際の項目の高さが30pxなら、左右のborderも30pxの高さになる。文字の描画範囲そのものが30pxという意味ではない。Figma上の寸法とブラウザの寸法が同じになるかは実装で確認する。

## 2. border を使う（今回の第一候補）

SPでは縦並び、PCでは横並びとする既存の構成に追加する。

```scss
@media (width >= 800px) {
  .list {
    flex-direction: row;
    justify-content: center;
    gap: 0;
  }

  .item {
    padding-inline: 30px;
  }

  .item:first-child {
    border-right: 1px solid var(--color-gray);
  }
}
```

- `padding-inline: 30px`：両側に30px。隣り合う項目の文字間には左右のpaddingと線の幅が入る。
- `gap: 0`：SPで設定したgapを解除する。間隔をpaddingとgapで二重に取らない。
- `border-right`：最初の項目の右辺に線を付ける。線の高さはその項目のボーダーボックスの高さに連動する。

項目が3個以上に増える場合は、隣接兄弟セレクタで2個目以降の左側に線を付ける方法もある（先ほどの `:first-child` の指定とは置き換える）。

```scss
.item + .item {
  border-left: 1px solid var(--color-gray);
}
```

## 3. 疑似要素を使う（高さを独立させたい場合）

```scss
@media (width >= 800px) {
  .list {
    flex-direction: row;
    justify-content: center;
    gap: 60px;
  }

  .item + .item {
    position: relative;
  }

  .item + .item::before {
    content: "";
    position: absolute;
    top: 50%;
    left: -30px;
    width: 1px;
    height: 30px;
    background-color: var(--color-gray);
    transform: translate(-50%, -50%);
  }
}
```

`top: 50%` は包含ブロックの高さが基準。`translateY(-50%)` 相当の移動は疑似要素自身の高さが基準。X方向も半分戻すことで1pxの線の中心がgapの中央に来る（margin等なしの場合）。疑似要素は通常フローから外れ、項目のサイズや間隔を決めない。

上記2つの方法を同時に適用する必要はない。

## 4. 比較

| 項目 | border | 疑似要素（absoluteの例） |
| --- | --- | --- |
| 高さ | 項目に連動 | 独立して指定 |
| 位置 | ボックスの辺 | inset等で調整 |
| レイアウト | borderの幅がボックスモデルに入る | 通常フローから外れる |
| 記述 | 少ない | 比較的多い |
| 向いている場面 | 高さを揃える | 短い・長い線、独立した装飾 |

## 5. 検証

[HTMLデモを開く](../../../07_実演/html-css/02_17_18_footer-separator.html)

初期値はline-height 30px、上下padding 0px、疑似要素の高さ30px。行の高さを60pxに変えると、borderは60px、疑似要素は30pxのままになる。上下paddingでも同じ違いを確認できる。

## 覚えること

**要素の辺を装飾するなら border。要素とは別の形状や位置を管理するなら疑似要素。**

今回の図では線の高さが項目に揃うので、absoluteやtransformを持ち込まなくても実現できる。
