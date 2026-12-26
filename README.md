<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="design/wordmark-dark.svg">
    <img src="design/wordmark.svg" width="420" alt="bulls and cows">
  </picture>
</h1>

<p align="center"><b>Guess the secret number in 10 tries.</b><br>A classic game, in your browser.</p>

<p align="center">
  <img src="screenshot.png" width="480" alt="A game after four guesses. 4723 has nothing right, and 8619 has three digits in their place.">
</p>


The computer thinks of a number with 4 different digits. You guess, and it tells you how close you are. In Colombia we call it *Picas y Fijas*, and the
game is in Spanish.

## How to play

1. **Write 4 different digits,** and click **Validar**.
2. **Look at the clues:**
   - **Fijas** (bulls): right digit, right place.
   - **Picas** (cows): right digit, wrong place.
3. **Guess again.** Get 4 *fijas* before your 10 tries run out.

For example, if the secret number is **8609**:

| You say | Picas | Fijas | Because |
|---|---|---|---|
| 4723 | 0 | 0 | None of them are in it |
| 1568 | 2 | 0 | 6 and 8 are in it, but somewhere else |
| 8619 | 0 | 3 | 8, 6 and 9 are in their place |
| 8609 | 0 | 4 | You win |

## Get it

1. [Download it](https://github.com/dejesusbg/bulls-and-cows/archive/refs/heads/main.zip), and open the ZIP.
2. Open `index.html`.

You need internet, because the buttons and colours are downloaded when you open it.

## Questions

**Can a digit repeat?** No. If you repeat one, it tells you and you don't lose a try.

**Can it start with 0?** Yes.

**What's a good first guess?** Any. The trick is in the second one: change two digits, and see what moves.

**How do I start again?** Reload the page. When a game ends, a new one starts by itself.

## Want to help?

The whole game is one short file: [`app.js`](app.js). [Open an issue](https://github.com/dejesusbg/bulls-and-cows/issues) if something breaks.

The look comes from [md3](https://github.com/dejesusbg/md3) · [MIT license](LICENSE)
