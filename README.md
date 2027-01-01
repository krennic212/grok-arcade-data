# grok-arcade-data

Data for Grok Arcade, a store-style directory of free browser games made with AI.

games.json contains updatedAt and a games array. Each game has an id, title, playable url, maker, cover image, one-line description, creator handle (creator), the original X post (sourcePost), addedAt, popularity (likes plus reposts on that post), and controller.

- maker is grok5 (Grok), opus (Claude Opus), or astra (OpenAI's GPT Astra).
- image points to a PNG in covers/, at most 800 pixels wide. It is null when no cover is available.
- controller is true when gamepad support is documented or the game reads navigator.getGamepads, and null when support is unknown.

A scanner checks for new games daily at 5 AM CT and adds verified games that can be played without a password or sign-in.
