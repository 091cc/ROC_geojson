# ROC_geojson

**中華民國全圖（省級行政區 GeoJSON）**
Provincial-level GeoJSON of the Republic of China (1947–1949 administrative layout)

[線上預覽 Live demo](https://091cc.github.io/ROC_geojson/) ・ [GeoJSON 檔案 Data file](./begonia.geo.json) ・ [MIT License](./LICENSE)

[中文](#中文) | [English](#english)

---

## 中文

### 簡介

本專案提供一份中華民國全圖的省級行政區 GeoJSON（`begonia.geo.json`，取名自「秋海棠」），共 **38 個**省級單位（35 省、海南特別行政區、西藏地方、蒙古地方），每個省都附有中文名、英文名、中心座標與行政區域代碼，可直接用在 Leaflet、D3、Mapbox、QGIS、geopandas 等工具。

### 線上預覽

<https://091cc.github.io/ROC_geojson/>

### 檔案說明

| 檔案 | 說明 |
| --- | --- |
| `begonia.geo.json` | 省級行政區 GeoJSON（`FeatureCollection`，座標為經緯度） |
| `index.html` | 線上預覽頁面（GitHub Pages） |
| `LICENSE` | MIT License |

### 直接引用

```text
https://raw.githubusercontent.com/091cc/ROC_geojson/main/begonia.geo.json
```

### 欄位說明

每個 Feature 的 `properties` 如下：

| 欄位 | 型別 | 說明 | 範例 |
| --- | --- | --- | --- |
| `PROVINCENAME` | string | 中文名稱 | `"江西省"` |
| `PROVINCENAME_EN` | string | 英文名稱 | `"Kiangsi Province"` |
| `center` | [number, number] | 中心座標 `[經度, 緯度]`，取小數點後 4 位 | `[116.1252, 27.4397]` |
| `admin_code` | string | 行政區域代碼（兩位數，保留前面的 0） | `"04"` |

說明：

- `center` 是該省所有範圍的外框（最小、最大經緯度）的正中央，不保證落在省界內，形狀不規則的省份（例如遼寧、福建、廣東）可能偏到邊上或海上。
- `admin_code` 取自行政院主計總處〈中華民國各省（市）縣（市）行政區域代碼〉各省標題前的兩位數字（[法規頁面](https://law.dgbas.gov.tw/LawContent.aspx?id=GL000555)；該法規已於民國 94 年 10 月 3 日廢止）。該法規把臺北市、高雄市列在臺灣省標題下，本檔沒有單獨的這兩個市。
- 中文名稱與該法規一致（例如「臺灣省」用「臺」，「海南特別行政區」「西藏地方」「蒙古地方」）。
- 英文名稱為威妥瑪拼音舊式拼法。其中安東、遼北、松江、合江、嫩江、興安六省的英文名稱為編者自行拼寫，並非出自官方資料。

### 省份與代碼對照

| 代碼 | 中文 | 英文 | 代碼 | 中文 | 英文 |
| --- | --- | --- | --- | --- | --- |
| 01 | 江蘇省 | Kiangsu Province | 20 | 甘肅省 | Kansu Province |
| 02 | 浙江省 | Chekiang Province | 21 | 寧夏省 | Ningsia Province |
| 03 | 安徽省 | Anhwei Province | 22 | 青海省 | Tsinghai Province |
| 04 | 江西省 | Kiangsi Province | 23 | 綏遠省 | Suiyuan Province |
| 05 | 湖北省 | Hupeh Province | 24 | 察哈爾省 | Chahar Province |
| 06 | 湖南省 | Hunan Province | 25 | 熱河省 | Jehol Province |
| 07 | 四川省 | Szechwan Province | 26 | 遼寧省 | Liaoning Province |
| 08 | 西康省 | Sikang Province | 27 | 安東省 | Antung Province |
| 09 | 福建省 | Fukien Province | 28 | 遼北省 | Liaopei Province |
| 10 | 臺灣省 | Taiwan Province | 29 | 吉林省 | Kirin Province |
| 11 | 廣東省 | Kwangtung Province | 30 | 松江省 | Sungkiang Province |
| 12 | 廣西省 | Kwangsi Province | 31 | 合江省 | Hokiang Province |
| 13 | 雲南省 | Yunnan Province | 32 | 黑龍江省 | Heilungkiang Province |
| 14 | 貴州省 | Kweichow Province | 33 | 嫩江省 | Nunkiang Province |
| 15 | 河北省 | Hopeh Province | 34 | 興安省 | Hsingan Province |
| 16 | 山東省 | Shantung Province | 35 | 新疆省 | Sinkiang Province |
| 17 | 河南省 | Honan Province | 36 | 海南特別行政區 | Hainan Special Administrative Region |
| 18 | 山西省 | Shansi Province | 37 | 西藏地方 | Tibet Territory |
| 19 | 陝西省 | Shensi Province | 38 | 蒙古地方 | Mongolia Area |

### 使用範例

**Leaflet**

```html
<div id="map" style="height: 600px"></div>
<script>
  const map = L.map('map').setView([35, 108], 4);
  fetch('https://raw.githubusercontent.com/091cc/ROC_geojson/main/begonia.geo.json')
    .then(r => r.json())
    .then(data => {
      L.geoJSON(data, {
        style: { weight: 1, fillOpacity: 0.2 },
        onEachFeature: (f, layer) =>
          layer.bindTooltip(`${f.properties.admin_code} ${f.properties.PROVINCENAME}`),
      }).addTo(map);
    });
</script>
```

**JavaScript：用代碼查省份**

```js
const res = await fetch('https://raw.githubusercontent.com/091cc/ROC_geojson/main/begonia.geo.json');
const data = await res.json();
const byCode = Object.fromEntries(data.features.map(f => [f.properties.admin_code, f]));
console.log(byCode['29'].properties.PROVINCENAME); // 吉林省
```

**Python（geopandas）**

```python
import geopandas as gpd

gdf = gpd.read_file('https://raw.githubusercontent.com/091cc/ROC_geojson/main/begonia.geo.json')
print(gdf[['admin_code', 'PROVINCENAME', 'PROVINCENAME_EN']])
gdf[gdf['admin_code'] == '29'].plot()
```

### 資料說明

- 東北地區採 1947–1949 年的省級配置（遼寧、安東、遼北、吉林、松江、合江、黑龍江、嫩江、興安九省）。各省之間的分界線取自 Virtual Shanghai 的 [Provinces in Republican China](https://www.virtualshanghai.net/地圖/底圖?ID=2210) 圖層，並以本檔原有的東北外框（海岸線與和鄰省的交界）為準切分，所以只有東北九省之間的內部分界線來自該圖層。使用前請自行確認該資料來源的授權條款。
- 金門、馬祖屬福建省，澎湖屬臺灣省。
- 邊界為近似描繪，不適合作為測量、法律或行政用途的依據。

### 已知問題

- 熱河省與河北省、察哈爾省與河北省的交界處有極小範圍的重疊（以 0.02 度網格檢查，僅十餘格）。

### 授權

本專案以 [MIT License](./LICENSE) 授權。引用的第三方資料來源請依其各自條款使用。

---

## English

### Overview

This repository provides a provincial-level GeoJSON of the Republic of China (`begonia.geo.json`). It contains **38** first-level units (35 provinces, Hainan Special Administrative Region, Tibet Territory and Mongolia Area). Each feature carries its Chinese name, English name, a center coordinate and an administrative code, so it can be used directly with Leaflet, D3, Mapbox, QGIS, geopandas and similar tools.

### Live demo

<https://091cc.github.io/ROC_geojson/>

### Files

| File | Description |
| --- | --- |
| `begonia.geo.json` | Provincial GeoJSON (`FeatureCollection`, longitude/latitude) |
| `index.html` | Live demo page (GitHub Pages) |
| `LICENSE` | MIT License |

Direct URL:

```text
https://raw.githubusercontent.com/091cc/ROC_geojson/main/begonia.geo.json
```

### Properties

| Field | Type | Description | Example |
| --- | --- | --- | --- |
| `PROVINCENAME` | string | Chinese name | `"江西省"` |
| `PROVINCENAME_EN` | string | English name | `"Kiangsi Province"` |
| `center` | [number, number] | Center `[lon, lat]`, 4 decimal places | `[116.1252, 27.4397]` |
| `admin_code` | string | Two-digit administrative code (leading zero kept) | `"04"` |

Notes:

- `center` is the midpoint of the feature's bounding box (min/max longitude and latitude). It is not guaranteed to lie inside the province, especially for irregular shapes.
- `admin_code` comes from the numbering of the provinces in the Directorate-General of Budget, Accounting and Statistics regulation "中華民國各省（市）縣（市）行政區域代碼" ([source](https://law.dgbas.gov.tw/LawContent.aspx?id=GL000555); the regulation was abolished on 3 Oct 2005). In that regulation Taipei and Kaohsiung cities are listed under the Taiwan Province heading; this file has no separate features for them.
- Chinese names follow that regulation. English names use older Wade–Giles-style spellings; the names for Antung, Liaopei, Sungkiang, Hokiang, Nunkiang and Hsingan were romanized by the maintainer and are not from an official source.

See the Chinese section above for the full code table.

### Usage

```js
const res = await fetch('https://raw.githubusercontent.com/091cc/ROC_geojson/main/begonia.geo.json');
const data = await res.json();
const byCode = Object.fromEntries(data.features.map(f => [f.properties.admin_code, f]));
console.log(byCode['29'].properties.PROVINCENAME_EN); // Kirin Province
```

```python
import geopandas as gpd

gdf = gpd.read_file('https://raw.githubusercontent.com/091cc/ROC_geojson/main/begonia.geo.json')
print(gdf[['admin_code', 'PROVINCENAME', 'PROVINCENAME_EN']])
```

### Data notes

- Northeast China uses the 1947–1949 layout (nine provinces: Liaoning, Antung, Liaopei, Kirin, Sungkiang, Hokiang, Heilungkiang, Nunkiang, Hsingan). The dividing lines between these nine provinces come from the *Provinces in Republican China* layer on [Virtual Shanghai](https://www.virtualshanghai.net/地圖/底圖?ID=2210); the outer boundary of the region (coastline and borders with neighboring provinces) is kept from the original file. Please check the source's terms before reuse.
- Kinmen and Matsu belong to Fukien Province; Penghu belongs to Taiwan Province.
- Boundaries are approximate and not suitable for surveying, legal or administrative purposes.

### Known issues

- There is a very small overlap along the borders between Jehol and Hopeh, and between Chahar and Hopeh (a dozen or so cells on a 0.02° grid).

### License

Released under the [MIT License](./LICENSE). Third-party data sources remain subject to their own terms.
