# FlashGenius

**An AI flashcard generator. Type a topic, paste your notes or just say what you're learning, and get ready-to-study flashcards.**

FlashGenius combines four generative AI techniques: **prompt engineering**, **retrieval-augmented generation (RAG)**, **multimodal input and output** (voice in, voice out) and **synthetic data generation**.

🎥 **Demo video:** [Releases → FlashGenius Demo](https://github.com/narasimhareddyvalam/FlashGenius/releases/tag/FlashGenius)

| Generate cards on any topic | Cards grounded in your own notes, with a citation | Alternative phrasings of a card |
|---|---|---|
| ![Flashcard](docs/images/flashcard.png) | ![RAG answer with citation](docs/images/rag-answer.png) | ![Card variations](docs/images/variations.png) |

---

## Features

### 1. Prompt engineering
- Structured prompts for **GPT-3.5 Turbo** that change with the chosen difficulty (basic, intermediate, advanced)
- **JSON-mode** output, so every card comes back as a clean `{question, answer}` object
- Fallback parsing that still recovers cards when the model wraps its JSON in extra text

### 2. Retrieval-augmented generation (RAG)
- Add your own study notes to a personal **Knowledge Library**
- Notes are split into overlapping chunks (3 paragraphs each, 1 paragraph of overlap)
- Each chunk is turned into a vector **in the browser** with **TensorFlow.js** and the **Universal Sentence Encoder**
- Your topic is matched against the chunks by **cosine similarity**. Relevant chunks (similarity above 0.5) go into the prompt.
- Answers carry citation markers like **[1]** and show which document they came from
- The library is saved in the browser's `localStorage`

### 3. Multimodal
- **Voice input:** say your topic out loud with the Web Speech API, and the cards are generated
- **Listen mode:** cards are read aloud with **ElevenLabs** text-to-speech, falling back to the browser's built-in voice

### 4. Synthetic data generation
- **Variations:** the same card reworded from different angles
- **Real-world examples:** practical examples of a concept from different fields, plus an auto-generated **Mermaid.js flowchart** that explains it visually

### Also
- Download a deck, or share it
- Dark-themed interface

---

## How it works

```mermaid
flowchart LR
    U[Topic, notes<br/>or voice] --> P[Prompt builder<br/>difficulty rules]
    KB[(Knowledge Library<br/>chunks + embeddings)] -->|top matches| P
    P --> AI[OpenAI<br/>GPT-3.5 Turbo]
    AI --> C[Flashcards]
    C --> TTS[ElevenLabs<br/>or browser voice]
    C --> S[Variations and<br/>examples]
```

| File | What it does |
|---|---|
| `index.html` | Page layout; loads TensorFlow.js, the Universal Sentence Encoder and Mermaid from a CDN |
| `app.js` | Entry point; wires the modules together |
| `main.js` | Card generation, prompts, difficulty rules, variations, examples, download and share |
| `api.js` | Calls to OpenAI and ElevenLabs |
| `knowledgeBase.js` | RAG: chunking, embeddings, cosine similarity search, saving to `localStorage` |
| `speechRecognition.js` | Voice input and the speech fallback |
| `ui.js` | Card display, tabs, modals and notifications |
| `styles.css` | Styling |

---

## Run it locally

You need [Node.js](https://nodejs.org/) 18 or newer, plus your own OpenAI API key.

```bash
git clone https://github.com/narasimhareddyvalam/FlashGenius.git
cd FlashGenius
npm install
cp .env.example .env.local     # then put your keys in .env.local
npm run dev                    # open the link it prints
```

| Variable in `.env.local` | Needed? | Where to get it |
|---|---|---|
| `VITE_OPENAI_API_KEY` | Yes | https://platform.openai.com/api-keys |
| `VITE_ELEVENLABS_API_KEY` | Optional; without it the browser's voice is used | https://elevenlabs.io |
| `VITE_ELEVENLABS_VOICE_ID` | Optional | Defaults to the "Bella" voice |

`.env.local` is ignored by git, so your keys never get pushed.

## Privacy

- The **knowledge library and its embeddings stay in your browser**, with nothing uploaded for the search step
- To generate cards, your **topic and the matching note chunks are sent to OpenAI**. To read cards aloud, the card text is sent to ElevenLabs.
- This is a browser-only demo, so your API key is visible in the browser while it runs. Run it locally, not on a public website.

## Limitations

- The Knowledge Library works with **`.txt` files**. PDF upload is a placeholder and does not read the PDF yet.
- Uses GPT-3.5 Turbo; a newer model would give better cards
- No spaced repetition or progress tracking yet

## Documents

- [Final project report](docs/FlashGenius-Final-Report.pdf): architecture, techniques, results and ethics
- [Testing scripts and expected output](docs/Testing-Scripts-and-Expected-Output.pdf)
- [Original setup guide](docs/Setup-Instructions-original.pdf), written before the switch to `npm run dev`. Use the steps above instead.

## Authors

Narasimha Reddy Valam and Sreeja Pulaparty

## License

MIT
