# 視覺風格、檔案結構、地圖

## 視覺風格

- 材質統一用一個 `mat(color, opts)`：`MeshPhysicalMaterial`，`roughness 0.74`、`metalness 0`、`sheen 0.32`、`sheenRoughness 0.8`、`sheenColor #fff`，同色同參數共用快取。不描邊、不用卡通 shader。
- 色票由使用者在第 0 步選定，寫在 `src/world/palette.js` 的 `PALETTE`，見 [palettes.md](palettes.md)。地形、植物、海水都從這裡取色。小屋的主題色、居民、光線不在 `PALETTE`，跟著各自的資料走。
- 形狀：圓角方塊（`RoundedBoxGeometry`）、凹凸團塊 `lumpy()`（球體加雜訊位移，用在樹冠、灌木、岩石）、物件底下放柔和的接觸陰影圓片。
- 數量和大小：居民高約 1.2、門高約 1.4、小屋高 3.3～3.7；樹約 50 棵，高約居民的 2 倍；灌木約 30 叢、路燈 10 盞上下。
- 效能：不會動的裝飾用 `bakeStatic()` 合併成少數幾個網格。只差在顏色的零件要共用一個材質，把顏色寫在頂點上（`vertexColors`）再合併；只依材質合併的話，每種顏色都會多一個網格。陰影只開一盞方向光，用 `PCFShadowMap`（新版 three.js 已移除 `PCFSoftShadowMap`）；手機（390px 寬）也要順。看全島時參考：合併做好時繪製約 50 次，超過 120 次就要檢查合併；三角形上限約 50 萬（`renderer.info.render`，含陰影）。

## 檔案結構（每個檔案一個職責）

```
index.html, vite.config.js（base: '/mini-world/'）, vercel.json
island.md           第 0 步問出來的島主、小屋、居民、配色
src/site.js         島名、副標、「關於」的介紹和出處
src/boot.js         先顯示載入畫面，再載入 main.js
src/main.js         場景、鏡頭、點擊、轉場、主迴圈
src/ui.js           介紹卡、對話泡泡、光線切換、設定選單
src/houses.js       小屋名冊 HOUSES、樹洞 HOLLOW、STATUS_LABEL、正式網域 DOMAIN、houseUrl()
src/sound.js        Web Audio 合成音效；src/music.js 背景音樂（預設關）
src/world/palette.js PALETTE 色票（換配色只改這裡）
src/world/kit.js    mat、rbox、lumpy、雜訊、接觸陰影、bakeStatic
src/world/layout.js 地圖本體：heightAt()、LOTS、HOLLOW_SITE、SITES、設施、GRAPH、POIS、OBSTACLES
src/world/terrain.js  把地面、海、植物、設施組起來（plants.js、props.js、ocean.js）
src/world/buildings.js 各小屋外觀 BUILDERS（一開始只有島主的小屋，之後加一間寫一個）、施工中、空地、樹洞
src/world/doors.js  會開關的門
src/world/lighting.js 早上／午後／晚上 MOODS（預設跟當地時間；?time= 可指定）
src/characters/index.js 居民名冊；behaviors.js 行為清單；walker.js 走路；residents.js 建立居民 spawnResident()、執行行為；critter.js 動物的模型
```

使用者改了部署路徑時，`base` 跟著改。

## 地圖（`layout.js`，`heightAt(x, z)` 是整座島高度的唯一來源）

- 座標軸：+z 是畫面前方，+x 是右邊，1 單位約 1 公尺。下面只給方位，實際座標自己定，定好後從上方看一次，確認設施、小路和屋地沒有互相重疊，再繞到島的背面看一次。
- 高度分兩個函式：`groundAt` 是地面本身，給地形網格和海水深淺用；`heightAt` 是站上去的高度，等於 `groundAt` 再加上階梯踏階和碼頭木板，給居民和物件用。
- 島半徑約 25，海岸線用 `coastR(θ)`（幾個正弦疊加的不規則圓），外面是海，海床 -3.4。
- 四層高度：沙灘 0.45、主台地 1.5、後方高台 3.2、高台上的山頂 4.9。台地邊緣用平滑步階（smoothstep），不要垂直懸崖描線。
- 設施的整個底座都要著地。只看中心點的高度不夠：沿著底座外緣取一圈 `groundAt`，和中心的差超過 0.1 就是懸空。山頂的燈塔和長椅最容易發生，因為山頂小，後面又靠近海岸，高台那一層會先往下掉。做法是在 `layersAt` 裡替它們補一塊平地，高台和山頂兩層一起補，半徑比底座大 0.35 以上；底座再往地下多做 0.15，蓋住地面的小起伏。從島的後方和兩側也要截圖看，正面看不到。
- 前方偏右有沙灘；中央廣場（噴水池）；左邊一個池塘；主台地右邊兩塊田（玉米、番茄；果實的顏色跟著 `layout.js` 的 `FIELDS` 資料走，不用 `accent`，不然有的配色會長出藍番茄）；山頂有燈塔；右前方伸出木棧碼頭；4 張長椅（岬角看海、沙灘上方、燈塔旁、廣場邊）。
- 路牌只指方向，不寫字。
- 高的樹不種在小屋、池塘、田、長椅、燈塔的正前方（+z 側約 3～7），不然看全島時會被擋住。
- 台地之間至少 3 條階梯或坡道（石階 2 條、通往沙灘的木階 1 條），階梯兩個函式都要算進去：`groundAt` 是平順的斜坡，`heightAt` 是一階一階的。階梯兩側的坡面畫成泥土色，左右過渡約 0.85，太窄會有鋸齒和綠邊。
- 5 塊屋地 `LOTS`：0 右邊水邊、1 高台中央、2 高台左邊、3 左前方、4 高台右邊；每塊有 `x, z, rotY, front, r`：`rotY` 是門面對的方向（0＝朝前方），`front` 是門前站位的座標 `[x, z]`，`r` 是整地半徑，約 2.9。屋地外緣離台地邊緣 0.5 以上，不然整平的地面會懸在台地外（高台右邊的 4 最容易發生）。樹洞 `HOLLOW_SITE` 在池塘後面。`SITES = [...LOTS, HOLLOW_SITE]` 用來整地和讓花草避開。
- 走路網 `GRAPH`（節點＋邊，A* `findPath`）連到每間小屋門前、廣場（節點繞著噴水池排一圈，不要放在正中央）、碼頭、田、燈塔、長椅、沙灘；行為目的地 `POIS`；樹、路燈、灌木放置時用 `addObstacle()` 登記，居民走路用 `steer()` 繞開。節點和邊只放在平地、階梯或碼頭上，離台地邊緣至少 1.5，不要踩在邊坡上；山頂很小，長椅的站位可以放在椅子側邊，不一定要在正前方。路燈和樹不要壓在邊上，不然居民繞開時會被擠到斜坡。
