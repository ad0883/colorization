# Image Colorization

**Created by: Alok Dwivedi**

A deep learning project that automatically colorizes black and white images using neural networks. This project uses pre-trained models from ECCV 2016 and SIGGRAPH 2017 research papers.

## Features

- Colorize grayscale/black-and-white images automatically
- Two colorization models available:
  - **ECCV 16**: Faster, good quality results
  - **SIGGRAPH 17**: Higher quality, more detailed colorization
- GPU support for faster processing
- Supports JPG, PNG, and JPEG image formats

## Requirements

- Python 3.9+
- PyTorch
- NumPy
- Matplotlib
- scikit-image
- Pillow

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/ad0883/colorization.git
   cd colorization
   ```

2. Create and activate a virtual environment:
   ```bash
   python3 -m venv vm
   source vm/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Basic Usage

To colorize an image, run:

```bash
/path/to/vm/bin/python demo_release.py -i <path_to_image>
```

### Examples

```bash
# Colorize an image from the imgs folder
/Users/akbroc/Desktop/Projects/colorization/vm/bin/python demo_release.py -i imgs/rose.jpg

# Colorize with a custom output filename prefix
/Users/akbroc/Desktop/Projects/colorization/vm/bin/python demo_release.py -i imgs/232.jpg -o my_output

# Use GPU for faster processing (if available)
/Users/akbroc/Desktop/Projects/colorization/vm/bin/python demo_release.py -i imgs/ansel_adams3.jpg --use_gpu
```

### Command Line Arguments

| Argument | Description | Default |
|----------|-------------|---------|
| `-i`, `--img_path` | Path to the input image | `imgs/ansel_adams3.jpg` |
| `-o`, `--save_prefix` | Prefix for output filenames | `saved` |
| `--use_gpu` | Enable GPU acceleration | Disabled |

### Output

The script generates two colorized versions of your image:
- `<prefix>_eccv16.png` - Colorized using ECCV 2016 model
- `<prefix>_siggraph17.png` - Colorized using SIGGRAPH 2017 model

## Project Structure

```
colorization/
├── demo_release.py      # Main script to run colorization
├── requirements.txt     # Python dependencies
├── README.md           # This file
├── colorizers/         # Neural network models
│   ├── __init__.py
│   ├── base_color.py
│   ├── eccv16.py
│   ├── siggraph17.py
│   └── util.py
├── imgs/               # Input images folder
└── imgs_out/           # Output images folder
```

## Supported Image Formats

- JPEG (.jpg, .jpeg)
- PNG (.png) - including images with transparency (alpha channel)

## Troubleshooting

### "command not found: python"
On macOS, use `python3` or the full path to the virtual environment's Python:
```bash
/Users/akbroc/Desktop/Projects/colorization/vm/bin/python demo_release.py -i imgs/your_image.jpg
```

### RuntimeWarning messages
Warnings about "divide by zero" or "overflow" during color conversion are normal and don't affect the output quality.

## Acknowledgments

This project is based on research from:
- [Colorful Image Colorization (ECCV 2016)](https://richzhang.github.io/colorization/)
- [Real-Time User-Guided Image Colorization (SIGGRAPH 2017)](https://richzhang.github.io/InteractiveColorization/)

## License

This project is for educational and research purposes.

---

**Author:** Alok Dwivedi

