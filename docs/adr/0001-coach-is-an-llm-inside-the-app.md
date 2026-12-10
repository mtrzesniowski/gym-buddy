# The Coach is an LLM inside the app, and the Plan is its only contract with training

The interview, Posture Assessment, plan writing and plan revision are done by an LLM with vision that the app calls itself. They are not done in a conversation outside the app or by a rule engine. Models from Anthropic, OpenAI and Google are all candidates. The model for each Coach task is chosen by evaluating them on the same inputs, and the Coach reaches them only through a provider-agnostic layer. Personalising a Plan from free-form interview answers and posture photos needs a language and vision model, and revising the Plan from logged Sessions should not require carrying files back and forth by hand. The training side (Sessions, rest timer, logging, Adherence) depends only on the format of the Plan, never on how the Coach produced it. So the Coach can be re-prompted or replaced without touching training, and training keeps working offline.

## Considered Options

- **A conversation with Claude outside the app that produces a plan file to import.** This is the fastest option and has no API cost, but every revision becomes a manual export-and-import round trip.
- **A rule engine.** It can drive load progression but cannot read photos or free-text interview answers.

## Consequences

The LLM API key must not ship inside the app, so there is a server component that the Coach's calls go through.
