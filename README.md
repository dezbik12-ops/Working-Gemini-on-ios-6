# Gemini for iOS 6

An unofficial Gemini AI client built for legacy 32-bit Apple devices running iOS 6. It brings modern conversational AI to vintage hardware—such as the iPhone 4, iPhone 4s, iPhone 5, iPad 2, and iPod touch (5th generation)—using a lightweight native interface and a companion proxy/relay workaround for outdated TLS protocols.

## Features

- **Classic iOS 6 UI:** Native-feeling controls tailored for legacy screens and resolutions.
- **Legacy Network Compatibility:** Routes traffic through a relay or proxy to handle modern encryption and API requests.
- **Low Resource Footprint:** Built for older ARMv7 processors and limited RAM without heavy web views.

## Tested Devices

Currently tested on:

- **iPhone 4** — iOS 6.1.2
- **iPhone 4s** — iOS 6.1.3

Other iOS 6 devices (such as iPhone 5, iPad 2/3/4, or iPod touch 5th generation) have not been extensively tested yet.

## Setup & API Key Configuration

To use this client, you need your own **Google Gemini API key**.

### 1. How to Get a Gemini API Key

1. Open [Google AI Studio](https://aistudio.google.com/) in a modern browser and sign in with your Google account.
2. In the left sidebar (or top menu), click **Get API key**.
3. Click **Create API key**, select an existing Google Cloud project (or create a new one), and confirm.
4. Copy the generated key string (it starts with `AIza...`).

> **Security Note:** Never share your API key publicly or commit it to a public GitHub repository.

### 2. How to Add the API Key

Depending on how you run the client:

- **In the iOS 6 App:** Open the app on your device, go to **Settings**, and paste your `AIza...` key into the **API Key** field (along with your proxy/relay URL if required), then tap **Save**.
- **In the Proxy / Relay Server (if self-hosting):** Open your `.env` or configuration file (`config.json` / `.env`) in the server directory and set:
  ```env
  GEMINI_API_KEY=your_api_key_here
