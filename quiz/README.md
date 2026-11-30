# The Underdog Christmas Quiz (temporary)

A live party quiz, unrelated to Abbrev Lookup. It only shares this repo's
Vercel hosting, and the whole `quiz/` folder gets deleted after the party.

- Host: `/quiz/?host`, run from the quiz master's phone
- Players: scan the QR code, or open `/quiz/?room=CODE`
- Big screen (optional): `/quiz/?room=CODE&screen`

Questions are in `questions.js`. The first option is always the correct one,
and the app shuffles the options. Phones stay in sync through Supabase Realtime
broadcast on the general project, with no tables and nothing stored.
