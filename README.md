# KeyVerify 🌊

## 📝 Description
KeyVerify is a sleek, local-first universal API tester designed for developers and AI enthusiasts. 

When working with multiple AI models across different providers (like OpenAI, Groq, or Gemini), managing and verifying API keys can be a hassle. KeyVerify solves this by giving you a single, unified interface to test your keys instantly. 

Most importantly, it prioritizes **security and privacy**. KeyVerify is a completely serverless, single-file web application. It runs entirely within your browser, meaning your sensitive API keys are never transmitted to any third-party servers, databases, or logs—they go directly from your machine to the official AI provider.

## 📸 Screenshots

### Main Interface
![KeyVerify Interface](screenshot-1.png)

### Auto-Detection
![KeyVerify Auto Detection](screenshot-2.png)

### Live Testing
![KeyVerify Live Testing](screenshot-3.png)

## ✨ Features

- **Universal Support**: Test keys for **OpenAI**, **Groq**, **Gemini**, **Mistral**, **Cohere**, and **OpenRouter**.
- **Auto-Detection**: Just paste your key! The app intelligently detects the provider based on the key prefix (e.g., `sk-ant-` -> Anthropic, `gsk_` -> Groq) and auto-selects the right tab.
- **100% Secure & Local**: No servers, no databases, no tracking. Your API keys are used entirely client-side, ensuring maximum privacy.
- **Smart Error Handling**: Differentiates between invalid keys and deprecated models (e.g., catching discontinued Groq models and providing actionable steps).
- **Oceanic UI**: Features a meticulously crafted, 5-color fluid ocean gradient theme with modern glassmorphism elements.

## 🚀 How to Use

1. Clone this repository or simply download the `index.html` file.
2. Double click `index.html` to open it in any modern web browser.
3. Paste your API key. The app will auto-detect the provider.
4. (Optional) Adjust the test prompt.
5. Click **Run Test**!

## 🛠️ Customization

If a provider updates their model names (e.g., a model gets deprecated), you can easily update the `index.html` file yourself. 

Simply open `index.html` in a text editor, scroll to the `<script>` tag at the bottom, and update the `defaultModel` field within the `PROVIDERS` object!