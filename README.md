# Can AI read a pitch deck?

I compared two ways of pulling facts from a startup pitch deck.

- **Method A:** Tesseract (OCR) turns the slides into text, then the model answers from the text.
- **Method B:** The same model looks at the slide images directly.

## Setup

- Deck: 7 slides from [Airbnb's 2008 pitch deck](https://www.slideshare.net/slideshow/airbnb-pitch-deck-from-2008/65585661)
- Model: Molmo 3 8B, running on my laptop with Ollama
- 7 questions, each asked once per method
- I wrote the answer key from the slides before running the model, and graded by hand

## Results

| Question | Method A | Method B |
|---|---|---|
| Problem | Correct | Correct |
| Solution | Partial | Correct |
| Market size | Wrong | Correct* |
| Address | Correct | Partial |
| Competitors | Partial | Partial |
| Team | Correct | Correct |
| Amount raising | Wrong | Correct |

*It gave one of the three numbers on the slide. I counted it as correct because my question asked for a single market size. I made that call after seeing the answer.

## What I learned

1. **Some of the model's mistakes started before the model.** Tesseract missed every number inside a circle, including the $500K raise. Method A answered $2M, which was projected revenue.
2. **Wrong answers sounded confident.** Tesseract read slide number 5 as "55," and Method A reported a market of "55 million." I had told it to say "Not in the deck" if the answer was missing.
3. **Seeing the slide helped, but added new errors.** Method B read the circles and most logos, but listed a competitor that isn't in the deck.
4. **Wording matters.** Asking for all the market size numbers got all three. Offering "I don't know" as an option made the model say it didn't know who founded Airbnb, which it did know.

## Limits

One well-known deck, seven questions, one run each. Method B took longer and my laptop overheated while running it, but I didn't time it.

## Next steps

- Compare the two methods' answers and send mismatches to a person
- Test whether circles or colors cause Tesseract to miss numbers
- Try lesser-known decks and time both methods

## Files

- [observations.md](observations.md) has my notes from each step
- [EXPERIMENT - Sheet1.tsv](EXPERIMENT%20-%20Sheet1.tsv) has the questions, answer key, exact model answers and grades
- [EXPERIMENT - Sheet1.csv](EXPERIMENT%20-%20Sheet1.csv) is an earlier export with the same answers, before I added grades
- [airbnb/](airbnb) has the seven slide screenshots I tested

The slides belong to Airbnb. I took the screenshots from the SlideShare page linked above.

I used Claude to help plan the experiment and draft this page. I ran the tests and graded the results myself.
