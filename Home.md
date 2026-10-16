**🇬🇧 English** | [🇷🇺 Русский](Home-RU)

# Plan: two-phase quiz

The quiz starts only from the "Start quiz" button on `/quiz`. Stats tiles do not start the quiz and have no tooltips. The "Cards with errors" tile works as a filter for the card list on `/cards` (see "Stats tiles").

## Batch selection rules

Batch size is `batchSize` (a field on `/quiz`, default 10, no more than the number of cards); the threshold is `correctAnswersToLearn` (default 3).

- **Phase 1.** While there are cards with `timesShown == 0` or without the `timesShown` key, only those go into the batch, in storage order. No sorting is needed.
- **Phase 2.** When there are none left, the batch takes cards that meet all of these conditions at once:
  - `timesShown > 0`;
  - `timesCorrect < threshold`;
  - `timesShown !== timesCorrect`.

  Order within the batch is random.

- **Answered correctly the first time.** The `timesShown !== timesCorrect` condition excludes such cards from phase 2: they have `timesShown === timesCorrect` (for example, 1 and 1). After the first mistake `timesCorrect` is reset to zero but `timesShown` is not, so the difference persists forever. These cards are considered learned.
- **Learned cards.** If `timesCorrect >= threshold` or `timesShown === timesCorrect`, the card does not go into the batch and its fields do not change.
- **Updating on answer.** `timesShown + 1` always, `lastSelectedOptionId` = the selected option. Correct answer: `timesCorrect + 1`. Mistake: `timesCorrect = 0`.
- **Empty batch.** If there are cards, the notification "All cards are learned." ("Все карточки выучены.") is shown; if there are no cards — "No cards to build a batch." ("Нет карточек для формирования батча.") (the "Start quiz" button is disabled when there are no cards).
- **Answer options** are shuffled on every quiz start, identically for the English and Russian versions of the card.

## The `lastAttemptCorrect` field is removed

The field is derived from `timesShown` and `timesCorrect`, so it is not stored:

| Before                         | After                                  |
| ------------------------------ | -------------------------------------- |
| `lastAttemptCorrect === null`  | `timesShown === 0`                     |
| `lastAttemptCorrect === false` | `timesShown > 0 && timesCorrect === 0` |
| `lastAttemptCorrect === true`  | `timesCorrect >= 1`                    |

The conditions are gathered in the helper `getCardStatus(card, threshold)` in `src/cards.js`, which returns a status. Checks run in this order:

1. `new`: `timesShown` is 0 or missing.
2. `learned`: `timesShown === timesCorrect` (correct the first time) or `timesCorrect >= threshold`.
3. `problem`: `timesCorrect === 0`.
4. `learning`: everything else (`timesCorrect` from 1 to threshold − 1 after a mistake).

Phase 1 takes status `new`, phase 2 takes `problem` and `learning`. Stats, filter, batch selection, card badges and phase detection all use this helper. Sorting of the list on `/cards` works directly on `stats` (see the last section). The helper has a short comment that `timesShown === timesCorrect` means "never made a mistake".

The status is not stored: it is only a function result computed from `timesShown`, `timesCorrect` and the threshold. No new keys are added to JSON, localStorage or export. A card's `stats` has three keys: `timesShown`, `timesCorrect`, `lastSelectedOptionId`. The old keys `timesWrong` and `lastAttemptCorrect` are ignored when loading from localStorage and on import.

## Stats tiles (stats-grid)

The set of tiles depends on the phase. Phase 1 — there is at least one card with status `new`. Phase 2 — there are no such cards.

| Tile             | Phase 1 | Phase 2 | How it is computed                                                                                        | Click  |
| ---------------- | ------- | ------- | --------------------------------------------------------------------------------------------------------- | ------ |
| Shown            | yes     | no      | cards with `timesShown > 0` out of total, with percentage                                                 | no     |
| Learned          | no      | yes     | status `learned`, out of total, with percentage                                                           | no     |
| Cards with errors | yes    | yes     | `timesShown > 0`, `timesCorrect < threshold`, `timesShown !== timesCorrect` (statuses `problem` and `learning`) | filter |

Notes:

- "Learned" includes cards answered correctly the first time, otherwise 100% would be unreachable.
- The filter tile is clicked as a toggle (`aria-pressed`): a click enables the `errors` filter and highlights the tile, a second click disables it. There is no "Show all cards" button.
- The "Cards with errors" tile exists in both phases, so the filter is not reset when the phase changes. The filter is reset on import, stats reset, deleting all cards and loading sample cards.
- If there are no cards at all, percentages are not computed (no division by 0); the tile shows `0 / 0`.

Where it is used:

- `src/cards.js`: `normalizeCards`, `getCardStatus`, `calculateOverallStats`, `filterCards`, `sortCardsForDisplay`, `buildQuizBatch`.
- `src/app/AppContext.jsx`: `startQuiz`, `answerQuiz`, `resetStats`.
- `src/components/cards/Stats.jsx`, `src/components/cards/CardView.jsx`, `src/pages/CardsPage.jsx`, `src/pages/QuizPage.jsx`.
- `public/sample.json`: no `lastAttemptCorrect` key, every card has `stats` with three keys.

## Steps

1. **Data model.** File `src/cards.js`. `normalizeCards` uses `timesCorrect` instead of `timesWrong`; `lastAttemptCorrect` is removed. Both old keys are ignored on import. There is a helper `getCardStatus`, constants `CORRECT_TO_LEARN_STORAGE_KEY`, `DEFAULT_CORRECT_TO_LEARN = 3` and the function `normalizeCorrectToLearn` (integer ≥ 1, otherwise the default).
2. **Batch and filter logic.** `buildQuizBatch` follows the rules above. `filterCards` supports a single filter `errors` (statuses `problem` and `learning`); any other value (`all`) returns all cards. `calculateOverallStats` is computed via `getCardStatus` and returns `totalCount`, `shownCount`, `shownPercent`, `studiedCount`, `studiedPercent`, `cardsWithErrorsCount` and the phase 1 flag `isInitialPhase`.
3. **Context.** File `src/app/AppContext.jsx`.
   - Global state `correctAnswersToLearn` and `changeCorrectAnswersToLearn` in the app context. The user changes the value on `/settings`; it is saved to localStorage and available on all routes.
   - `startQuiz` takes no mode and always uses `buildQuizBatch`. The quiz state additionally records `isReviewPhase` (phase 2 at start time).
   - `answerQuiz` and `resetStats` follow the rules above. `resetStats` resets `timesShown`, `timesCorrect`, `lastSelectedOptionId`.
4. **Settings.** File `src/pages/SettingsPage.jsx`. A numeric field "Correct answers required to learn a card" (RU: «Верных ответов для запоминания карточки») with a minimum of 1. The same page sets the start page (`/cards`, `/quiz`, `/about`, default `/about`) and the interface language.
5. **Stats and quiz start.**
   - `Stats.jsx`: tiles per the "Stats tiles" table. No quiz start on click (`onStudy`, tooltips). The filter tile is a toggle with the active one highlighted. "Shown" and "Learned" are non-clickable blocks.
   - `CardsPage.jsx`: no `onStudy` and no navigation to `/quiz` with `quizMode`. The filter is kept in local page state, not in context. No "Show all cards" button, no `errorCardCount` counter and no `visible` prop on `Stats`.
   - `AppContext.jsx`: no `filter` and `setFilter` in context.
   - `QuizPage.jsx`: no handling of `location.state.quizMode` and no `handledLaunchRef`. On entering the page the quiz is reset via `setQuiz(null)`. After answering the last card of the batch, "Next card" ends the quiz and navigates to `/cards`.
   - `src/i18n/index.js`: no keys `startProblems`, `startErrors`, `problemsTooltip`, `mistakesTooltip`, `showErrors`, `showAll`. Tile labels: `stats.shown` ("Показано" / "Shown"), `stats.studied` ("Изучено" / "Learned"), `stats.cardsWithErrors` ("Карточек с ошибками" / "Cards with errors").
6. **"Start quiz" button tooltip.** Texts are stored in `src/i18n/index.js` in Russian and English. The key is chosen by phase; both receive the `{count}` parameter with the threshold:
   - phase 1, `quiz.startTooltipUnseen`: RU «Начнётся с ещё не показанных карточек.», EN "Starts with unseen cards.";
   - phase 2, `quiz.startTooltipReview`: RU «Повтор ошибок до {count} верных ответов подряд.», EN "Repeats missed cards until {count} correct in a row."
   - In `QuizPage.jsx`: `t(hasUnseenCards ? "quiz.startTooltipUnseen" : "quiz.startTooltipReview", { count: correctAnswersToLearn })`.
7. **Rest of the UI.**
   - `CardView.jsx`: the "Errors: N" badge is replaced by "Correct in a row: N / threshold"; for cards with status `learned` it shows "Learned" instead. Next to it is the "Shown: N" badge.
   - `CardView.jsx`: on `/cards` the correct option is always highlighted green. If the last selected option (`lastSelectedOptionId`) is wrong, only it is highlighted red. If the last answer was correct or there was no answer yet (`lastSelectedOptionId === null`), there is no red highlight. There is no `lastAttemptCorrect === false` condition.
   - `QuizPage.jsx`: in phase 2 the quiz card footer shows "Correct in a row: N / threshold" (or "Learned") and "Shown: N". After an answer the values animate: an increase with a green flash, a streak reset with a red one.
8. **Data.** File `public/sample.json` (10 cards). Every card has `stats` = `{ "timesShown": 0, "timesCorrect": 0, "lastSelectedOptionId": null }`, with no `timesWrong` or `lastAttemptCorrect` keys. In the production build these cards are loaded automatically on first launch if localStorage has no cards; in local development they are not.

## Verification

1. Run `npm run lint` and `npm run build`.
2. Tiles are shown per phase. Phase 1: "Shown" and "Cards with errors". Phase 2: "Learned" and "Cards with errors".
   - Clicking the filter tile shows only its cards; a second click resets the filter. There is no "Show all cards" button.
   - The "Shown" and "Learned" tiles are not clickable. Tiles have no tooltips.
3. Navigating to `/quiz` does not start the quiz automatically.
4. With 5 cards and `batchSize = 2`: phase 1 gives batches of 2, 2, 1. Then phase 2 begins.
   - A card answered correctly the first time (`timesShown = timesCorrect = 1`) does not enter phase 2 and counts toward "Learned".
   - A card after a mistake goes (1,0) → (2,1) → (3,2) → (4,3) and then drops out of quizzes.
5. A mistake resets `timesCorrect` to zero. A card with `timesCorrect = 3` no longer appears.
   - On `/cards` the correct option is always highlighted green; if the last selected option is wrong, it is highlighted red.
   - No mentions of `lastAttemptCorrect` remain in the code (project-wide search).
6. Changing the threshold in `/settings` changes the behavior.
7. The button tooltip shows the text for the current phase; in phase 2 — with the current threshold.

## Assumptions

- The state of an unfinished quiz is kept in memory only.
- The localStorage key is `weak-cards-quiz.correct-answers-to-learn`.
- Statuses `new`, `learned`, `problem`, `learning` are not stored in data, only computed by the `getCardStatus` helper.

## Card display order on the `/cards` route

- At the top — cards whose last selected option is wrong: `lastSelectedOptionId != null && lastSelectedOptionId !== correctOptionId`. Sort this group by `timesShown` descending.
- In the middle — all other cards except the bottom group. Sort by `timesShown` descending. This includes, in particular, unshown cards and cards learned after mistakes (`timesCorrect >= threshold` but `timesShown !== timesCorrect`).
- At the bottom — cards that were shown (`timesShown > 0`) and never answered wrong: `timesShown === timesCorrect`. Sort by `timesShown` descending.

Comparison uses `lastSelectedOptionId` and `correctOptionId`; `lastAttemptCorrect` is not used in display order. Cards with `lastSelectedOptionId === null` do not enter the top group. The group order is fixed: first wrong last answer, then the rest, then never-wrong. Sorting is applied after the filter.
