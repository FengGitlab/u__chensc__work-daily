# WebGIS知识

## 基础概念

### 坐标系

在[ArcGIS](https://baike.baidu.com/item/ArcGIS/8738161?fromModule=lemma_inlink)中，经常会接触到投影坐标 [3] 、地理坐标以及垂直坐标。而很多人对于这种坐标的定义不是太清楚，下面是[地理国情监测云平台](https://baike.baidu.com/item/地理国情监测云平台/732230?fromModule=lemma_inlink)总结的这几个坐标的具体定义。

#### 投影坐标

[投影坐标系](https://baike.baidu.com/item/投影坐标系/3589518?fromModule=lemma_inlink)在二维平面中进行定义。与地理坐标系不同，在[二维空间](https://baike.baidu.com/item/二维空间/10718937?fromModule=lemma_inlink)范围内，投影坐标系的长度、角度和面积恒定。投影坐标系始终基于地理坐标系，而后者则是基于球体或[旋转椭球体](https://baike.baidu.com/item/旋转椭球体/7143257?fromModule=lemma_inlink)的。

在投影坐标系中，通过格网上的 x,y 坐标来标识位置，其原点位于格网中心。每个位置均具有两个值，这两个值是相对于该中心位置的坐标。一个指定其水平位置，另一个指定其垂直位置。这两个值称为 x 坐标和 y 坐标。采用此[标记法](https://baike.baidu.com/item/标记法/22293427?fromModule=lemma_inlink)，原点坐标是 x = 0 和 y = 0。

在等间隔水平线和垂直线的格网化网络中，中央水平线称为 x 轴，而中央垂直线称为 y 轴。在 x 和 y 的整个范围内，单位保持不变且间隔相等。原点上方的水平线和原点右侧的垂直线具有正值;下方或左侧的线具有负值。四个象限分别表示正负 X 坐标和 Y 坐标的四种可能组合。

在地理坐标系中[处理数据](https://baike.baidu.com/item/处理数据/18940739?fromModule=lemma_inlink)时，有时用 X 轴表示经度值并用 Y 轴表示纬度值很有用。

#### 地理坐标

地理坐标系 (GCS) 使用三维球面来定义地球上的位置。GCS 往往被误称为[基准面](https://baike.baidu.com/item/基准面/5261730?fromModule=lemma_inlink)，而基准面仅是 GCS 的一部分。GCS 包括角度[测量单位](https://baike.baidu.com/item/测量单位/7854563?fromModule=lemma_inlink)、本初子午线和基准面(基于旋转椭球体)。

可通过其经度和纬度值对点进行引用。经度和纬度是从地心到地球表面上某点的测量角。通常以度或百分度为单位来测量该角度。图1将地球显示为具有经度和纬度值的地球。

在球面系统中，水平线(或东西线)是等纬度线或纬线。垂直线(或南北线)是等经度线或经线。这些线包络着地球，构成了一个称为经纬网的格网化网络。

位于两极点中间的纬线称为赤道。它定义的是零纬度线。零经度线称为本初子午线。对于绝大多数地理坐标系，本初子午线是指通过英国格林尼治的经线。其他国家/地区使用通过伯尔尼、波哥大和巴黎的经线作为本初子午线。经纬网的原点 (0,0) 定义在赤道和本初子午线的交点处。这样，地球就被分为了四个地理象限，它们均基于与原点所成的罗盘方位角。南和北分别位于赤道的下方和上方，而西和东分别位于本初子午线的左侧和右侧。

通常，经度和纬度值以十进制度为单位或以度、分和秒 (DMS) 为单位进行测量。维度值相对于赤道进行测量，其范围是 -90°(南极点)到 +90°(北极点)。经度值相对于本初子午线进行测量。其范围是 -180°(向西行进时)到 180°(向东行进时)。如果本初子午线是格林尼治子午线，则对于位于赤道南部和格林尼治东部的澳大利亚，其经度为正值，纬度为负值。

用 X 表示经度值并用 Y 表示纬度值可能会有帮助。这样，显示在地理坐标系上定义的数据就如同度是线性测量单位一样。此方法与普通[圆柱投影](https://baike.baidu.com/item/圆柱投影/5261335?fromModule=lemma_inlink)基本相同。

尽管使用经度和纬度可在地球表面上定位确切位置，但二者的测量单位是不同的。只有在赤道上，一经度所表示的距离才[约等于](https://baike.baidu.com/item/约等于/4888813?fromModule=lemma_inlink)一纬度所表示的距离。这是因为，赤道是唯一一条长度与经线相同的纬线。(其半径与球面[地球半径](https://baike.baidu.com/item/地球半径/1037801?fromModule=lemma_inlink)相同的圆称为大圆。赤道和所有经线都是大圆。)

在赤道上方和下方，用来定义纬度线的圆将逐渐变小，直到最终在南极点和北极点处变为一个点，所有经线均在此处相交。由于经线沿极点方向逐渐集中，所以一经度所表示的距离最终将减小为零。在 Clarke 1866 旋转[椭圆体](https://baike.baidu.com/item/椭圆体/9643653?fromModule=lemma_inlink)上，赤道上的一经度等于 111.321 km，而在纬度为 60° 度位置，只有 55.802 km。因为经度和纬度不具有标准长度，所以无法对距离或面积进行精确测量，或者无法很容易地在平面地图或计算机屏幕上[显示数据](https://baike.baidu.com/item/显示数据/56365927?fromModule=lemma_inlink)。

#### 垂直坐标

垂直坐标系可以定义高度或深度值的原点。与水平坐标系类似，除非要显示[数据集](https://baike.baidu.com/item/数据集/4745883?fromModule=lemma_inlink)或者要将数据集与使用不同垂直坐标系的其他[数据合并](https://baike.baidu.com/item/数据合并/56279535?fromModule=lemma_inlink)，否则不需要使用垂直坐标系中的大多数信息。

测量单位可能是垂直坐标系最重要的部分。测量单位始终是线性的(例如，国际[英尺](https://baike.baidu.com/item/英尺/3000170?fromModule=lemma_inlink)或米)。另一个重要部分是 z 值究竟代表高度(高程)还是深度。对于每种类型，z [轴方向](https://baike.baidu.com/item/轴方向/56583796?fromModule=lemma_inlink)分别为正“北”或正“南”。图1显示了两种垂直坐标系：平均海平面和平均低潮面。[平均海平面](https://baike.baidu.com/item/平均海平面/5889176?fromModule=lemma_inlink)用作高度值的零[水平面](https://baike.baidu.com/item/水平面/7958825?fromModule=lemma_inlink)。平均低潮面则是基于深度的垂直坐标系。

基于高度和深度的垂直坐标系。

基于高度的平均海平面坐标系显示一个 z 值。落到平均海平线以下且以其为参照的任何点都具有负 z 值。平均低潮面具有两个与之关联的 z 值。由于平均低潮面是基于深度的，因此 z 值为正。落到平均低潮面以上且以其为参照的任何点都具有负 z 值。

### 坐标文件格式

#### shape

一般来说Shape文件主要由3个文件构成: 主文件、索引文件、数据文件。每个shapefile，都至少有这三个文件组成，其中：

*.shp 存储的是几何要素的的空间信息，也就是XY坐标

*.shx 存储的是有关*.shp存储的索引信息。它记录了在*.shp中，空间数据是如何存储的，XY坐标的输入点在哪里，有多少XY坐标对等信息

*.dbf 存储地理数据的属性信息的dBase表

**其它较为常见的文件：**

*.prj 如果shapefile定义了坐标系统，那么它的空间参考信息将会存储在*.prj文件中

*.shp.xml 这是对shapefile进行元数据浏览后生成的xml元数据文件

*.sbn和*.sbx 这两个存储的是shapefile的空间索引，它能加速空间数据的读取。这两个文件是在对数据进行操作、浏览或连接后才产生的，也可以通过ArcToolbox >Data Management Tools >Indexes >Add spatial Index工具生成。

#### kml、kmz

KML，是[标记语言](https://baike.baidu.com/item/标记语言?fromModule=lemma_inlink)（Keyhole Markup Language）的缩写，最初由Keyhole公司开发，是一种基于XML 语法与格式的、用于描述和保存地理信息（如点、线、图像、多边形和模型等）的编码规范，可以被 Google Earth 和 Google Maps 识别并显示。Google Earth 和 Google Maps 处理 KML 文件的方式与[网页浏览器](https://baike.baidu.com/item/网页浏览器?fromModule=lemma_inlink)处理 HTML 和 XML 文件的方式类似。像 HTML 一样，KML 使用包含名称、属性的标签（tag）来确定显示方式。因此，您可将 GoogleEarth和 Google Maps 视为 KML[文件浏览器](https://baike.baidu.com/item/文件浏览器?fromModule=lemma_inlink)。2008年4月微软的OOXML成为国际标准后，Google公司宣布放弃对KML的控制权，由开放地理信息联盟（OGC）接管KML语言，并将“Google Earth”及“Google Maps”中使用的KML语言变成为一个国际标准。

KMZ文件是**压缩过的KML文件**。由于 KMZ 是压缩包，因此，它不仅能包含 KML文本，也能包含其他类型的文件。如果您的地标描述中链接了本地图片等其他文件，建议您在保存地标时，保存类型选 KMZ 而不选 KML，Google Earth 会把您链接的图片等文件复制一份夹 KMZ 压缩包中

### 坐标数据模型

#### 矢量数据模型

矢量又称为向量，是指既有大小又有方向的量。在力学中，矢量用来表达力的大小和方向，在物理学中称作矢量，在数学中称作向量。在数学直角坐标系中，通常用点位的坐标对表示图形 [2] 。

矢量数据是计算机中以矢量结构存贮的内部数据，它是跟踪式数字化仪的直接产物。在矢量数据结构中，点数据可直接用坐标值描述；线数据可用均匀或不均匀间隔的顺序坐标链来描述；面状数据（或多边形数据）可用边界线来描述 [2] 。

点用一个坐标对（x、y）或（x、y、x）来表示；线作为点之间的连线，用一系列坐标对来表达线的转折位置，在程序中依据点连接成线；多边形与线的区别是多边形是首尾相连的线，因此与线的表达方式相同，也用一系列转折位置的坐标表示，同时，其最后一个坐标与首点坐标相同。这样，用点、线、多边形构成的图形称为矢量图。

矢量数据是记录图形坐标特征点位置的数据。虽然线和面在数据形式上直观上看不出差别，实质上在数据内部，还是有区别的。对于多边形，要表达一个内部点，这个内部点作为多边形位置识别的标识，也作为多边形符号绘制的定位点。对于线，不存在内点问题 。

矢量数据的组织形式较为复杂，以弧段为基本逻辑单元，而每一弧段以两个或两个以上相交结点所限制，并为两个相邻多边形属性所描述。在计算机中，使用矢量数据具有存储量小，数据项之间拓扑关系可从点坐标链中提取某些特征而获得的优点。

#### 栅格数据模型

栅格数据就是将空间分割成有规律的网格，每一个网格称为一个单元，并在各单元上赋予相应的属性值来表示实体的一种数据形式。

点实体由一个[栅格像元](https://baike.baidu.com/item/栅格像元?fromModule=lemma_inlink)来表示；线实体由一定方向上连接成串的相邻栅格像元表示；

面实体（区域）由具有相同属性的相邻栅格像元的块集合来表示。

**栅格结构的特点**

数据直接记录属性的指针或属性本身，而其所在位置则根据行列号转换成相应的坐标给出。也就是说，定位是根据数据在数据集合中的位置得到的。

#### 三维数据模型



### [样式（可视化渲染）](https://www.osgeo.cn/doc_ogcstd/ogc_standard/ch08_chapter7/chapter.html)

### OGC标准

| **OGC** **标准**                                         | **常用简称** | **说明**                                 |
| -------------------------------------------------------- | ------------ | ---------------------------------------- |
| **Cat: ebRIM App Profile: Earth Observation Products**   |              |                                          |
| **Catalogue Service**                                    | CS           | 用以发现、浏览服务器上数据、服务的元数据 |
| **CityGML**                                              |              | 用以交换城市3D模型                       |
| **Coordinate Transformation Service**                    | CT           | 用以提供坐标系统及其转化的服务           |
| **Filter Encoding**                                      | FES          | 提供XML编码的过滤表达                    |
| **GML in JPEG 2000**                                     |              | GML和JPEG 2000编码图像的结合             |
| **Geographic Objects**                                   | GOS          | 通过UML和Java来描述抽象地理对象          |
| **Geography Markup Language**                            | GML          | 提供XML编码的地理数据集                  |
| **Geospatial eXtensible Access Control Markup Language** | GeoXACML     |                                          |
| **Grid Coverage Service**                                |              | 栅格服务                                 |
| **KML**                                                  | KML          | 提供XML编码的地理数据集（从Google引入）  |
| **Location Services**                                    | OpenLS       | 位置服务                                 |
| **Observations and Measurements**                        |              |                                          |
| **Sensor Model Language**                                |              |                                          |
| **Sensor Observation Service**                           |              |                                          |
| **Sensor Planning Service**                              |              |                                          |
| **Simple Features**                                      | SFS          | 简单要素对象的通用描述                   |
| **Simple Features CORBA**                                |              |                                          |
| **Simple Features OLE/COM**                              |              |                                          |
| **Simple Features SQL**                                  |              | 简单要素对象在SQL语句中的描述            |
| **Styled Layer Descriptor**                              | SLD          | 用以对地理数据进行符号化                 |
| **Symbology Encoding**                                   | SE           | 对符号进行编码                           |
| **Transducer Markup Language**                           | TML          |                                          |
| **Web Coverage Processing Service**                      | WCPS         | 栅格处理Web服务                          |
| **Web Coverage Service**                                 | WCS          | 栅格Web服务                              |
| **Web Feature Service**                                  | WFS          | 要素Web服务                              |
| **Web Map Context**                                      |              | 地图Web服务的组合                        |
| **Web Map Service**                                      | WMS          | 地图Web服务                              |
| **Web Map Tile Service**                                 | WMTS         | 切片地图Web服务                          |
| **Web Processing Service**                               | WPS          | 地理处理Web服务                          |
| **Web Service Common**                                   | OWS          | 描述了OGC Web服务的通用规范              |

#### WMS、WMTS

wms:

1.GetCapabilities（获取服务中的要素类及支持的操作）

2.GetMap（获取地图）

3.GetFeatureInfo（根据地图上的像素点获取更详细的要素信息，类似 Identify 功能）

同样，这些操作并不是必须全部实现，而是实现全部或部分。根据所支持的

操作不同，WMS 可以分为 2 类：

1.Basic WMS（就是最常被提及的 WMS，必须支持 GetCapabilities/ GetMap 操作）

2.Queryable WFS（必须在 Basic WMS 基础上加上 GetFeatureInfo 操作）

wmts:

允许用户访问切片地图。

#### WFS

允许用户在分布式的环境下通过 HTTP 对空间数据进行查询、编辑等操作。

WFS 服务要求服务的接口必须由 XML 描述，另外数据交互必须由 GML 进行，数据过滤采用CQl[18](https://www.osgeo.cn/doc_ogcstd/ogc_standard/ch07_chapter6/chapter.html#id14) 语言。

\1. GetCapabilities（获取服务中的要素类及支持的操作）

\2. DescribeFeatureType（描述要素类的信息）

\3. GetFeature（获取要素）

\4. GetGmlObject（通过 XLink 获取 GML 对象）

\5. Transaction（创建、更新、删除数据的事务操作）

\6. LockFeature（在事务过程中锁定要素）

但是，这些操作并不是必须全部实现，而是实现全部或部分。根据所支持的

操作不同，WFS 可以分为 3 类：

\1. Basic WFS（就是最常被提及的 WFS，必须支持 GetCapabilities/ DescribeFeatureType GetFeature 操作，在功能上意味着提供一个叧读的数据服务）

\2. XLink WFS（必须在 Basic WFS 基础上加上 GetGmlObject 操作）

\3. Transaction WFS（也有称为 WFS-T，必须在 Basic WFS 基础上加上 Transaction 操作以支持编辑数据，另外也可以加上 GetGmlObject/LockFeature 操作）关于服务涉及的基本元素，可以参考前面的章节：《服务涉及的基本元素》。

## 网络传输格式GeoJSON

GeoJSON是一种对各种地理数据结构进行[编码](https://baike.baidu.com/item/编码/80092?fromModule=lemma_inlink)的格式，基于Javascript对象表示法(JavaScript Object Notation, 简称[JSON](https://baike.baidu.com/item/JSON/2462549?fromModule=lemma_inlink))的地理空间信息数据交换格式。GeoJSON对象可以表示几何、特征或者特征集合。GeoJSON支持下面这几种几何类型：点、线、面、多点、多线、多面和几何集合。GeoJSON里的特征包含一个几何对象和其他属性，特征集合表示一系列特征。

GeoJSON总是由一个单独的对象组成。这个对象（指的是下面的GeoJSON对象）表示几何、特征或者特征集合。

- GeoJSON对象可能有任何数目成员（名/值对）。
- GeoJSON对象必须有一个名字为"type"的成员。这个成员的值是由GeoJSON对象的类型所确定的字符串。
- type成员的值必须是下面之一："Point", "MultiPoint", "LineString", "MultiLineString", "Polygon", "MultiPolygon", "GeometryCollection", "Feature", 或者 "FeatureCollection"。这些值分别对应：点、多点、线、多线、面、多面、几何集合、特征、特征集合。
- GeoJSON对象可能有一个可选的"crs"成员，它的值必须是一个坐标参考系统的对象。
- GeoJSON对象可能有一个"bbox"成员，它的值必须是边界框数组。

### GeometryJSON

仅包含几何图形的的GeoJSON格式。

##### 几何图形

|                      类型                      |                             例子                             |                                                              |
| :--------------------------------------------: | :----------------------------------------------------------: | ------------------------------------------------------------ |
|     [点](https://zh.wikipedia.org/wiki/点)     | [![SFA Point.svg](E:\csc\work-daily\WebGIS知识.assets\51px-SFA_Point.svg.png)](https://zh.wikipedia.org/wiki/File:SFA_Point.svg) | `{    "type": "Point",     "coordinates": [30, 10] } `       |
|   [线段](https://zh.wikipedia.org/wiki/线段)   | [![SFA LineString.svg](E:\csc\work-daily\WebGIS知识.assets\51px-SFA_LineString.svg.png)](https://zh.wikipedia.org/wiki/File:SFA_LineString.svg) | `{    "type": "LineString",     "coordinates": [        [30, 10], [10, 30], [40, 40]    ] } ` |
| [多边形](https://zh.wikipedia.org/wiki/多边形) | [![SFA Polygon.svg](E:\csc\work-daily\WebGIS知识.assets\51px-SFA_Polygon.svg.png)](https://zh.wikipedia.org/wiki/File:SFA_Polygon.svg) | `{    "type": "Polygon",     "coordinates": [        [[30, 10], [40, 40], [20, 40], [10, 20], [30, 10]]    ] } ` |
|                                                | [![SFA Polygon with hole.svg](E:\csc\work-daily\WebGIS知识.assets\51px-SFA_Polygon_with_hole.svg.png)](https://zh.wikipedia.org/wiki/File:SFA_Polygon_with_hole.svg) | {     "type": "Polygon",      "coordinates": [         [[35, 10], [45, 45], [15, 40], [10, 20], [35, 10]],          [[20, 30], [35, 35], [30, 20], [20, 30]]     ] } |

复合几何图形

|                      类型                      |                             例子                             |                                                              |
| :--------------------------------------------: | :----------------------------------------------------------: | ------------------------------------------------------------ |
|     [点](https://zh.wikipedia.org/wiki/点)     | [![SFA MultiPoint.svg](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d6/SFA_MultiPoint.svg/51px-SFA_MultiPoint.svg.png)](https://zh.wikipedia.org/wiki/File:SFA_MultiPoint.svg) | `{    "type": "MultiPoint",     "coordinates": [        [10, 40], [40, 30], [20, 20], [30, 10]    ] } ` |
|   [线段](https://zh.wikipedia.org/wiki/线段)   | [![SFA MultiLineString.svg](https://upload.wikimedia.org/wikipedia/commons/thumb/8/86/SFA_MultiLineString.svg/51px-SFA_MultiLineString.svg.png)](https://zh.wikipedia.org/wiki/File:SFA_MultiLineString.svg) | `{    "type": "MultiLineString",     "coordinates": [        [[10, 10], [20, 20], [10, 40]],         [[40, 40], [30, 30], [40, 20], [30, 10]]    ] } ` |
| [多边形](https://zh.wikipedia.org/wiki/多边形) | [![SFA MultiPolygon.svg](https://upload.wikimedia.org/wikipedia/commons/thumb/d/dc/SFA_MultiPolygon.svg/51px-SFA_MultiPolygon.svg.png)](https://zh.wikipedia.org/wiki/File:SFA_MultiPolygon.svg) | `{    "type": "MultiPolygon",     "coordinates": [        [            [[30, 20], [45, 40], [10, 40], [30, 20]]        ],         [            [[15, 5], [40, 10], [10, 20], [5, 10], [15, 5]]        ]    ] } ` |
|                                                | [![SFA MultiPolygon with hole.svg](https://upload.wikimedia.org/wikipedia/commons/thumb/3/3b/SFA_MultiPolygon_with_hole.svg/51px-SFA_MultiPolygon_with_hole.svg.png)](https://zh.wikipedia.org/wiki/File:SFA_MultiPolygon_with_hole.svg) | `{    "type": "MultiPolygon",     "coordinates": [        [            [[40, 40], [20, 45], [45, 30], [40, 40]]        ],         [            [[20, 35], [10, 30], [10, 10], [30, 5], [45, 20], [20, 35]],             [[30, 20], [20, 15], [20, 25], [30, 20]]        ]    ] }` |

### FeatureJSON

带属性信息的geojson。

样例

```json
{
    "type": "FeatureCollection",
    "features": [{
            "type": "Feature",
            "geometry": {
                "type": "Point",
                "coordinates": [102.0, 0.5]
            },
            "properties": {
                "prop0": "value0"
            }
        }, {
            "type": "Feature",
            "geometry": {
                "type": "LineString",
                "coordinates": [[102.0, 0.0], [103.0, 1.0], [104.0, 0.0], [105.0, 1.0]]
            },
            "properties": {
                "prop0": "value0",
                "prop1": 0.0
            }
        }, {
            "type": "Feature",
            "geometry": {
                "type": "Polygon",
                "coordinates": [[100.0, 0.0], [101.0, 0.0], [101.0, 1.0], [100.0, 1.0], [100.0, 0.0]]
            },
            "properties": {
                "prop0": "value0",
                "prop1": {
                    "this": "that"
                }
            }
        }
    ]
}
```



## 后端常用处理工具

### GDAL

https://gdal.org/programs/gdal_translate.html

### GeoTools



### JTS

## 数据库

### postgres、postGIS

常用函数



### mongodb

## 常用分析功能

### 坐标转换

### 相交

### 融合

## 可视化

### 二维

#### Leaflet

#### Opeanlayers

#### 其他厂商的API

Arcgis API for JavaScript、SuperMap API for JavaScript、MapboxGL、百度地图、高德地图、天地图

### 三维

### CesiumJS

### ThreeJS

### Mar3D

