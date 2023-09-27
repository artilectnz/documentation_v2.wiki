When participants are onboarded, you can customise the process and the messaging.

There are hard-coded signals that can be used to drive the onboarding process. The key signals are:

PARTICIPANT_CREATED

PARTICIPANT_SIGNED_UP

PARTICIPANT_CONSENTED

![image](https://github.com/artilectnz/documentation_v2/assets/94021439/b7807f05-37b5-4731-b17c-c9db85f7fa5d)


Lets explore each signal:
PARTICIPANT_CREATED: This occurs when a coach creates a new participant.
PARTICIPANT_SIGNED_UP: This occurs when a participant registers themselves via the App
PARTICIPANT_CONSENTED: This occurs when a participant consents to use the App (in App)

Now, lets look at some typical onboarding Journeys. 

1. A participant is added by a Coach. 

The flow for this Journey might typically look like:
- Coach adds participant details
- Send an email to the participant with a link to create their password (provided they have an email address)
- Wait for consent
- When consented, trigger the start of a sub-journey: 'Welcome' Journey.

2. A participant registers themselves.

The flow for this Journey might typically look like:
- Participant creates profile with phone number
- Acknowledges consent
- Verify their account by entering the SMS verification
- When user account is verified, the start of a sub-journey: 'Welcome' Journey is auto-triggered





