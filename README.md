# Smart Chatbot Widget – User Guide

This guide will help you install and configure the **Smart Chatbot Widget** in any web application.  

---

## 1. Install the Widget Package

Download and install the widget package:

```bash
npm install https://github.com/rahulbca18/smart_chatbot_widget/blob/main/smart-chatbot-widget-1.2.0.tgz
Or, if you are using Yarn:

```bash 
yarn add https://github.com/rahulbca18/smart_chatbot_widget/blob/main/smart-chatbot-widge

2. Configure the Chatbot

Add a configuration object in your project:

const config: ChatbotConfig = {
  apiUrl: 'https://your-api-endpoint.com',   // Endpoint will be provided
  username: 'admin',                         // Username will be provided
  password: 'PasswordWillBeProvided',        // Password will be provided
  theme: 'light',                            // 'light' or 'dark'
  position: 'bottom-right',                  // 'bottom-right' | 'bottom-left'
  primaryColor: '#007bff',                   // Customize button color
  headerColor: '#87CEEB',                    // Customize header color
  title: 'vAsk'                              // Chatbot title
};

3. Embed in Your Web Page

Place the widget in your HTML/React code:

<ChatbotWidget config={config} />

Example Usage (React)

import React from 'react';
import { ChatbotWidget } from 'smart-chatbot-widget';

const App = () => {
  const config = {
    apiUrl: 'https://your-api-endpoint.com',
    username: 'admin',
    password: 'PasswordWillBeProvided',
    theme: 'light',
    position: 'bottom-right',
    primaryColor: '#007bff',
    headerColor: '#87CEEB',
    title: 'vAsk'
  };

  return (
    <div>
      <h1>Welcome to My Website</h1>
      <ChatbotWidget config={config} />
    </div>
  );
};

export default App;

Notes

You will receive the API endpoint, username, and password from the chatbot administrator.

All other fields (theme, position, colors, title) are customizable.

Works with both React and plain HTML/JS pages.