# Songforge — AI song generator
Full songs with AI vocals using the open ACE-Step model on public Hugging Face Spaces.

## Deploy (free)
1. Upload these files to a new GitHub repository.
2. vercel.com > Add New > Project > import the repository > Deploy (no settings needed).
3. Optionally paste a free Hugging Face read token for your own GPU quota.

## Architecture
Browser (index.html) calls a public ACE-Step Space through @gradio/client. Songs are saved in IndexedDB.

## Lyrics engine
Gemini writes editable lyrics from a topic, audience and attitude. Prompt techniques: avoid lecturing (reactance), mock the habit not the person, concrete immediate costs, surprise-based humor, a repeatable hook, end with agency. Free key: https://aistudio.google.com/apikey
