# Copilot instructions

- The project is a standalone `index.html`; markup, CSS, quiz data, and JavaScript live together, with no framework or external dependencies.
- There is no configured build, test, or lint command. Open `index.html` directly in a browser to preview changes.
- Keep the quiz self-contained in this file; it must work without a server or network access.
- The `questions` array is the source of truth for question text, answer choices, correct-answer indexes, and learning facts.
- `renderQuestion()` displays the current item; `selectAnswer()` locks choices, updates score/progress, and presents feedback; `advance()` moves forward; `showResults()` selects the result reaction and summary.
- When changing quiz length, keep progress bounds and result counts derived from `questions.length`.
- Use native buttons for actions and preserve the existing focus management, live feedback, and progress-bar accessibility.
- Theme colors are CSS custom properties in `:root`, with dark-mode overrides under `prefers-color-scheme: dark`; honor `prefers-reduced-motion` for animations.
