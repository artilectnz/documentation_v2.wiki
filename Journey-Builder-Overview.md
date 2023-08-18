OK - we've set this out to suit your style. If you like to learn by doing, start with our tutorial:

## [Tutorial](https://github.com/artilectnz/documentation_v2/wiki/Journey-Tutorial)

Or, if you prefer the details first, here are the definitions:

## Journey:
- A Journey is a series of interactions with a participant, designed to change and improve behaviour. 

![image](https://github.com/artilectnz/documentation_v2/assets/94021439/be953299-185e-4c06-bbec-14700e0f7581)
 
### Interactions:
Interactions are a label for an experience served to a participant. They contain transitions, and it is transitions which define the experience we want to create for a participant.

### Transitions:

Transitions define:
- Which interaction an experience starts at, and where it goes to next
- The trigger which drives the move from Interaction A to B (eg time passing, or a response, or a signal)
- The experience which is served to the participant

### From--> To
Lets explore how you setup a transition. Firstly, we define its start and end point
![image](https://github.com/artilectnz/documentation_v2/assets/94021439/1703924e-da1e-46ec-9d46-0ea454ae2647)

### Trigger
What Triggers a move to the next Interaction? Options include:
- Instant
- Time passing (i.e. 1 day, 1 minute, 2 weeks)
- Time since the Journey began
- The response from the previous Interaction (i.e. "Yes", "No", etc)
- A signal. Signals can be simple, like "Was this content Read", or "Activity was completed" 

This could be a response i.e. participant replies "Yes", it could simply be time passing i.e. after 10 seconds, it could the results on an answer to a questionnaire i.e. answer to question 3 >=5, it could be from a signal from inside our outside the system. 

These experiences can occur in a number of different channels: in App message, or a card in the App feed, SMS etc.  Interactions can be configured in numerous ways to tailor the experience for the participant. The configuration parameters are:

### Channel
The channel in which the Interaction should be presented to a participant, i.e. in-App feed, App inbox, Web feed, SMS, MS Teams card or similar

### Message Content 
- What message is sent with the interaction. 

### Response(s)
- What responses are offered to that message (so that the message becomes interactive - a conversation)

### Attachment(s)
- 'Attachments' to the interaction, which allow even more interactivity. Attachments include: content, action plans, surveys, questionnaires, PROMs and others.



### Pathway(s)
- What Pathway the Interaction should go down, depending upon conditions set in the trigger

### Timeouts
- We don't want a Journey to stop at one interaction, if the conditions of that interaction are never met. Therefore we can set timeouts, that either prompt the interaction another time, or, after a specified number of retries, causes the interaction to move to the next interaction via the specified pathway. 

These definitions are illustrated in here:

![Journey example:](https://images.ctfassets.net/40leysf4q6zg/5SjcYaSvCBiVniETMUDoZa/644ba22e501af7f94eb597bc8a93df64/ezgif.com-gif-maker__5_.gif)

To build your own Journey, try the [Tutorial](https://github.com/artilectnz/documentation_v2/wiki/Journey-Tutorial).
