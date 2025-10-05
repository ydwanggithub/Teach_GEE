# Google Earth Engine 遥感影像处理课程计划
## 面向大学本科生的16节课程系列

### 课程总体目标
- 掌握 Google Earth Engine Python API 基础
- 理解数字图像处理基本概念
- 学习遥感影像处理的实际应用
- 培养空间数据分析能力

### 技术环境
- **Python 环境**: gis_env
- **主要库**: geemap, ee, xee, xarray, geopandas, matplotlib, numpy, pandas
- **GEE 项目**: wyuandongb25692
- **开发工具**: Jupyter Notebook
- **数据处理架构**: GEE → xee → xarray → 可视化/分析

---

## 课程大纲与教学进度

### **第一部分：基础准备 (第1-3课)**

#### 📚 第1课：Google Earth Engine 简介与环境配置
- **主题**: GEE平台介绍、账号注册、Python API安装
- **内容**:
  - GEE平台概述与优势
  - 注册GEE账号和项目设置
  - Python环境配置 (gis_env)
  - 安装必要库 (ee, geemap等)
  - 身份验证和初始化

#### 📚 第2课：GEE Python API 基础语法
- **主题**: GEE核心数据结构和基本操作
- **内容**:
  - ee.Image, ee.ImageCollection 基础
  - ee.Feature, ee.FeatureCollection 基础
  - ee.Geometry 几何对象
  - 基本的滤波和选择操作
  - 简单的地图可视化

#### 📚 第3课：现代化数据处理与可视化方法
- **主题**: xee+xarray数据处理与多种可视化方法
- **内容**:
  - xee库介绍与安装
  - GEE数据通过xee转换为xarray
  - xarray基础操作与可视化
  - ee.data.computePixels()图像可视化
  - ee.data.computeFeatures()矢量数据处理
  - 数据大小限制与优化策略
  - 可视化结果保存与重用

### **第二部分：数字图像处理基础 (第4-7课)**

#### 📚 第4课：遥感图像基础概念
- **主题**: 遥感成像原理与图像特征
- **内容**:
  - 电磁波谱与遥感原理
  - 像素、波段、分辨率概念
  - 常见卫星数据介绍 (Landsat, Sentinel)
  - 图像的数字化表示
  - 直方图分析

#### 📚 第5课：图像预处理基础
- **主题**: 大气校正、几何校正、辐射校正
- **内容**:
  - 大气影响与校正方法
  - 几何畸变与校正
  - 辐射定标与校正
  - 云检测与掩膜
  - 图像质量评估

#### 📚 第6课：图像增强技术
- **主题**: 对比度增强、滤波、锐化
- **内容**:
  - 直方图均衡化
  - 线性和非线性拉伸
  - 空间滤波 (平滑、锐化)
  - 边缘检测
  - 纹理分析基础

#### 📚 第7课：多光谱图像分析
- **主题**: 光谱特征分析与波段组合
- **内容**:
  - 真彩色与假彩色合成
  - 植被指数计算 (NDVI, EVI等)
  - 水体指数 (NDWI, MNDWI)
  - 建筑指数 (NDBI)
  - 光谱特征分析

### **第三部分：GEE遥感应用 (第8-13课)**

#### 📚 第8课：时间序列分析基础
- **主题**: 多时相图像分析与变化检测
- **内容**:
  - ImageCollection 时间滤波
  - 时间序列数据预处理
  - 简单变化检测
  - 趋势分析
  - 季节性分析

#### 📚 第9课：土地覆盖分类
- **主题**: 监督分类与非监督分类
- **内容**:
  - 训练样本采集
  - 监督分类算法 (随机森林、SVM)
  - 非监督分类 (K-means)
  - 分类精度评估
  - 分类结果优化

#### 📚 第10课：植被监测与分析
- **主题**: 植被健康监测与生长分析
- **内容**:
  - 植被指数时间序列
  - 物候期提取
  - 植被覆盖度计算
  - 干旱监测
  - 森林砍伐检测

#### 📚 第11课：水体监测与分析
- **主题**: 水体提取与水质监测
- **内容**:
  - 水体边界提取
  - 水体面积变化监测
  - 水质参数估算
  - 洪涝监测
  - 湖泊干涸分析

#### 📚 第12课：城市遥感应用
- **主题**: 城市扩张与热岛效应分析
- **内容**:
  - 城市边界提取
  - 城市扩张监测
  - 地表温度计算
  - 热岛效应分析
  - 不透水面提取

#### 📚 第13课：农业遥感应用
- **主题**: 作物监测与产量估算
- **内容**:
  - 作物类型识别
  - 作物长势监测
  - 产量估算模型
  - 灌溉监测
  - 农业干旱评估

### **第四部分：高级应用与项目实战 (第14-16课)**

#### 📚 第14课：机器学习在遥感中的应用
- **主题**: 深度学习与高级分类方法
- **内容**:
  - 特征工程
  - 随机森林高级应用
  - 深度学习基础
  - 模型优化与调参
  - 集成学习方法

#### 📚 第15课：大规模数据处理与云计算
- **主题**: GEE云计算优势与大数据处理
- **内容**:
  - GEE计算架构理解
  - 大规模数据处理策略
  - 并行计算优化
  - 内存管理技巧
  - 导出策略与格式选择

#### 📚 第16课：综合项目实战
- **主题**: 完整的遥感项目从设计到实现
- **内容**:
  - 项目需求分析
  - 数据获取与预处理
  - 算法选择与实现
  - 结果验证与分析
  - 报告撰写与可视化

---

## 学习成果检验

### 每课作业要求
- [ ] 完成课堂练习代码
- [ ] 回答概念理解问题
- [ ] 完成小型实践项目

### 期末项目要求
- [ ] 选择一个实际遥感应用场景
- [ ] 独立完成数据处理分析
- [ ] 撰写技术报告
- [ ] 进行成果展示

---

## 课程进度跟踪 (Todo List)

### 第一部分：基础准备
- [ ] 第1课：GEE简介与环境配置
- [ ] 第2课：GEE Python API基础语法  
- [ ] 第3课：现代化数据处理与可视化方法

### 第二部分：数字图像处理基础
- [ ] 第4课：遥感图像基础概念
- [ ] 第5课：图像预处理基础
- [ ] 第6课：图像增强技术
- [ ] 第7课：多光谱图像分析

### 第三部分：GEE遥感应用
- [ ] 第8课：时间序列分析基础
- [ ] 第9课：土地覆盖分类
- [ ] 第10课：植被监测与分析
- [ ] 第11课：水体监测与分析
- [ ] 第12课：城市遥感应用
- [ ] 第13课：农业遥感应用

### 第四部分：高级应用与项目实战
- [ ] 第14课：机器学习应用
- [ ] 第15课：大规模数据处理
- [ ] 第16课：综合项目实战

---

## 技术要求说明

### 开发环境设置
```bash
# 创建conda环境
conda create -n gis_env python=3.9
conda activate gis_env

# 安装必要包
conda install -c conda-forge earthengine-api
conda install -c conda-forge geemap
conda install -c conda-forge xee
conda install -c conda-forge xarray
conda install -c conda-forge geopandas
conda install -c conda-forge matplotlib
conda install -c conda-forge pandas
conda install jupyter notebook
pip install folium
```

### GEE与数据处理初始化模板
```python
import ee
import geemap
import xee
import xarray as xr
import geopandas as gpd
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np
from datetime import datetime
from IPython.display import display

# 初始化GEE
try:
    ee.Initialize(project='wyuandongb25692')
    print("GEE初始化成功！")
except:
    ee.Authenticate()
    ee.Initialize(project='wyuandongb25692')
    print("GEE认证并初始化成功！")

# 设置中文字体
plt.rcParams['font.sans-serif'] = ['SimHei']
plt.rcParams['axes.unicode_minus'] = False

# 预定义工具函数
def print_table(fc):
    """在notebook中优雅显示FeatureCollection表格数据"""
    display(ee.data.computeFeatures({
        'expression': fc, 
        'fileFormat': 'PANDAS_DATAFRAME'
    }))

def get_ganzhou():
    """快速获取赣州边界"""
    return ee.FeatureCollection('users/wyuandong/Vectors/Ganzhou')

def save_visualization(name, data_type='image'):
    """快速保存可视化结果"""
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    if data_type == 'image':
        plt.savefig(f'results/ganzhou_{name}_{timestamp}.png', 
                   dpi=300, bbox_inches='tight')
        print(f"✅ 图像已保存: ganzhou_{name}_{timestamp}.png")

print("🎯 赣州GEE教学环境初始化完成！")
print("📍 研究区域: 赣州市 (114°29'E-116°38'E, 24°29'N-27°09'N)")
```

### 数据处理与可视化技术要求

#### 图像数据处理流程（推荐使用xee+xarray）
```python
# 1. 加载赣州地区Landsat影像
ganzhou = ee.FeatureCollection('users/wyuandong/Vectors/Ganzhou')
ganzhou_geometry = ganzhou.geometry()

# 获取赣州地区的Landsat影像
image = ee.ImageCollection('LANDSAT/LC08/C02/T1_L2') \
    .filterBounds(ganzhou_geometry) \
    .filterDate('2023-01-01', '2023-12-31') \
    .median() \
    .clip(ganzhou_geometry)

# 2. 【推荐】使用xee转换为xarray进行可视化
ds = xr.open_dataset(image, engine='ee', 
                     region=ganzhou_geometry, 
                     scale=30)

# 3. xarray专业可视化
# 单波段可视化
ds.SR_B4.plot(figsize=(12, 8), cmap='RdYlGn', 
              robust=True, add_colorbar=True)
plt.title('赣州地区近红外波段 (B4)')

# 真彩色合成
rgb = ds[['SR_B4', 'SR_B3', 'SR_B2']].to_array()
rgb.plot.imshow(figsize=(12, 8), robust=True)
plt.title('赣州地区真彩色合成影像')

# 4. 备用方法：ee.data.computePixels（小范围数据）
pixel_data = ee.data.computePixels({
    'expression': image.select(['SR_B4', 'SR_B3', 'SR_B2']),
    'dimensions': [512, 512],  # 限制尺寸避免超时
    'region': ganzhou_geometry.bounds(),
    'format': 'NUMPY_NDARRAY'
})
```

#### 矢量数据处理流程
```python
# 1. 加载赣州矢量边界
ganzhou = ee.FeatureCollection('users/wyuandong/Vectors/Ganzhou')

# 2. 预定义函数：优化FeatureCollection显示
def print_table(fc):
    """在notebook中优雅显示FeatureCollection表格数据"""
    display(ee.data.computeFeatures({
        'expression': fc, 
        'fileFormat': 'PANDAS_DATAFRAME'
    }))

# 3. 使用预定义函数查看数据
print_table(ganzhou.limit(10))  # 显示前10个要素

# 4. 转换为geopandas进行可视化
ganzhou_gdf = gpd.read_file(ee.data.computeFeatures({
    'expression': ganzhou,
    'fileFormat': 'GEOJSON'
}))

# 5. 专业矢量可视化
fig, ax = plt.subplots(figsize=(12, 8))
ganzhou_gdf.plot(ax=ax, facecolor='lightblue', 
                 edgecolor='darkblue', alpha=0.7)
ax.set_title('赣州市行政边界', fontsize=16)
ax.set_xlabel('经度')
ax.set_ylabel('纬度')
plt.tight_layout()
```

#### 数据大小限制与优化策略
- **图像数据**: 单次处理不超过 512x512 像素
- **矢量数据**: 单次处理不超过 1000 个要素
- **时间序列**: 单次不超过 100 个时间点
- **区域范围**: **优先使用赣州地区作为示例区域**
- **研究区域**: 赣州市 (114°29'E-116°38'E, 24°29'N-27°09'N)
- **预定义资产**: `users/wyuandong/Vectors/Ganzhou` (赣州矢量边界)

#### 可视化结果保存机制
```python
# 1. xarray图像数据保存（推荐方法）
fig, ax = plt.subplots(figsize=(12, 8))
ds.SR_B4.plot(ax=ax, cmap='RdYlGn', robust=True)
ax.set_title('赣州地区近红外波段')
plt.savefig(f'results/ganzhou_B4_{datetime.now().strftime("%Y%m%d_%H%M%S")}.png', 
            dpi=300, bbox_inches='tight')

# 2. xarray数据集保存
ds.to_netcdf(f'results/ganzhou_image_{datetime.now().strftime("%Y%m%d_%H%M%S")}.nc')

# 3. 矢量数据保存
ganzhou_gdf.to_file(f'results/ganzhou_boundary_{datetime.now().strftime("%Y%m%d_%H%M%S")}.geojson')

# 4. 表格数据保存
feature_df.to_csv(f'results/ganzhou_features_{datetime.now().strftime("%Y%m%d_%H%M%S")}.csv')

# 5. 预定义函数用于快速保存
def save_visualization(data, name, data_type='image'):
    """快速保存可视化结果"""
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    if data_type == 'image':
        plt.savefig(f'results/{name}_{timestamp}.png', dpi=300, bbox_inches='tight')
    elif data_type == 'data':
        data.to_file(f'results/{name}_{timestamp}.geojson')
```

### 课程开发与测试规范

#### 📚 **双重开发模式**
- **Jupyter Notebook**: 用于课堂教学和交互式学习
- **Python 脚本**: 用于自动化测试和验证教学内容
- **内容一致性**: 确保notebook和脚本包含相同的代码逻辑

#### 🧪 **测试验证流程**
1. **脚本优先测试**: 每个Python脚本必须能够直接运行通过
2. **Jupyter Interactive运行**: 使用`jupyter run`展示可视化结果
3. **结果自动保存**: 重要的中间结果、图片、数据自动保存
4. **质量保证**: 脚本通过 ➡️ notebook无问题

#### 📁 **结果组织结构**
```
results/
├── lesson01_gee_intro/
│   ├── images/          # 可视化图片
│   ├── data/           # 导出数据
│   └── logs/           # 运行日志
├── lesson02_api_basics/
├── lesson03_xarray_viz/
└── ...
```

#### 💾 **数据保存规范**
- **图片命名**: `lesson{XX}_{description}_{timestamp}.png`
- **数据命名**: `lesson{XX}_{datatype}_{timestamp}.{ext}`
- **自动时间戳**: 避免文件覆盖，便于版本追踪
- **分类存储**: 按课程编号和数据类型分类存放

#### 🎯 **交互式展示要求**
- **关键可视化**: 使用matplotlib保存高质量图片
- **中间结果**: 重要的数据处理步骤结果保存
- **进度跟踪**: 详细的执行日志和状态信息

### 教学重点说明
1. **现代化数据处理**: **优先使用xee+xarray处理管道**进行栅格数据可视化
2. **区域一致性**: **所有示例均使用赣州地区数据**，保持教学连贯性
3. **预定义工具函数**: 使用`print_table()`等函数优化notebook显示效果
4. **多种可视化方法**: xarray专业可视化 + ee.data API备用方法
5. **数据大小控制**: 严格控制处理数据的范围和数量
6. **结果可重现**: 所有可视化和分析结果都可保存和重用
7. **双重验证**: 每课提供notebook和脚本两种形式，确保内容正确性
8. **自动化测试**: 脚本必须能够独立运行并验证所有功能
9. **理论与实践结合**: 每个概念都配有实际代码示例
10. **循序渐进**: 从简单到复杂，逐步建立知识体系
11. **实际应用导向**: 结合赣州地区真实遥感应用场景
12. **中文注释**: 所有代码和概念都有详细的中文说明

### 参考数据集与预定义资产

#### 🎯 核心教学数据集
- **研究区域**: 赣州市（江西省）
- **预定义资产**: `users/wyuandong/Vectors/Ganzhou` （赣州矢量边界）
- **坐标范围**: 114°29'E-116°38'E, 24°29'N-27°09'N

#### 📡 卫星影像数据
- Landsat 8/9 Collection 2 (赣州地区)
- Sentinel-2 Collection 2 (赣州地区)
- MODIS各类产品 (赣州地区)

#### 🗺️ 辅助数据
- DEM数据 (SRTM, ASTER)
- 气候数据 (ERA5, CHIRPS)
- 赣州市行政边界数据

#### 🛠️ 预定义工具函数
```python
# 矢量数据表格显示函数
def print_table(fc):
    display(ee.data.computeFeatures({
        'expression': fc, 'fileFormat': 'PANDAS_DATAFRAME'}))

# 快速获取赣州边界
def get_ganzhou():
    return ee.FeatureCollection('users/wyuandong/Vectors/Ganzhou')

# 快速保存可视化结果
def save_visualization(data, name, data_type='image'):
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    if data_type == 'image':
        plt.savefig(f'results/{name}_{timestamp}.png', dpi=300, bbox_inches='tight')
```

---

**注意**: 此计划可根据学生实际学习进度和反馈进行调整优化。