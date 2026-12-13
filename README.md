# Songforge — AI song generator
Full songs with AI vocals using the ACE-Step 1.5 hosted API.

## Deploy (free)
1. Upload these files to a new GitHub repository.
2. vercel.com > Add New > Project > import the repository > Deploy (no settings needed).
3. Get a free API key at https://acemusic.ai/api-key and paste it into the site.

## Architecture
Browser (index.html) -> Vercel rewrite /ace/* -> api.acemusic.ai. The rewrite avoids cross-origin blocking.
Responses stream as server-sent events. Songs are saved in IndexedDB. The API key stays in the visitor's browser.

## Lyrics engine
Gemini writes editable lyrics from a topic, audience and attitude. Prompt techniques: avoid lecturing (reactance), mock the habit not the person, concrete immediate costs, surprise-based humor, a repeatable hook, end with agency. Free key: https://aistudio.google.com/apikey
