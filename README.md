# AI dialogue for game characters (NPCs): group project

MSc AI for Software Development, AI Solutions module, University of Dundee (2026). A five person group project.

We asked one question: how can AI create NPC dialogue from story context and task level? Each of us built or researched a different part, all in one shared Google Colab notebook. This repository holds that shared notebook and the group logbook, which records who did what.

## My part: the "People of Skyrim" prototype

My section starts at the notebook cell headed "Adding in my code prototype - Scott".

- Loaded the People of Skyrim dataset from Kaggle (1,009 characters with name, race, gender, class and home city) and cleaned it with pandas.
- Wrote a prompt template that turns a character's details, a story context and the player's task level into instructions for a language model.
- Started with a small GPT-2 baseline, tried the Hugging Face Inference API, then moved to the Google Gemini API.
- Used a chat session so the character keeps the conversation going over more than one turn.

Example from the notebook: a miner in Dawnstar is asked where the nearest inn is, then whether it is safe there at night, and answers both in character.

## The rest of the notebook (my teammates' work)

- A Bastila Shan dialogue system (Star Wars: Knights of the Old Republic) that goes from rule based matching, to a local model with Ollama, to DialoGPT.
- A Fallout prototype with voice: speech recognition, text to speech (gTTS) and sentence-transformers for semantic matching.
- Exploratory testing of pre-trained dialogue models with GPT-2.
- Research on the ethics of AI generated dialogue (in the logbook).

## Project structure

- `AIsolutionsCode.ipynb`: the shared notebook with every member's section
- `CS51010 Group 9 - Logbook.pdf`: the group logbook
- `README.md`

## Running it

Open `AIsolutionsCode.ipynb` in Google Colab or Jupyter. The notebook contains no API keys. To run my section, put your own Hugging Face token and Gemini API key where the placeholders are. The Kaggle download needs your own `kaggle.json`. The voice features in the Fallout prototype need microphone access.

## What I learned

- The dataset had character details but no dialogue, so I used it as context for the prompt and not as training data.
- Tightening the rules in the system prompt helped to keep a character in role.
- The Hugging Face Inference API kept failing for me, which is why I moved to the Gemini API.
- API keys belong in environment variables or Colab secrets, never in a shared notebook.
