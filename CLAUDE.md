# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Google Earth Engine (GEE) remote sensing image processing project focused on H3 hexagonal grid generation. The main component is an H3 grid processor that generates hexagonal grids at multiple resolutions for spatial analysis in remote sensing applications.

## Architecture

### Core Components

- **H3Processor**: Main class for generating H3 hexagonal grids
  - Integrates with Google Earth Engine for spatial data processing
  - Supports multiple H3 resolutions (default: [5, 6, 7, 8])
  - Handles chunked processing for large datasets
  - Exports to both local files and GEE assets

### Key Dependencies

- `ee` (Google Earth Engine API)
- `geopandas` for spatial data handling
- `tobler.util.h3fy` for H3 grid generation
- `matplotlib` for visualization with Chinese font support
- `shapely` for geometric operations
- `tqdm` for progress tracking

## Development Setup

### Prerequisites
- Google Earth Engine account and authentication
- Python environment with spatial libraries (geopandas, shapely, etc.)

### GEE Configuration
- Project ID: 'wyuandongb25692'
- Default study area: "users/wyuandong/Vectors/Ganzhou_Counties"
- Asset output path: "users/wyuandong/Vectors/"

### Chinese Language Support
The code includes matplotlib configuration for Chinese font display:
```python
plt.rcParams['font.sans-serif'] = ['SimHei']
plt.rcParams['axes.unicode_minus'] = False
```

## Course Structure

### Notebook Organization
- Each lesson consists of a single Jupyter notebook
- No additional Python scripts or result files
- All demonstrations and exercises within the notebook
- Notebooks are self-contained with explanations and code

### Naming Convention
- Format: `LessonXX_Topic_Name.ipynb`
- Example: `Lesson01_GEE_Introduction.ipynb`
- Use English names for consistency
- Sequential numbering with zero padding (01, 02, 03, ...)
- **IMPORTANT**: Always clean up old versions, backups, and temporary files
- Keep only the final version of each lesson

### Course Workflow
1. Each lesson focuses on specific GEE concepts
2. Hands-on coding with immediate visualization
3. Real-world examples using Ganzhou region data
4. Progressive difficulty building on previous lessons
5. No external file outputs - everything in notebooks
6. **File Management**: Always clean up old versions after completing each lesson

### File Management Rules
- ✅ Keep only ONE final version per lesson
- ❌ Delete all backup files, old versions, temporary files
- ❌ No files with suffixes like: _backup, _old, _fixed, _temp
- 🔄 Before starting new lesson, verify previous lesson is clean

## Key Workflows

### H3 Grid Processing
1. Initialize with study area and resolutions
2. Generate buffered study area bounds
3. Create H3 grids at specified resolutions
4. Chunk large datasets for efficient processing
5. Export to local GeoJSON files
6. Upload to GEE as assets with automatic chunking and merging

### Task Monitoring
The processor includes comprehensive GEE task monitoring with:
- Progress tracking for export operations
- Automatic retry and error handling
- Timeout management (default: 30 minutes)

## File Naming Convention
- Local files: `h3_grid_res{resolution}_{timestamp}.geojson`
- GEE assets: `users/wyuandong/Vectors/h3_grid_res{resolution}_{timestamp}`
- Partial assets: `h3_grid_res{resolution}_part{index}_{timestamp}`

## Common Parameters
- `buffer_distance`: Default 1000 meters
- `chunk_size`: Default 2000 features per chunk
- `resolutions`: Default [5, 6, 7, 8]

## Code Writing Guidelines
- 以后写代码尽量简洁，因为是给本科生用的，不要那么多print调试和if else分支