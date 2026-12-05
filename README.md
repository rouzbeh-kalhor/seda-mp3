# SedaMP3

**Offline-first, browser-based batch video and audio to MP3 converter.**

> **Status:** Initial release candidate — the application and third-party notices are publicly available. A hosted demo has not yet been configured.

[**Download SedaMP3 (index.html)**](https://raw.githubusercontent.com/rouzbeh-kalhor/seda-mp3/main/index.html) · [Third-party notices](THIRD_PARTY_NOTICES.txt)

SedaMP3 turns local media files into MP3 audio without sending them to a conversion server. It is designed for lectures, courses, spoken audio and general media conversion. The application is packaged into a single HTML file, with English as the default interface language and Persian available from the language selector.

## Features

| Feature | Description |
| --- | --- |
| Batch conversion | Select multiple files or a folder and its subfolders. |
| Parallel processing | Choose between one and four concurrent conversion workers. |
| Queue management | Monitor progress, pause scheduling, cancel jobs and retry failed files. |
| Output options | Download a ZIP archive or save directly to a selected folder in compatible browsers. |
| Audio profiles | Speech-oriented mono and music-oriented output settings. |
| Quality preview | Compare up to 12 seconds of original and encoded audio in single-file mode. |
| Audio tracks | Select an audio track manually in single-file mode. |
| MP3 passthrough | Preserve existing MP3 frames when compatible, avoiding unnecessary re-encoding. |
| Reporting | Export a CSV report of batch results. |
| Languages | English by default; Persian with right-to-left layout. |
| Local processing | No conversion backend, account or media upload is required. |

## Quick start

1. [Download `index.html`](https://raw.githubusercontent.com/rouzbeh-kalhor/seda-mp3/main/index.html) (save the file locally).
2. Open it in a recent desktop version of Chrome or Edge. If local-file worker restrictions prevent conversion, use a local HTTP server.
3. Choose **Batch conversion** or **Single file & audio comparison**.
4. Add media files, select an audio profile and quality, then start conversion.
5. Save the MP3 output or download the completed batch as a ZIP archive.

## Audio quality

| Profile | Available target bitrates |
| --- | --- |
| Speech / lectures (mono) | 24, 32, 48, 64 kbps |
| Music / stereo | 80, 96, 128, 192 kbps |
| Music / mono source | 48, 64, 80, 112 kbps |

For spoken audio, start at 48 kbps and compare a sample before reducing the bitrate. MP3 encoding is lossy; direct MP3 extraction avoids an additional encoding loss when supported. Actual settings can depend on the input track.

## Supported media and browser requirements

The file picker accepts common media containers and audio formats, including MP4, MOV, MKV, WebM, WAV, FLAC, AAC, Ogg and MP3. Successful conversion depends on the selected audio codec and browser support.

- Recommended browser: recent desktop Chrome or Edge.
- JavaScript, Web Workers, WebAssembly and `DecompressionStream` must be available.
- Direct folder writing requires a secure context and File System Access API support. ZIP download is the alternative.
- Large files and high worker counts can consume considerable memory. Start with one worker on memory-constrained devices.
- Keep the tab open and prevent the device from sleeping during conversion. The queue is not persisted across reloads.

## Run locally

No package installation or application build is required. After obtaining the HTML file, if opening it directly does not work because of browser origin restrictions, run the following command from its folder with Python 3 installed:

```bash
python -m http.server 8080 --bind 127.0.0.1
```

Open <http://127.0.0.1:8080/>. On systems where Python 3 is exposed as `python3`, use that command instead. Stop the local server with Ctrl+C.

## How it works

The HTML contains the interface, JavaScript, compressed codec assets and ZIP writer. The application opens the local media, identifies its audio tracks and uses browser workers to decode and encode audio. Output is returned as a local download or written to a user-selected folder. The supplied Content Security Policy prohibits network connections via `connect-src 'none'`.

## Project status

The release candidate's JavaScript syntax and embedded gzip asset container have been checked, and the published application was verified against the supplied original, but end-to-end conversion and cross-browser compatibility have not been independently verified in the preparation environment. Representative media, batch processing and output modes should be tested before relying on the converter for large jobs.

## Third-party software and licensing

SedaMP3 contains bundled third-party components, including Mediabunny and its codec extensions, LAME, FFmpeg, Vazirmatn and fflate. Their notices are embedded in the application and available in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt). The original notices identify the corresponding Mediabunny source revision and upstream projects.

The application's own distribution license has not yet been selected. Third-party components retain their respective licenses. Verify the corresponding-source and redistribution obligations for the exact bundled codec builds, including any required build recipes or relinking materials, before public distribution. A generic permissive license would not replace those obligations.

## Author

Maintained by [Rouzbeh Kalhor](https://github.com/rouzbeh-kalhor).
