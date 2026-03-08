# AI Brand Tweet Generator

Generate 10 on-brand tweets instantly using AI. Simply input your brand details, and the app will analyze your brand's voice and create authentic tweets tailored to your style.

## Features

- 🎯 Brand voice analysis powered by Claude AI
- ✦ 10 unique, on-brand tweet generations
- 🎨 Modern dark UI with glassmorphism design
- 📱 Fully responsive design
- 📋 One-click copy tweets to clipboard
- 🎭 Multiple tweet types (engaging, promotional, witty, informative)

## Setup Instructions

### 1. Get Your API Key

1. Visit [Anthropic Console](https://console.anthropic.com)
2. Sign up or log in to your account
3. Go to **API Keys** section
4. Create a new API key and copy it

### 2. Configure Environment Variables

Create a `.env.local` file in the project root and add:

```env
REACT_APP_ANTHROPIC_API_KEY=your_api_key_here
```

Replace `your_api_key_here` with your actual Anthropic API key.

### 3. Install Dependencies

```bash
npm install
```

### 4. Run the Development Server

```bash
npm start
```

The app will be available at `http://localhost:5173/`

## How to Use

1. **Enter Brand Name** (required) - e.g., Nike, Zomato, Notion
2. **Enter Industry/Category** - e.g., Sportswear, Food Tech, Productivity
3. **Select Campaign Objective** - Choose from predefined options
4. **Describe Products/Services** - Tell us what the brand does
5. **Pick Brand Tones** - Select up to 4 tones that match your brand (Witty, Bold, Minimal, Premium, etc.)
6. **Click "Generate 10 Tweets"** - Wait for the AI to analyze and generate tweets
7. **Copy tweets** - Click the "copy" button on any tweet to copy to clipboard

## Project Structure

```
.
├── src/
│   ├── App.jsx              # Main React component
│   └── main.jsx             # React entry point
├── index.html               # HTML entry point
├── vite.config.js           # Vite configuration
├── package.json             # Dependencies
├── .env.local              # Environment variables (create this)
├── .gitignore              # Git ignore rules
└── README.md               # This file
```

## Technologies Used

- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **Claude AI** - Tweet generation engine
- **CSS 3** - Styling with CSS custom properties

## Troubleshooting

### "API Key missing" Error
- Make sure you created `.env.local` file in the project root
- Verify the `REACT_APP_ANTHROPIC_API_KEY` is set correctly
- Restart the dev server after adding the key (Vite needs to reload environment variables)

### API Request Failed
- Check your API key is valid and active
- Verify your Anthropic account has credits/quota
- Check browser console for detailed error messages

### No Output After Generation
- Check the browser console (F12) for any JavaScript errors
- Verify the JSON response from Claude is valid
- Try with a different brand name

## Build for Production

```bash
npm run build
```

This creates an optimized build in the `dist/` folder.

## License

MIT

## Support

For issues with the app, check the browser console for detailed error messages. For Anthropic API issues, visit [Anthropic Support](https://support.anthropic.com).
