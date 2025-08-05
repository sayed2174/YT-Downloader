# YT Downloader - Android App

A powerful and feature-rich YouTube video downloader Android application built with Java and Python integration. This app allows users to download YouTube videos in various formats and qualities, with advanced features like playlist support, batch merging, and multiple download engines.

## 🚀 Features

### Core Functionality
- **YouTube Video Download**: Download videos from YouTube URLs in multiple formats and qualities
- **Playlist Support**: Download entire YouTube playlists with quality selection
- **Multiple Download Engines**: 
  - Default yt-dlp engine
  - Aria2c for faster downloads
- **Format Selection**: Choose from available video/audio formats with detailed information
- **Quality Options**: Best Quality, 1080p, 720p, 480p, 360p, Audio Only

### Advanced Features
- **Video/Audio Merging**: Merge separate video and audio files into complete videos
- **Batch Merge**: Process multiple video-audio pairs simultaneously
- **Download History**: Track and reuse previously downloaded URLs
- **Clipboard Integration**: Automatically detect YouTube URLs from clipboard
- **Progress Tracking**: Real-time download progress with notifications
- **Pause/Resume**: Pause and resume downloads at any time
- **Thumbnail Preview**: Display video thumbnails for better identification

### User Interface
- **Material Design 3**: Modern, intuitive interface following Material Design guidelines
- **Dark/Light Theme**: Support for both light and dark themes
- **Responsive Layout**: Optimized for various screen sizes
- **Progress Indicators**: Visual feedback for all operations

## 📱 Screenshots

*[Screenshots would be added here]*


#### Python Dependencies used on app
```python
yt-dlp
pytube
pillow
humanize
requests
ffmpeg-python
```

## 📋 Requirements

- **Android**: API level 24+ (Android 7.0+)
- **Target SDK**: API level 36 (Android 14)
- **Python**: 3.13
- **Permissions**:
  - Internet access
  - Storage read/write
  - Media location access
  - Notification permissions


## 📖 Usage

### Basic Download
1. Launch the app
2. Paste a YouTube URL in the input field
3. Choose download settings (Default/Aria2c)
4. Tap "Fetch" to get available formats
5. Select desired format(s) from the list
6. Tap "Download" to start downloading

### Playlist Download
1. Paste a YouTube playlist URL
2. Choose quality for all videos
3. Select videos to download from the playlist
4. Start batch download

### Video/Audio Merging
1. Download separate video and audio files
2. Use the merge feature to combine them
3. Choose single merge or batch merge mode
4. Select matching video-audio pairs
5. Start merging process

## 🔧 Configuration

### Download Settings
- **Default Settings**: Uses yt-dlp with standard configuration
- **Aria2c**: Faster downloads with aria2c engine
- **Quality Selection**: Choose from predefined quality options

### Storage
- Downloads are saved to the device's external storage
- Videos are organized in the app's download directory
- Automatic file naming based on video titles

## 🐛 Troubleshooting

### Common Issues
1. **Permission Denied**: Ensure all required permissions are granted
2. **Download Fails**: Check internet connection and URL validity


### Debug Mode
Enable debug logging by checking Android logs:
```bash
adb logcat | grep "YT Downloader"
```

### Development Guidelines
- Follow Android coding conventions
- Use Material Design 3 components
- Maintain Python code quality
- Add proper error handling
- Include unit tests for new features

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⚠️ Disclaimer

This application is for educational and personal use only. Please respect YouTube's Terms of Service and copyright laws. The developers are not responsible for any misuse of this application.

## 🙏 Acknowledgments

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) - YouTube downloader library
- [FFmpeg](https://ffmpeg.org/) - Multimedia framework
- [Material Design](https://material.io/) - Design system
- [Chaquopy](https://chaquo.com/chaquopy/) - Python for Android

## 📞 Support

If you encounter any issues or have questions:
- Open an issue on GitHub
- Check the troubleshooting section
- Review the code documentation


YT Downloader - Android App summary [breifly]
🚀 Features
Download YouTube videos in multiple formats and qualities
Download entire YouTube playlists with quality selection
Choose between default yt-dlp engine or Aria2c for faster downloads
Select from available video/audio formats with detailed info
Merge separate video and audio files into complete videos
Batch merge multiple video-audio pairs
Track and reuse previously downloaded URLs (Download History)
Automatically detect YouTube URLs from clipboard
Real-time download progress with notifications
Pause and resume downloads at any time
Display video thumbnails for easy identification
Modern Material Design 3 interface with dark/light theme support

📖 Usage
Download a Video
Launch the app
Paste a YouTube URL in the input field
Choose download settings (Default/Aria2c)
Tap "Fetch" to get available formats
Select desired format(s) from the list
Tap "Download" to start downloading
Download a Playlist
Paste a YouTube playlist URL
Choose quality for all videos
Select videos to download from the playlist
Start batch download
Merge Video/Audio
Download separate video and audio files
Use the merge feature to combine them
Choose single or batch merge mode
Select matching video-audio pairs
Start merging process

---

**Version**: 8.1_Discortion  
**Last Updated**: December 2024
