# 配色：讓使用者選

四個選項都列出來，每個用一句話說感覺，並附主要顏色。能顯示圖片的話，同時給使用者看 A～C 的對照圖 [palettes.png](palettes.png)（簡化示意，不是成品畫面）。

| 選項 | 感覺 |
|---|---|
| A 暖陽草原 | 嫩綠草地、奶油沙灘、珊瑚色點綴，明亮溫暖 |
| B 薄荷海鹽 | 偏藍的薄荷綠、淺灰米沙灘、海藍點綴，清爽安靜 |
| C 秋日果醬 | 橄欖黃綠、焦糖土色、莓果紅點綴，像傍晚的果園 |
| D 自己配 | 使用者給一種心情、1～3 個喜歡的顏色，或一張參考圖 |

也可以混搭，例如「A 的草地配 B 的點綴色」。

## 色票（寫進 `src/world/palette.js`，三組的鍵名相同）

```js
// A 暖陽草原
export const PALETTE = {
  grass: '#a3d58a', grassDeep: '#8cc477', grassLight: '#bfe39c',
  earth: '#dba673', earthDeep: '#c88e5d', earthLight: '#e8bd8c',
  sand: '#f4e1b6', sandWet: '#e2c796', path: '#ecd3a2', pathEdge: '#dcbd86',
  trunk: '#b4855a', trunkDark: '#8f6446',
  leaf: '#8fcf98', leafDeep: '#6db47f', leafLight: '#b5e3a5', pine: '#5f9f78', pineLight: '#77b48a',
  stone: '#ddd6cb', stoneDeep: '#bfb6a9',
  wood: '#e3b27c', woodDark: '#c08a5a', woodDeep: '#9a6a45',
  cream: '#fdf4e6', accent: '#f29a8f', ink: '#4a3a2c',
  seaShallow: '#9fe6dc', seaMid: '#4fc0cf', seaDeep: '#2d86b8',
};
```

```js
// B 薄荷海鹽
export const PALETTE = {
  grass: '#a5d8c0', grassDeep: '#86c2a8', grassLight: '#c6e8d6',
  earth: '#c9b39b', earthDeep: '#ad9680', earthLight: '#dccab5',
  sand: '#f1e9da', sandWet: '#d8cdba', path: '#e6dcc8', pathEdge: '#cfc2aa',
  trunk: '#a68a73', trunkDark: '#7e6757',
  leaf: '#8cc9b8', leafDeep: '#66a99a', leafLight: '#b8e2d2', pine: '#4f8f8a', pineLight: '#6ba8a0',
  stone: '#dbdfe0', stoneDeep: '#b4bcc0',
  wood: '#d8bd9c', woodDark: '#b0906f', woodDeep: '#866b54',
  cream: '#f8f7f2', accent: '#6f9fc8', ink: '#33434d',
  seaShallow: '#bfe6e6', seaMid: '#7fbfd0', seaDeep: '#4a86ad',
};
```

```js
// C 秋日果醬
export const PALETTE = {
  grass: '#cdcb7c', grassDeep: '#b0ae62', grassLight: '#e0dd9e',
  earth: '#c98a5c', earthDeep: '#ab6f47', earthLight: '#dda87c',
  sand: '#f3dcb4', sandWet: '#dabd8f', path: '#ebcb98', pathEdge: '#d3ae79',
  trunk: '#9c6b4c', trunkDark: '#754d38',
  leaf: '#e0a457', leafDeep: '#c67f43', leafLight: '#efc67d', pine: '#7f8f57', pineLight: '#98a76c',
  stone: '#dccfc0', stoneDeep: '#b9a898',
  wood: '#d9a06c', woodDark: '#b0764a', woodDeep: '#865535',
  cream: '#fcf0dd', accent: '#c4566a', ink: '#46302a',
  seaShallow: '#b9dccb', seaMid: '#6fb0ab', seaDeep: '#3d7488',
};
```

實際蓋過後要留意的地方：B 的樹葉和草地最接近，圓樹靠影子才跳得出來；C 的小路和沙灘很接近，交界要用 `pathEdge` 畫清楚，樹葉全年都是橘色。

## 選 D 時怎麼配

1. 依使用者給的心情、顏色或參考圖，提 2～3 組完整色票，各取一個名字，讓他選或混搭。
2. 每組都要補滿上面所有的鍵，並守住下面幾點，島才會維持霧面玩具的感覺：
   - 同一種東西的淺、中、深是同一個色相，只差明度，不用純黑或純灰壓暗。
   - 草地、沙灘、小路、泥土放在一起要分得開；樹冠要比草地深或換色相，不要糊成一片。
   - 大面積（草、沙、葉）用柔和的顏色，最飽和的顏色只留給 `accent`。
   - `ink` 用很深的暖色或冷色，放在 `cream` 上文字要清楚（對比 4.5:1 以上）。
3. 選定後在第 1 階段的地形上實際看一次，允許微調，再往下做。

天空和光線不在色票裡，數值在 features.md「光線」，A～C 可以直接用，選 D 的人在第 5 階段再微調。晚上也要檢查：顏色變暗之後，路和草地仍然分得開。
