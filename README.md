# Miss Coconut — Voice-Interactive Digital Twin

A voice-interactive AI persona embedded in my portfolio as a live assistant.
Talk to her, and she talks back — in my voice.

## Live Demo
https://cheryl-digital-twin.vercel.app

## Tech Stack
- **LLM**: Google Gemini 1.5 Flash (conversational reasoning)
- **Voice Synthesis**: ElevenLabs (cloned voice)
- **Speech Input**: Web Speech API (browser-native STT)
- **Deployment**: Vercel with serverless API proxying (API keys server-side only)

## Architecture
Browser captures voice via Web Speech API → Vercel serverless function → 
Gemini generates response → ElevenLabs synthesizes in cloned voice → 
audio plays back in browser. 4-state UI: idle / listening / thinking / speaking.

## Run Locally
1. Clone the repo
2. Create `.env.local`:
