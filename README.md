# FastVLM Classify

Standalone uv script for image classification using Apple's FastVLM models.

## Features

- 🚀 **Zero setup** - Just run the script with `uv`
- 📦 **Auto-downloads** - Automatically downloads FastVLM models and dependencies  
- 🔧 **Self-contained** - No conda or complex environment setup required
- 🎯 **Multiple models** - Support for 0.5B, 1.5B, and 7B parameter models

## Requirements

- Python 3.10+
- [uv](https://docs.astral.sh/uv/) package manager

## Usage

```bash
# Basic classification
./fastvlm-classify --image-file path/to/image.jpg

# Custom prompt
./fastvlm-classify --image-file image.jpg --prompt "What objects are in this image?"

# Use different model (default is 0.5b_stage3)
./fastvlm-classify --image-file image.jpg --model 1.5b_stage3

# List available models
./fastvlm-classify --list-models
```

## Available Models

- `0.5b_stage2` - 0.5B parameters, stage 2 training
- `0.5b_stage3` - 0.5B parameters, stage 3 training (default)
- `1.5b_stage2` - 1.5B parameters, stage 2 training  
- `1.5b_stage3` - 1.5B parameters, stage 3 training
- `7b_stage2` - 7B parameters, stage 2 training
- `7b_stage3` - 7B parameters, stage 3 training

## How it works

1. **Auto-installation**: Uses uv's inline dependencies to install FastVLM from Apple's GitHub repo
2. **Model download**: Automatically downloads and caches model files on first use
3. **Config patching**: Monkey-patches missing mobileclip configuration files
4. **GPU acceleration**: Automatically uses CUDA if available, falls back to CPU

## Credits

Built on top of Apple's [ml-fastvlm](https://github.com/apple/ml-fastvlm) research.