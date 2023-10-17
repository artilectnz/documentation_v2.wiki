Signals allow you to build more complex and adaptive Journeys.

Lets explore some of the signal types you might want to use:
1. READ: when a participant reads a card, this can be used as a signal to trigger the next card to be presented. This is great for progressive content cards:
2. SCORES: when a participant answers a PROMs instrument or survey, the overall score or answers can be interpreted to drive a tailored interaction
3. ACTIVITY: when a participant completes an activity, the response can be interpreted and create feedback.

In each case, there is a specific syntax to be used. Lets start simple, and work our way from there.

1. READ use case.

In the case of patient education, or learning material, it often makes sense to allow people to work through content at their own pace. A good way of accomplishing this is by presenting content after people have read the previous 'module'.

The syntax for interpreting whether content has been read is:

CODE == "CONTENT_READ" && IDENTIFIER == "30"    [All CODES and keywords should always be in UPPPER CASE]

The identifier is the Unique ID of the card (the card which, when read, triggers the next intervention), i.e. the card shown in the intervention immediately prior.  

2. SCORES use case.
