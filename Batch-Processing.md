# ImageUpscaler - The Easiest Way to Enhance Your Photos! 🚀

<p align="center">
 <img height="400" width="400" src="https://github.com/aa-sikkkk/ImageUpscaler/assets/152005759/0af66753-5e4a-4322-ac35-fade40b1656b">
</p>
<p align="center">
  <img src="https://img.shields.io/github/license/aa-sikkkk/ImageUpscaler" alt="License">
  <img src="https://img.shields.io/github/issues/aa-sikkkk/ImageUpscaler" alt="Issues">
  <img src="https://img.shields.io/github/stars/aa-sikkkk/ImageUpscaler" alt="Stars">
</p>


# Batch Processing

## Overview
Batch Processing allows you to efficiently process multiple images at once. This feature includes progress tracking, error handling, and flexible output management.

## Features
- Multi-threaded processing
- Progress tracking
- Error handling
- Output management
- Metadata preservation
- Thumbnail generation

## Usage
```bash
imageUpscaler process --input my_photos --output enhanced_photos --config config.json
```

## Configuration
```json
{
    "batch_processing": {
        "enabled": true,
        "max_workers": 4,
        "chunk_size": 10
    },
    "output_settings": {
        "preserve_original": true,
        "create_thumbnails": true,
        "thumbnail_size": [200, 200],
        "naming_convention": "{original_name}_enhanced_{timestamp}"
    }
}
```

## Best Practices
- Adjust max_workers based on your CPU cores
- Set chunk_size based on available memory
- Enable preserve_original for safety
- Use meaningful naming conventions
- Monitor progress with tqdm progress bars