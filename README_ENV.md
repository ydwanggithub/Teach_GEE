# GEE课程环境配置说明

## 环境安装完成！

已成功安装以下组件：
- ✅ Miniconda3 (安装在 ~/miniconda3)
- ✅ gis_env 虚拟环境 (Python 3.9)
- ✅ 所有必要的包：
  - earthengine-api
  - xee
  - xarray
  - geemap
  - geopandas
  - matplotlib
  - pandas
  - numpy
  - jupyter notebook
  - 以及其他依赖包

## 使用方法

### 1. 激活环境
```bash
source ~/miniconda3/bin/activate gis_env
# 或者
conda activate gis_env
```

### 2. 首次使用需要GEE认证
```bash
earthengine authenticate
```

### 3. 启动Jupyter Notebook
```bash
jupyter notebook
```

### 4. 在Notebook中选择内核
选择 "Python (gis_env)" 内核

## 测试安装
运行测试脚本验证环境：
```bash
conda activate gis_env
python test_environment.py
```

## 注意事项
1. 首次使用需要进行GEE认证
2. 确保使用正确的内核 (gis_env)
3. 所有课程代码都应在此环境中运行