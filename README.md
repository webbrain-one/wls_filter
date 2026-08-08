

# WLS Filter & Multi-Scale Tone Mapping

A Python implementation of edge-preserving smoothing via Weighted Least Squares (WLS) optimization, combined with a multi-scale tone mapping technique for image enhancement. This project allows you to manipulate image details across fine, medium, and coarse scales within the CIELAB color space.

## Features
- **Edge-Preserving Smoothing**: Efficient WLS filter that maintains sharp edges while smoothing homogeneous regions.
- **Multi-Scale Tone Mapping**: Decompose image luminance into multiple scales and apply tone manipulation using sigmoid functions, exposure, and gamma adjustments.
- **CIELAB Color Space Processing**: Operates in the perceptually uniform CIELAB space to better preserve color relationships during manipulation.
- **Modular Architecture**: Clean separation of core filtering, tone mapping algorithms, and utility functions.

## Installation
Clone the repository and install the required dependencies. Since a `requirements.txt` is not included, you can install them manually:
```bash
git clone https://github.com/zhaoyin214/wls_filter.git
cd wls_filter
pip install numpy scipy scikit-image matplotlib
```

## Usage
1. Place your input images in the `img/` directory. The demo expects an image named `flower.png` by default.
2. Run the main demonstration script to process the image, generate multi-scale variants, and combine them:
   ```bash
   python demo_multi_scale_detail_manipulation.py
   ```
3. The processed images will be automatically saved in the `output/` directory, and interactive matplotlib windows will display the original, multi-scale results, and the final combined image.

### Key Parameters
You can adjust the following parameters in `demo_multi_scale_detail_manipulation.py` to customize the output:
- `lambda_` & `alpha`: Control the strength of the WLS filter and the degree of edge preservation.
- `val_0`, `val_1`, `val_2`: Detail compression/expansion coefficients for fine, medium, and coarse scales respectively.
- `exposure`, `gamma`, `saturation`: Global tone and color adjustment parameters.

## Project Structure
```
wls_filter/
├── wls/
│   ├── __init__.py
│   ├── wls_filter.py       # Core WLS edge-preserving smoothing implementation
│   └── tone_mapping.py     # Multi-scale tone manipulation in CIELAB space
├── utils/
│   ├── __init__.py
│   ├── sigmoid.py          # Sigmoid activation and rescaling helper
│   └── zero_one_norm.py    # Min-max normalization utility
├── img/                    # Directory for input images
├── output/                 # Directory for processed output images
├── demo_multi_scale_detail_manipulation.py
└── show.py                 # Standalone visualization script
```

## License
© XiaoY. All rights reserved.
