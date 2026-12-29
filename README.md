# VTT Files Merger & Text Converter

A lightweight, open-source, **100% offline** web application that merges multiple `.vtt` (WebVTT) subtitle or transcript files into a single clean text or Markdown document—automatically using each VTT filename as the section header.

🔗 **Live Demo:** https://shaiksalmankhan.github.io/vtt-merger/

## Features

- **100% Offline & Private:** Runs entirely in your browser inside a single HTML file with zero external dependencies, no servers, and no file uploads.
- **Filename-Based Section Headers:** Automatically organizes merged content using each `.vtt` filename as the section title, with 4 customizable header formats and an option to strip the `.vtt` extension.
- **Smart WebVTT Parsing:** Removes `WEBVTT` headers, `NOTE`/`STYLE`/`REGION` blocks, cue IDs, timestamps, and HTML/VTT markup tags while decoding HTML entities.
- **Clean Formatting Options:** Toggle speaker names (`<v>` tags), remove consecutive duplicate lines, or merge cues into continuous paragraphs.
- **Flexible Queue Management:** Drag-and-drop multiple files, reorder manually, or use Natural Sort (A–Z) and Reverse Order.
- **Live Preview & Export:** Edit the merged output directly in the browser, view file/word/character counts, copy to clipboard, or download as `.txt` or `.md`.
- **Light & Dark Theme:** Built-in theme toggle using clean system fonts.

## How to Use

### Online (GitHub Pages)
Visit https://shaiksalmankhan.github.io/vtt-merger/, drop your `.vtt` files into the queue, adjust your formatting options, and copy or download the merged result.

### Completely Offline
1. Download `index.html` from this repository.
2. Double-click `index.html` to open it in any modern web browser (Chrome, Edge, Firefox, Safari).
3. No internet connection or installation required.

## License

This project is open source and available under the [MIT License](LICENSE).
