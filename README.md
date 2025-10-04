# FancyChatApp Interview

A minimal Next.js chat application that uses OpenRouter API for AI responses.

## Features

- Clean, minimal chat interface
- Real-time messaging with AI
- Responsive design with Tailwind CSS
- TypeScript support
- OpenRouter API integration

## Setup Instructions

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Set up environment variables:**
   - Copy `env.example` to `.env.local`
   - Get your OpenRouter API key from [OpenRouter](https://openrouter.ai/)
   - Add your API key to `.env.local`:
     ```
     OPENROUTER_API_KEY=your_api_key_here
     OPENROUTER_MODEL=meta-llama/llama-3.1-8b-instruct:free
     ```

3. **Run the development server:**
   ```bash
   npm run dev
   ```

4. **Open your browser:**
   Navigate to [http://localhost:3000](http://localhost:3000)

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## Tech Stack

- **Next.js 12** - React framework
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **OpenRouter API** - AI responses

## Usage

1. Start the application
2. Type your message in the input field
3. Press Enter or click Send
4. Wait for the AI response
5. Continue the conversation!

## Configuration

You can change the AI model by updating the `OPENROUTER_MODEL` environment variable. Some popular free models include:

- `meta-llama/llama-3.1-8b-instruct:free`
- `microsoft/phi-3-mini-128k-instruct:free`
- `google/gemma-2-9b-it:free`

## Troubleshooting

- Make sure your OpenRouter API key is valid
- Check that you have sufficient credits in your OpenRouter account
- Ensure all environment variables are properly set
