# Hi, I'm Rohith 👋

**Python developer building AI you can talk to.** My projects are voice agents: apps that listen, work out a reply with an LLM, and answer out loud.

## Main project: [ArcNova](https://github.com/rohithkumar20211/murf-voice-agent)

A voice assistant that runs in the browser and has the personality of a certain billionaire inventor.

> 🎙️ Your voice → **AssemblyAI** (speech to text) → **Gemini** (writes the reply) → **Murf** (text to speech) → 🔊 Spoken reply
>
> A FastAPI server runs each step and exchanges live audio and text with the browser over a WebSocket.

- **Live conversation:** your words are transcribed as you speak, and the reply appears as it's being written.
- **Memory:** earlier messages in a session are sent with each new one, so follow-up questions make sense.
- **Useful answers:** it can look up news, weather and air quality.
- **Security:** changing API keys on a deployed server requires an admin token, and the status page never shows any part of a key.
- **Tests:** 21 automated tests cover chat memory, file uploads and access to settings.

## Nine agents from a 10-day challenge

For [Murf AI's November 2025 challenge](https://github.com/rohithkumar20211/ten-days-of-voice-agents-2025), I built a series of voice agents on LiveKit, starting from the organizers' template. Four of them:

| Agent | What it does |
| --- | --- |
| 🎓 **Coding tutor** | Teaches concepts in three learning modes and tracks mastery |
| 🛡️ **Fraud alert** | Verifies the customer, reviews a suspicious transaction and records the outcome |
| 🛒 **Grocery ordering** | Manages a cart, adds the ingredients for a recipe and places the order |
| 💼 **Sales rep** | Answers common questions and collects lead details |

## Toolbox

| Area | Tools |
| --- | --- |
| **Languages** | Python, JavaScript, HTML/CSS |
| **Backend** | FastAPI, WebSockets, Pydantic, pytest |
| **Voice and AI** | LiveKit Agents, Google Gemini, AssemblyAI, Deepgram, Murf |
