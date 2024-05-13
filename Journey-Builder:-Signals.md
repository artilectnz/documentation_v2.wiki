Signals allow you to build more complex and adaptive Journeys.

Lets explore some of the signal types you might want to use:
1. **READ**: when a participant reads a card, this can be used as a signal to trigger the next card to be presented. This is great for progressive content cards:
2. **ACTIVITY**: when a participant completes an activity, the response can be interpreted and create feedback.
3. **SCORES**: when a participant answers a scored activity ie PROMs instrument, the overall score or answers can be interpreted to drive a tailored interaction
4. **TAGS and EXTRAS**: when a participant has a tag assigned, then trigger a transition between Journey interactions.  This is particularly useful if you want to assess participants of a certain type to receive one experience, and participants of a different type (Tag) to receive a different experience. 
5. **Assigning TAGs**: Journeys can be used to assign a Tag to a participant. 

In each case, there is a specific syntax to be used. Lets start simple, and work our way from there.

### 1. READ use case.

In the case of patient education, or learning material, it often makes sense to allow people to work through content at their own pace. A good way of accomplishing this is by presenting content after people have read the previous 'module'.

The syntax for interpreting whether content has been read is:

code == "CONTENT_READ" && identifier == "30"    [All keywords should always be in UPPPER CASE]

The identifier is the Unique ID of the card (the card which, when read, triggers the next intervention), i.e. the card shown in the intervention immediately prior.  

### 2. ACTIVITY use case.

The ACTIVITY_REPORTED keyword is used to 'listen' for an activity, and the values passed as a result of the activity. Typical activities can have numeric values, categoric values, boolean values, or text input.  Where you might use this is for assessing whether a medicine/supplement was "Taken" or "Missed" and tailor feedback appropriately. Or whether an exercise was Completed or Not. 

The syntax for listening for an activity is:

code == "ACTIVITY_REPORTED" && identifier == "62" && values.COGNITIVE_DEFUSION == "mostly"

where

code == "ACTIVITY_REPORTED" && identifier == "[PreviousCardID]" && values.[Measure_Code] == "[Variable]"

i.e. 
where identifier is the card ID, 


values.measure_code (in caps) specifies the Measure Code (see below) you are listening for, and 

![image](https://github.com/artilectnz/documentation_v2/assets/94021439/6a70289d-9823-4630-9302-9c159f5f0d39)


=="variable" is the value that drives the next intervention.

### 3. SCORES use case.

The scores syntax is demonstrated following using the WHO5 survey instrument. In this situation, the intervention varies depending upon the score from the WHO5 questionnaire. 

![image](https://github.com/artilectnz/documentation_v2/assets/94021439/85ca24d1-857a-4c69-b7d4-e3bb93cf84cb)

As seen in the illustration, the synxtax is:

code == "ACTIVITY_REPORTED" && identifier == "164" && scores < 50

where identifier is the card ID = 164 (see the URL below, when you open a card the ID is in the URL)

![image](https://github.com/artilectnz/documentation_v2/assets/94021439/b7c3a777-236d-4d01-a248-28edd599943f)

### 4. Tags use case.

The signals syntax allows for a Journey Configurator to 'listen' for Tags or Participant extras as part of a trigger / transition.

The correct syntax includes:

code == "ACTIVITY_REPORTED" && identifier == "1" && values.IMPORTED_SLEEP_AREAS == "Short Meditation" && ( tags.TAG_A == "true" && tags.TAG_B == "false" ) && groups.GROUP_A == "true" && extras.EXTRA_A == "A" && extras.EXTRA_B.attribute_1 > 0 

Lets explore that in more depth:
tags.TAG_A == "true" && tags.TAG_B == "false" means that the rule will be passed if the target participant has TAG_A but not TAG_B  

extras.EXTRA_A == "A" is a simple string match for the EXTRA_A which is a simple string type. 

extras.EXTRA_B.attribute_1  > 0 is to test agains JSON attributes. In this case JSON value for EXTRA_B could be 
{ "attribute_1": 1 } 

As can be seen above, Boolean logic applies for nested comparisons, i.e. if you want to make a comparison you can do so inside brackets ( ).

### 5. Listening for Tags & Groups being added use case.

PARTICIPANT_TAG_ADDED, PARTICIPANT_TAG_REMOVED, PARTICIPANT_GROUP_ADDED and PARTICIPANT_GROUP_REMOVED have been registered as a signal code.

code == "PARTICIPANT_TAG_ADDED" && values.TAG_A == "true"

Another way of doing this is:
tags.TAG_CODE == "true"
![image](https://github.com/artilectnz/documentation_v2/assets/94021439/ce7601ff-d985-4dc4-add4-be714a46f17b)


*please note that PARTICIPANT_EXTRA_ADDED and PARTICIPANT_EXTRA_REMOVED are not available yet.

### 6. Assigning tags

A tag can be assigned as part of a Journey.  When selecting the intervention type, select the Tag you want to assign, and it will be assigned as a result of the Intervention running. 

<img width="821" alt="image" src="https://github.com/artilectnz/documentation_v2/assets/94021439/a0645997-befb-4247-8283-b0d1e5324c68">

Want to see how Tags can be used to personalise Journeys? Check on this example Journey in the Demo instance, which shows how we use Tags as a means to personalise reminder channel. https://demoie2-staging.web.app/#/ie_programmes/104/show
