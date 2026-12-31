# Come By

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Play it: https://ayamazohor-ux.github.io/come-by/

A herding game played with word meanings. Whistle one word, and every animal on the field walks toward the pen or away from it, depending on how close its word is to yours. Bring in the sheep, keep out the goats, and do it in six whistles.

## How the embeddings make the rules

The game embeds your word and the eight words on the field with `openai/text-embedding-3-small`, then takes the cosine similarity between yours and each of the others. An animal moves by how far its similarity sits above or below the field's average, measured in standard deviations. A word that fits every animal equally moves nobody very far.

Players sign in with `<polli-connect>` and pay from their own balance.

## Run it

There is no build step. Serve the folder with `python3 -m http.server 8000` and open it.

Made for [Pollinations quest #23936](https://github.com/pollinations/pollinations/issues/23936).
