# Contributing

## Adding a prompt

1. Pick the right file in `prompts/`, or propose a new category if none fits.
2. Follow the existing format exactly:
   - `## N. Title` heading, numbered sequentially
   - One line: `Best for: ...`
   - The prompt in a fenced code block, with every user-specific value as a `[BRACKETED]` placeholder (include sensible defaults inside the brackets, e.g. `[4]` or `[FULL COMMERCIAL GYM]`)
3. End the prompt with an output-format requirement — tell the AI exactly how to structure its answer (tables, day-by-day templates, exact weights). A prompt without this produces generic advice, and generic advice doesn't belong here.
4. Keep it tight. If the prompt is longer than ~250 words, it's probably two prompts.

## The one rule

Only add prompts you've actually run through an AI chatbot at least once. If the output was vague or unusable, fix the prompt first, then submit.

## Adding a sample program

Programs go in `programs/` as clean plain text: day headers, one exercise per line as `Exercise — sets x reps`. No fluff, no motivational paragraphs — it should paste cleanly into a workout tracker.

## Pull requests

Fork, branch, PR with a short note on what you changed and which AI you tested the prompt with. Small, focused PRs get merged fastest.
