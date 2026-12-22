# 視覺風格、檔案結構、地圖

## 視覺風格

- 材質統一用一個 `mat(color, opts)`：`MeshPhysicalMaterial`，`roughness 0.74`、`metalness 0`、`sheen 0.32`、`sheenRoughness 0.8`、`sheenColor #fff`，同色同參數共用快取。不描邊、不用卡通 shader。
- 色票由使用者在第 0 步選定，寫在 `src/world/palette.js` 的 `PALETTE`，見 [palettes.md](palettes.md)。地形、植物、海水都從這裡取色。小屋的主題色、居民、光線不在 `PALETTE`，跟著各自的資料走。
- 形狀：圓角方塊（`RoundedBoxGeometry`）、凹凸團塊 `lumpy()`（球體加雜訊位移，用在樹冠、灌木、岩石）、物件底下放柔和的接觸陰影圓片。
- 效能：不會動的裝飾用 `bakeStatic()` 依材質合併成少數幾個網格；陰影只開一盞方向光；手機（390px 寬）也要順。

## 檔案結構（每個檔案一個職責）

```
index.html, vite.config.js（base: '/mini-world/'）, vercel.json
island.md           第 0 步問出來的島主、小屋、居民、配色
src/site.js         島名、副標、「關於」的介紹和出處
src/boot.js         先顯示載入畫面，再載入 main.js
src/main.js         場景、鏡頭、點擊、轉場、主迴圈
src/ui.js           介紹卡、對話泡泡、光線切換、設定選單
src/houses.js       小屋名冊 HOUSES、樹洞 HOLLOW、STATUS_LABEL、houseUrl()
src/sound.js        Web Audio 合成音效；src/music.js 背景音樂（預設關）
src/world/palette.js PALETTE 色票（換配色只改這裡）
src/world/kit.js    mat、rbox、lumpy、雜訊、接觸陰影、bakeStatic
src/world/layout.js 地圖本體：heightAt()、LOTS、HOLLOW_SITE、SITES、設施、GRAPH、POIS、OBSTACLES
src/world/terrain.js  把地面、海、植物、設施組起來（plants.js、props.js、ocean.js）
src/world/buildings.js 各小屋外觀 BUILDERS（一開始只有島主的小屋，之後加一間寫一個；屋頂共用 gableRoof／hipRoof／coneRoof）、施工中、空地、樹洞
src/world/doors.js  會開關的門
src/world/lighting.js 早上／午後／晚上 MOODS（預設跟當地時間；?time= 可指定）
src/characters/index.js 居民名冊；behaviors.js 行為清單；walker.js 執行；critter.js 島主的模型
```

使用者改了部署路徑時，`base` 跟著改。

## 地圖（`layout.js`，`heightAt(x, z)` 是整座島高度的唯一來源）

- 島半徑約 25，海岸線用 `coastR(θ)`（幾個正弦疊加的不規則圓），外面是海，海床 -3.4。
- 四層高度：沙灘 0.45、主台地 1.5、後方高台 3.2、高台上的山頂 4.9。台地邊緣用平滑步階（smoothstep），不要垂直懸崖描線。
- 前方偏右有沙灘；中央廣場（噴水池）；左邊一個池塘；主台地右邊兩塊田（玉米、番茄）；山頂有燈塔；右前方伸出木棧碼頭；4 張長椅（岬角看海、沙灘上方、燈塔旁、廣場邊）。
- 台地之間至少 3 條階梯或坡道（石階 2 條、通往沙灘的木階 1 條），階梯也寫進 `heightAt`。
- 5 塊屋地 `LOTS`：0 右邊水邊、1 高台中央、2 高台左邊、3 左前方、4 高台右邊；每塊有 `x, z, rotY, front, r`。樹洞 `HOLLOW_SITE` 在池塘後面。`SITES = [...LOTS, HOLLOW_SITE]` 用來整地和讓花草避開。
- 走路網 `GRAPH`（節點＋邊，A* `findPath`）連到每間小屋門前、廣場、碼頭、田、燈塔、長椅、沙灘；行為目的地 `POIS`；樹、路燈、灌木放置時用 `addObstacle()` 登記，居民走路用 `steer()` 繞開。
