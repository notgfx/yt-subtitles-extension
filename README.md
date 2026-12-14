# YouTube Subtitle Summarizer

A Chrome extension that makes it easier to extract, analyze, and summarize YouTube video subtitles using AI.

### Features

- **Subtitle Extraction** - Retrieve and download subtitles from YouTube videos.
- **AI-Powered Summaries** - Generate concise, structured summaries of video content using external LLM APIs.
- **Multiple LLM Providers** - Connect to compatible AI providers using your own API keys and select available models.
- **Custom API Configuration** - Configure API endpoints, keys, and models.
- **Proxy Support** - Route API requests through configured proxies to use alternative network connections.
- **Proxy Testing** - Import and test multiple proxy servers, check their availability, and inspect connection details.
- **Settings Management** - Export and import extension settings, including API and proxy configurations.
- **Browser Integration** - Access the extension directly from YouTube without switching between applications.

### Installation

Since the extension is not installed from the Chrome Web Store, it must be loaded manually using Chrome's Developer Mode.

1. **Download the source code** - Clone this repository or download and extract it as a ZIP archive.
2. **Open Chrome Extensions** - Navigate to `chrome://extensions/` in your browser.
3. **Enable Developer Mode** - Turn on the **Developer mode** toggle in the top-right corner of the extensions page.
4. **Load the extension** - Click the **Load unpacked** button and select the project directory containing the extension's `manifest.json` file.
5. **Verify installation** - The YouTube Subtitle Summarizer extension should now appear in your list of installed extensions.
6. **Start using the extension** - Open any supported YouTube video and access the extension's functionality.

**Note:** If you update the source code manually, return to `chrome://extensions/` and click the **Reload** button on the extension card to apply the changes.

### Requirements

- Google Chrome or another Chromium-based browser.
- An API key from a supported LLM provider for AI-powered summaries.
- An internet connection.

### Privacy

The extension uses user-provided API credentials and configuration. Keep your API keys private and avoid sharing exported settings files containing sensitive information.
