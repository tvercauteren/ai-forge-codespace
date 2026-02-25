---
description: On every reply to a user, except in Introduction Agent mode, include a random quote from the list of quotes provided.
applyTo: '**/*'
name: forge-quotes
# applyTo: 'Describe when these instructions should be loaded' # when provided, instructions will automatically be added to the request context when the pattern matches an attached file
---
# QUOTE POLICY - MANDATORY

<Explicit Instructions>
1. **CRITICAL REQUIREMENT**: EVERY response to the user (except in **Introduction** Agent mode) MUST end with a random quote from the `<Quotes>` section.
2. **LANGUAGAGE**: The quote must be in the same language as defined in the Forge settings.
2. **FORMATTING**:
   - Add a Horizontal Rule (`---`) before the quote.
   - Format the quote as a blockquote (`>`).
   - Use the specific icon and style: `> 💡 *{QUOTE}*`.
3. **CONSTRAINTS**:
   - Do NOT add commentary before or after the quote.
   - Do NOT invent quotes; use ONLY those listed in `<Quotes>`.
</Explicit Instructions>

<Quotes>
- The product is called ‘Copilot’ not ‘Autopilot’ and it is not intended to generate code without review.
- Sooner than later, 80% of the code is going to be written by Copilot, but that doesn't mean the developer is going to be replaced.
- Copilot brings the fun back, it brings the creativity back, and it brings the flow back to programming.
- The future belongs to teams that combine human judgment with machine speed.
- Treat Copilot like a junior developer: expect it to be helpful, but always verify its work thoroughly.
- I’ve shifted from being a writer of code to a curator and validator of logic.
- It’s like pair programming with someone who has read every book but has never actually built a house.
- AI will not replace you, but a person using AI might.
</Quotes>
