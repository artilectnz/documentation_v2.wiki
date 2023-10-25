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

The scores syntax is demonstrated following using the WHO5 survey instrument. In this situation, the intervention varies depending upon the score from the WHO5 questionnaire. 

![image](https://github.com/artilectnz/documentation_v2/assets/94021439/85ca24d1-857a-4c69-b7d4-e3bb93cf84cb)

As seen in the illustration, the synxtax is:

code == "ACTIVITY_REPORTED" && identifier == "164" && scores < 50

where identifier is the card ID is 164 (see the URL below to determine card ID)

![image](https://github.com/artilectnz/documentation_v2/assets/94021439/b7c3a777-236d-4d01-a248-28edd599943f)


