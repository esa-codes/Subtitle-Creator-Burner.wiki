# Subtitle Creator & Burner

A powerful desktop application for creating, translating, and burning subtitles into videos using OpenAI's Whisper models.

## Table of Contents
- [Features](#features)
- [Installation](#installation)
- [Requirements](#requirements)
- [Usage](#usage)
  - [Quick Start](#quick-start)
  - [Detailed Guide](#detailed-guide)
- [Models](#models)
- [Translation](#translation)
- [Settings](#settings)
- [Technical Details](#technical-details)
- [Troubleshooting](#troubleshooting)

## Features

- **Subtitle Creation**: Automatically generate subtitles from video files using OpenAI's Whisper models
- **Multiple Languages**: Support for multiple languages with auto-detection capability
- **Translation**: Built-in subtitle translation powered by Google Translate
- **Subtitle Burning**: Embed subtitles directly into videos with customizable styling
- **Model Management**: Download and manage different Whisper models based on your needs
- **User-Friendly Interface**: Intuitive GUI with progress tracking and status updates
- **Customization**: Extensive options for font styling and video encoding

## Installation

1. Ensure you have Python 3.8 or higher installed
2. Install the required dependencies:
```bash
pip install -r requirements.txt
```
3. Install FFmpeg:
   - **Windows**: Download from [FFmpeg website](https://ffmpeg.org/download.html)
   - **Linux**: `sudo apt-get install ffmpeg`
   - **macOS**: `brew install ffmpeg`

## Requirements

- Python 3.8+
- FFmpeg
- PyQt6
- OpenAI Whisper
- deep-translator
- humanize

## Usage

### Quick Start

1. Launch the application:
```bash
python main.py
```
2. Select your video file using the "Browse" button
3. Choose a Whisper model and download it if needed
4. Click "Start Processing" to generate and burn subtitles

### Detailed Guide

#### 1. File Selection
- Use the "Video" browse button to select your input video
- The SRT path will be automatically generated based on the video filename
- You can manually select an existing SRT file if needed

#### 2. Model Selection
- Choose from five available Whisper models:
  - **tiny**: Fastest, least accurate (150MB)
  - **base**: Fast, decent accuracy (400MB)
  - **small**: Balanced speed/accuracy (1GB)
  - **medium**: Slower, more accurate (3GB)
  - **large**: Slowest, most accurate (6GB)
- Click "Download Model" if the selected model isn't already cached

#### 3. Font Settings
- **Size**: Choose from 16 to 48 points
- **Font**: Select from Arial, Times New Roman, Helvetica, or Courier
- **Color**: White, yellow, green, or cyan
- **Outline**: Black, white, or none

#### 4. Translation Options
- Select source and target languages
- Click "Translate SRT" to translate existing subtitles
- Choose whether to use the translated file for burning

#### 5. Video Settings
- **Quality**: CRF value (18-28, lower is better quality)
- **Preset**: Encoding speed preset (faster = lower compression efficiency)

## Models

The application uses OpenAI's Whisper models for speech recognition:

| Model | Size | Description | Use Case |
|-------|------|-------------|-----------|
| tiny | 150MB | Fastest processing, lower accuracy | Quick tests, short clips |
| base | 400MB | Good balance for basic needs | General purpose |
| small | 1GB | Better accuracy, reasonable speed | Recommended default |
| medium | 3GB | High accuracy, slower processing | Professional use |
| large | 6GB | Highest accuracy, slowest | When accuracy is critical |

Models are downloaded to `~/.cache/whisper/` and cached for future use.

## Translation

The translation feature supports all languages available through Google Translate. The process:

1. Loads the original SRT file
2. Preserves timing and formatting
3. Translates only the text content
4. Creates a new SRT file with the translated content
5. Offers to use the translated file for burning

## Settings

Settings are automatically saved to `~/.subtitle_app/settings.json` and include:

- Font preferences
- Selected Whisper model
- Default language
- Video quality settings
- Encoding presets

## Technical Details

### File Structure
```
.
├── core/
│   ├── processor.py      # Main processing logic
│   └── model_info.py     # Model information and constants
├── gui/
│   └── main_window.py    # PyQt6 GUI implementation
├── utils/
│   └── translator.py     # Translation functionality
└── main.py              # Application entry point
```

### Processing Pipeline

1. **Audio Extraction**
   - Uses FFmpeg to extract WAV audio
   - Converts to 16kHz mono format

2. **Speech Recognition**
   - Loads selected Whisper model
   - Processes audio in segments
   - Generates timestamped transcription

3. **SRT Generation**
   - Formats transcription into SRT format
   - Handles timing and text formatting

4. **Subtitle Burning**
   - Uses FFmpeg with subtitle filter
   - Applies custom font styling
   - Encodes with specified quality settings

## Troubleshooting

### Common Issues

1. **FFmpeg Not Found**
   - Ensure FFmpeg is installed and in system PATH
   - Restart application after installation

2. **Model Download Fails**
   - Check internet connection
   - Verify sufficient disk space
   - Try downloading a smaller model first

3. **Processing Errors**
   - Check log file at `subtitle_app.log`
   - Ensure video file is not corrupted
   - Try with different quality settings

### Error Logging

The application maintains detailed logs at `subtitle_app.log` with:
- Timestamp
- Error level
- Detailed error messages
- Processing status updates

For additional support or bug reports, please open an issue on the GitHub repository.