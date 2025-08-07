# AI Chatbot with Live Responses

[![GitHub](https://img.shields.io/github/license/yourusername/ai-chatbot)](https://github.com/yourusername/ai-chatbot/blob/main/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/yourusername/ai-chatbot)](https://github.com/yourusername/ai-chatbot/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/yourusername/ai-chatbot)](https://github.com/yourusername/ai-chatbot/issues)

An intelligent chatbot with live typing responses, powered by OpenRouter API. Features a modern Glassmorphism design with floating controls and full PWA support.

## Features

- 🤖 **Live Responses**: Text appears as if the AI is typing in real-time
- 🔗 **OpenRouter API Integration**: Connects to various AI models
- 🌈 **Glassmorphism Design**: Modern UI with transparency effects
- 🌙 **Light/Dark Theme**: Toggle between themes with floating button
- 📱 **Fully Responsive**: Optimized for mobile and desktop
- 🚀 **PWA Support**: Install as a standalone application
- 📁 **Chat History**: Save and manage multiple conversations
- 🖼️ **Image Upload**: Send images with your messages
- ⚙️ **Floating Controls**: Access settings, history, and new chat easily

## Installation

### Method 1: Browser Installation
1. Open `index.html` in Chrome or Edge
2. Click the install icon in the address bar
3. Select "Install" to add to your home screen

### Method 2: Manual Installation
1. Place all files in the same directory:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
2. Open `index.html` in your browser
3. Use browser's install option

## Usage

1. **Set API Key**:
   - Click the settings button (⚙️)
   - Enter your OpenRouter API key
   - Select your preferred AI model

2. **Start Chatting**:
   - Type your message in the input field
   - Press Enter or click Send
   - Watch the AI response appear live

3. **Manage Chats**:
   - Create new chats with the + button
   - View chat history with the history button (🕒)
   - Edit or delete chats from the history modal

4. **Customize Experience**:
   - Toggle dark/light theme with the moon/sun button
   - Upload images to include with your messages

## Requirements

- Modern web browser (Chrome, Edge, Firefox, Safari)
- OpenRouter API key (get one at [openrouter.ai](https://openrouter.ai))
- Internet connection for API access

## Supported Models

The chatbot supports all models available through OpenRouter:
- OpenAI GPT models
- Anthropic Claude models
- Google PaLM models
- Meta Llama models
- And many more...

## Customization

### Adding Icons
Place these files in the same directory as `index.html`:
- `icon-192.png` (192x192 pixels)
- `icon-512.png` (512x512 pixels)

### Modifying Styles
All styles are contained within the `<style>` tag in `index.html`. You can modify colors, fonts, and layout directly.

## Technical Details

### Architecture
- Single HTML file application
- Vanilla JavaScript with no external dependencies
- CSS with Glassmorphism effects
- Service Worker for offline support

### Data Storage
- All data stored in browser's localStorage
- API key encrypted in localStorage
- Chat history persists between sessions

### API Integration
- Connects to OpenRouter's chat completion endpoint
- Supports streaming responses for live typing effect
- Handles authentication with Bearer token

## Troubleshooting

### API Key Issues
- Ensure your API key is correct
- Check your OpenRouter account for quota limits
- Verify your browser allows third-party API calls

### Performance Issues
- Slow responses may be due to API latency
- Large images may take longer to process
- Try switching to a different AI model

### Installation Problems
- Ensure all files are in the same directory
-