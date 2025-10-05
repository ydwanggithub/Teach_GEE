# Google Earth Engine 遥感影像处理课程

## 📚 课程简介

这是一套面向大学本科生的 Google Earth Engine (GEE) 遥感影像处理课程，共16节课，涵盖从基础入门到高级应用的完整知识体系。

### 🎯 课程目标
- 掌握 Google Earth Engine Python API 基础
- 理解数字图像处理基本概念
- 学习遥感影像处理的实际应用
- 培养空间数据分析能力

### 🌍 研究区域
- **核心区域**: 江西省赣州市
- **坐标范围**: 114°29'E-116°38'E, 24°29'N-27°09'N
- **预定义资产**: `users/wyuandong/Vectors/Ganzhou`

## 🛠️ 技术栈

### 核心库
- **earthengine-api**: Google Earth Engine Python API
- **geemap**: GEE 交互式地图工具
- **xee**: GEE 数据到 xarray 的桥梁
- **xarray**: 多维数组数据处理
- **geopandas**: 地理空间矢量数据处理
- **matplotlib**: 数据可视化
- **numpy & pandas**: 数据分析

### 开发环境
- Python 3.9+
- Jupyter Notebook
- Conda 环境管理

## 📖 课程大纲

### 第一部分：基础准备 (第1-3课)
1. **Google Earth Engine 简介与环境配置**
2. **GEE Python API 基础语法**
3. **现代化数据处理与可视化方法**

### 第二部分：数字图像处理基础 (第4-7课)
4. **遥感图像基础概念**
5. **图像预处理基础**
6. **图像增强技术**
7. **多光谱图像分析**

### 第三部分：GEE遥感应用 (第8-13课)
8. **时间序列分析基础**
9. **土地覆盖分类**
10. **植被监测与分析**
11. **水体监测与分析**
12. **城市遥感应用**
13. **农业遥感应用**

### 第四部分：高级应用与项目实战 (第14-16课)
14. **机器学习在遥感中的应用**
15. **大规模数据处理与云计算**
16. **综合项目实战**

## 🚀 快速开始

### 1. 环境安装

```bash
# 创建 conda 环境
conda create -n gis_env python=3.9
conda activate gis_env

# 安装必要包
conda install -c conda-forge earthengine-api geemap xee xarray geopandas matplotlib pandas
conda install jupyter notebook
pip install folium
```

### 2. GEE 认证

```bash
# 首次使用需要认证
earthengine authenticate
```

### 3. 启动 Jupyter Notebook

```bash
jupyter notebook
```

### 4. 初始化代码模板

```python
import ee
import geemap
import xee
import xarray as xr
import geopandas as gpd
import matplotlib.pyplot as plt
import numpy as np

# 初始化 GEE
ee.Initialize(project='your_project_id')

# 设置中文字体
plt.rcParams['font.sans-serif'] = ['SimHei']
plt.rcParams['axes.unicode_minus'] = False

print("🎯 GEE 环境初始化完成！")
```

## 📁 项目结构

```
GEE_RS_Image_Process/
├── README.md                          # 项目说明
├── GEE_Course_Plan.md                 # 详细课程计划
├── README_ENV.md                      # 环境配置说明
├── CLAUDE.md                          # AI 辅助开发指南
├── Lesson01_GEE_Introduction.ipynb    # 第1课：GEE简介
├── Lesson02_API_Basics.ipynb          # 第2课：API基础
├── Lesson03_Data_Visualization.ipynb  # 第3课：数据可视化
└── ...                                # 其他课程
```

## 🎓 学习建议

1. **循序渐进**: 按照课程顺序学习，每课都有前置知识要求
2. **动手实践**: 运行每个代码示例，修改参数观察结果
3. **区域一致**: 所有示例使用赣州地区数据，便于对比理解
4. **保存结果**: 重要的可视化和分析结果及时保存
5. **举一反三**: 尝试将学到的方法应用到其他区域

## 📝 预定义工具函数

```python
# 优雅显示 FeatureCollection 表格数据
def print_table(fc):
    from IPython.display import display
    display(ee.data.computeFeatures({
        'expression': fc, 
        'fileFormat': 'PANDAS_DATAFRAME'
    }))

# 快速获取赣州边界
def get_ganzhou():
    return ee.FeatureCollection('users/wyuandong/Vectors/Ganzhou')

# 快速保存可视化结果
def save_visualization(name, data_type='image'):
    from datetime import datetime
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    if data_type == 'image':
        plt.savefig(f'results/{name}_{timestamp}.png', 
                   dpi=300, bbox_inches='tight')
```

## 🔗 参考资源

- [Google Earth Engine 官方文档](https://developers.google.com/earth-engine)
- [geemap 文档](https://geemap.org/)
- [xarray 文档](https://docs.xarray.dev/)
- [geopandas 文档](https://geopandas.org/)

## 📧 联系方式

如有问题或建议，欢迎通过以下方式联系：
- GitHub Issues: 在本仓库提交 Issue
- Email: [您的邮箱]

## 📄 许可证

本项目采用 MIT 许可证，详见 [LICENSE](LICENSE) 文件。

## 🙏 致谢

感谢 Google Earth Engine 团队提供强大的云计算平台，以及开源社区贡献的各种优秀工具库。

---

**开始学习**: 打开 `Lesson01_GEE_Introduction.ipynb` 开始您的 GEE 遥感影像处理之旅！🚀
