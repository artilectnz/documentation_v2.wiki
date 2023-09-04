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

the flow for this Journey might typically look like:





Just for the clarification, it is not expected to trigger the subjourney on PARTICIPANT_CREATED event since it was mostly created from the portal or external party without the user's consent. so it does not guarantee that the user has been fully registered and ready to use the app at this stage.

so you may need to add a new interaction for waiting for the PARTICIPANT_COSENTED event to trigger the subjourney

I will make sure this works as expected because I haven't fully tested it yet and let you know

Hamish Franklin, 54 min

OK - will do. Does PARTICIPANT_CONSENTED have to come after the PARTICIPANT_SIGNED_UP - or should we just be listening for the CONSENTED signal?  Maybe if you illustrate, I can follow. Thanks Andy

Andy Yoo, 52 min

PARTICIPANT_SIGNED_UP event can be considered to include the PARTICIPANT_CONSENTED implicitly because the user has signed up and not able to do so without consenting the t &c

and PARTICIPANT_CREATED should be followed by PARTICIPANT_COSENTED (optionally)

Andy Yoo, 49 min
, Edited
the general workflow can be 1. a coach set up a new user from the portal 2. PARTICIPANT_CREATED event is issued and send the Welcome email or SMS with the links to the user.3. a user receives the email or sms and click the link to download the app and completes the registration by consenting the t & c 4. PARTICIPANT_CONSENTED event is fired and triggers the follow-up process.

Andy Yoo, 46 min

This is the ideal workflow in general but still totally up to the client's requirements.
