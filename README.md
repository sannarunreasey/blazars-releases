# Blazars AI Media Player

Windows x64 media player by Tech Random. Play local media, capture frames, load subtitles and edit images offline with ONNX Runtime.

[**Download the latest Windows installer**](https://github.com/sannarunreasey/blazars-releases/releases/latest) · [All releases](https://github.com/sannarunreasey/blazars-releases/releases) · [Telegram](https://t.me/techrandomkh)

Choose the x64 Setup executable under Assets. The installer is unsigned.

## Features and tools

**Try it offline.** Open a video, select **Capture**, then choose **Edit with AI → Local · ONNX Runtime**. Pick an effect and select **Apply locally**. Open the result in **Gallery** and choose **Save PNG**. Your original file stays unchanged.

### Offline tools

| Tool | What you can do |
| --- | --- |
| **Open file** | Play local video or music, view a photo, or drag a file onto the window. Press Space to pause, use the arrow keys to skip 10 seconds, or press F for fullscreen. |
| **Capture** | Pause a video at the current frame, then copy the image, save a PNG or start an edit. |
| **Gallery** | Reopen saved frames and edited images. Export anything you want to keep before clearing app data. |
| **AI Image → Local** | Remove the background, blur it, replace it with white, or use **Color splash** to keep the subject in color against a grayscale background. **Upscale 3×** accepts images up to 1365 pixels on each side. The bundled ONNX models run on your CPU without an API key or GPU. |
| **Subtitles** | Load a UTF-8 SRT or VTT file, display captions and export SRT. Export before switching videos. |
| **Settings → Use FFmpeg for missing audio or video** | Make a temporary playback copy when a file has missing sound or video. Requires FFmpeg on your Windows PATH. |

### Online tools

Choose **OpenAI** or **Google Gemini** separately for images and subtitles in **Settings**. Windows Credential Manager stores your keys. **Test connection** checks provider access without sending media. Generating images or subtitles may incur provider charges.

| Tool | What happens when you use it |
| --- | --- |
| **AI Image → Cloud** | Describe the change you want. Generating sends your prompt and a PNG copy of the selected image to the provider. Compare the result with the original and save it from Gallery. |
| **Subtitles → Generate subtitles** | Detect speech or select the video language, then optionally choose a translation language. Requires FFmpeg and sends the full video's audio in five-minute sections. OpenAI translation also sends transcript text. |
| **About → Check for updates** | Check GitHub for a newer Windows installer without an AI key. You can disable startup checks in About. |

## Screenshots

![Blazars playing Horizon with the sidebar and playback controls visible](screenshots/player.png)

| Offline AI image editing | Frame capture |
| --- | --- |
| [![ONNX Runtime with 3x upscaling selected](screenshots/onnx.png)](screenshots/onnx.png) | [![Captured frame with save, copy and edit controls](screenshots/capture.png)](screenshots/capture.png) |
| **Saved frames** | **Subtitle playback** |
| [![Gallery with three saved frames](screenshots/gallery.png)](screenshots/gallery.png) | [![A local SRT caption displayed during playback](screenshots/captions.png)](screenshots/captions.png) |

[View the galaxy home screen](screenshots/home.png) · Select any image for a full-size view.

