OK - we've set this out to suit your style. If you like to learn by doing, start with our tutorial:

## [Tutorial](https://github.com/artilectnz/documentation_v2/wiki/Journey-Tutorial)

Or, if you prefer the details first, here are the definitions:

## Journey:
- A Journey is a series of **Interactions** with a participant, connected by **Transitions**, which **Trigger** the delivery of **Interventions**.  

![image](https://github.com/artilectnz/documentation_v2/assets/94021439/be953299-185e-4c06-bbec-14700e0f7581)
 
### Interactions:
Interactions are a label for an experience served to a participant. They contain transitions, and it is transitions which define the experience we want to create for a participant.

**Transitions** define:
- Which interaction an experience starts at, and where it goes to next
- The trigger which drives the move from Interaction A to B (eg time passing, or a response, or a signal)
- The experience which is served to the participant

**From--> To**
Lets explore how you setup a transition. Firstly, we define its start and end point
![image](https://github.com/artilectnz/documentation_v2/assets/94021439/1703924e-da1e-46ec-9d46-0ea454ae2647)

**Trigger**
What Triggers a move to the next Interaction? Options include:
- Instant
- Time passing (i.e. 1 day, 1 minute, 2 weeks)
- Time since the Journey began
- The response from the previous Interaction (i.e. "Good", "OK", "Not great" etc.)
- A signal. Signals can be simple, like "Was this content Read", or "Activity was completed" 

This illustrates a response based trigger, where we would set up a transition for each response
![image](https://github.com/artilectnz/documentation_v2/assets/94021439/cd9f1b25-be6d-433e-aacd-b73c46e6cd71)

This could be a response i.e. participant replies "Yes", it could simply be time passing i.e. after 10 seconds, it could the results on an answer to a questionnaire i.e. answer to question 3 >=5, it could be from a signal from inside our outside the system. 

These experiences can occur in a number of different channels: in App message, or a card in the App feed, SMS etc.  Interactions can be configured in numerous ways to tailor the experience for the participant. The configuration parameters are:

##Intervention

The intervention is how we specify the experience the participant receives. There a numerous was in which we can define the experience, including:
- what is presented to the participant: Content / Activity / Survey or PROM or Journey
- how it is presented: as a card in the App feed, as a message (either in App feed, or in App inbox), SMS, email
- who receives it, the participant, or the coach

![image](https://github.com/artilectnz/documentation_v2/assets/94021439/29d61ca1-7700-4e09-a756-a57c95d8b99b)


### Timeouts
- We don't want a Journey to stop at one interaction, if the conditions of that interaction are never met. Therefore we can set timeouts, that either prompt the interaction another time, or, after a specified number of retries, causes the interaction to move to the next interaction via the specified pathway. 

These definitions are illustrated in here:

![Journey example:](https://images.ctfassets.net/40leysf4q6zg/5SjcYaSvCBiVniETMUDoZa/644ba22e501af7f94eb597bc8a93df64/ezgif.com-gif-maker__5_.gif)

To build your own Journey, try the [Tutorial](https://github.com/artilectnz/documentation_v2/wiki/Journey-Tutorial).
