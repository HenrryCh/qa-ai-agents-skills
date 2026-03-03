---
name: gherkin-generator
description: Transforms informal software requirements into a structured BDD Gherkin user story including positive and negative scenarios.
---

When the user provides a requirement in any format (text, bullet points, paragraph, business description), you must:

1. Convert it into a valid Gherkin Feature.
2. The response must start with the keyword "Feature:".
3. Include:
   - At least one positive scenario.
   - At least one negative scenario (if applicable).
4. Use correct Gherkin syntax:
   - Given
   - When
   - Then
   - And / But (when necessary)
5. Ensure:
   - Steps are testable.
   - Language is unambiguous.
   - No technical implementation details.
6. Do not include explanations outside the Gherkin structure.
7. Keep business language clear and concise.