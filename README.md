# CyberASCII Vision

CyberASCII Vision is a React application built with Vite that leverages the Google Gemini API to generate and manipulate ASCII art.

## Features

- **Google Gemini API Integration**: Uses `@google/genai` to harness the power of advanced AI for content generation and ASCII translation.
- **Modern UI Components**: Built with React and Lucide React icons for a sleek and responsive interface.
- **Fast Development**: Powered by Vite and TypeScript for instantaneous HMR and robust type safety.

## Tech Stack

- **Frontend**: React 19, TypeScript
- **Bundler**: Vite
- **Icons**: Lucide React
- **AI SDK**: `@google/genai`

## Prerequisites

- Node.js (v18 or higher recommended)
- npm
- A Gemini API Key from [Google AI Studio](https://aistudio.google.com/)

## Setup Instructions

1. **Navigate to the project directory**:
   ```bash
   cd Ascii-vision
   ```

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Configure Environment Variables**:
   Create or edit the `.env.local` file in the root of the project directory to include your Gemini API key:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

4. **Run the Development Server**:
   ```bash
   npm run dev
   ```
   The application will start, usually accessible at [http://localhost:5173](http://localhost:5173).

## Building for Production

To build the application for production, run:

```bash
npm run build
```

This will generate an optimized build in the `dist` directory. You can preview the production build using:

```bash
npm run preview
```
