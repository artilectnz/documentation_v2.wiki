Designing well structured Journeys. There are a number of repeatable patterns that you can use to make your Journeys more effective.

### 1. Linear Journeys.
Common use case: You have a series of Cards or Messages that you want to send to your participants one after another

Linear Journeys are the most common form of Journeys that you will be looking to build. It is recommended to start with Journeys similar to this when you are learning the system.

For example if I have my "Week One Journey" and I want it to send a Message for day 1, 3, 5 and 7

- START
- Send Day 1 Message
- Wait 48 hours
- Send Day 3 Message
- Wait 48 hours
- Send Day 5 Message
- Wait 48 hours
- Send Day 7 Message
- END

Lets see what that looks like in the Journey Builder:

<Screenshot>

### 2. Branching.
***
Common use case: You want the participant to make a choice between multiple paths in a Journey

For example you would like to offer a Participant a choice between two different paths `Path A` and `Path B`
In order for the Participant to go down one path or another we need to get feedback from the Participant, this can be done many different ways, for example:

> Messaging

This is the easiest way to do branching and requires the least setup. You can send a Message to a Participant with Response Options and branch off that, for example the following message "Would you rather receive Path A or Path B" with two Response Options `Path A` and `Path B`

> Activities

We can ask questions by setting up a Categorical Activity such as "Would you rather receive Path A or Path B" with two categorical options `Path A` and `Path B`
This is then processed via a ACTIVITY_REPORTED Signal such as `code == "ACTIVITY_REPORTED" && identifier == "1" && values.PATH_A_OR_B == "Path A"`

> Content

A common use case for using content to branch a Journey is assessing if the Participant has read the content or not within a specific timeframe. This can be done by adding one Transition to `Path A` that uses a signal such as code == `"CONTENT_READ" && identifier == "1"` and then another Time based Transition to `Path B` set to one day.

Therefore if the content is read within one day of it being sent the Participant will be sent down `Path A`, but if they do not read the content within one day they will be sent down `Path B`

### 3. Subjourneys.
***
Common use case: You want to split a Journey into multiple smaller parts 

In order to compartmentalise different parts of a Journey it is good practice to create multiple smaller Journeys rather than one large one.
But doing this means that you need to be able to start one Journey from another Journey.
We can do this via attaching one Journey onto a Transition.

### 4. Loops.
***
Common use case: You want a Participant to keep repeating the same action

You can achieve this by creating a circular pattern of Interactions and Transitions. 
For example you if you want to send a user Content once per month:

- START
- Send Content
- Wait one month
- Send Content
- etc.

As you can see you only need two Interactions to manage this, a START Interaction and another Interaction with a transition that waits one month then sends the content and returns the Participant to the start of the Journey

Another example is intervening based on the answer to a recurring activity

- START
- Send Recurring Activity
- Wait Until the Participant responds to the activity
- If the response is a specific value, send content
- Wait Until the Participant responds to the activity
- etc.

Here you can see the Journey never ends as you always return to the waiting state

### 5. Advanced Loops - Responding to activities.
***
Common use case: You want to do different actions based on a Participants response to an Card


