<img src="logo.svg" alt="" width="120">

# Thaisaurus

Flashcards and search for 10,000 Thai words, most useful first. About 1,000 show a related Sanskrit word in Devanagari. It also has 123 Kham Mueang (Northern Thai) words with their Central Thai pairs, and a map of Thai consonants against Devanagari.

Open it: https://arviman.github.io/thaisaurus/

## Sign-in

Signing in with Google is optional and keeps your words and settings on every device, using Firebase. `firestore.rules` holds the database rules: each person can reach only their own list.

## Sources and licence

Meanings, pronunciation and Sanskrit links come from [Wiktionary](https://en.wiktionary.org/wiki/Category:Thai_lemmas) contributors, via [kaikki.org](https://kaikki.org/dictionary/Thai/), shortened and partly rewritten. Word order uses [FrequencyWords](https://github.com/hermitdave/FrequencyWords) and the corpora in [PyThaiNLP](https://github.com/PyThaiNLP/pythainlp).

Example sentences for the first 1,000 words (`examples.csv`) come from [Tatoeba](https://tatoeba.org) contributors ([CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/); `source` is the sentence number) and Wiktionary (`W:` and the entry), some with the English tidied. Those marked `C` were written by AI and haven't been checked by a Thai speaker.

Kham Mueang words come from Wiktionary and Wikipedia's [Northern Thai language](https://en.wikipedia.org/wiki/Northern_Thai_language) article, with a few phrases and the Central Thai pairs added by hand.

The word lists are shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
