# An overview of building Journeys

A **Journey** is a way of crafting together a series of Interactions. **[Interactions](https://github.com/artilectnz/documentation_v2/wiki/Interactions)** can be messages or App cards.

[Illustration of each]

[Interactions](https://github.com/artilectnz/documentation_v2/wiki/Interactions) are **Triggered** to move from one to another. Journeys branch via a **[Pathway](https://github.com/artilectnz/documentation_v2/wiki/Pathways)**. 

**Triggers** specify what causes the transition (i.e. instant, after a delay, user response, when a condition is satisfied, or an external data 'signal')

The **[Pathway](https://github.com/artilectnz/documentation_v2/wiki/Pathways)** routes the Journey to its next Interaction, and specifies the content of the Interaction (the message). 

**Example 1.** A simple, message based Journey. 
So lets build a simple Journey using messages. The experience we want to create is:

"Hello. "

"How is your day?" 
[Good] / [OK] / [Not great]

if response = "Good" or "OK" then

    reply "well done today" or 

if response = "Not great" then 

    reply "Got it. Want to try an exercise?"

<img width="562" alt="image" src="https://user-images.githubusercontent.com/94021439/201396957-bada45a6-c5f7-42b5-b9e5-1c9405fa664e.png">




Here are the key resources:
- Introduction to Journeys
- Content & Assets
- Surveys & PROMs
- Activities
- Measures
- Using Configs to drive the UI
- 1:1 Coaching

