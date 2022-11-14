# This is a tutorial on how to build a simple Journey

Our Journey will consist of a simple series of messages, with 1 response:

![Journey illustration](https://images.ctfassets.net/40leysf4q6zg/GLgCpYdDAJxjwxvPdb6Br/15a64bd2c4c5c65fa59740248db08095/ezgif.com-gif-maker__2_.gif?h=400)

So - to make this happen, we will:
* Create a new Journey
* Add [Interactions](https://github.com/artilectnz/documentation_v2/wiki/Interactions) 
* Add in Messages & Responses
* Define the [Pathway](https://github.com/artilectnz/documentation_v2/wiki/Pathways) where the Journey branches at ("Good" or "OK" versus "Not great")


So lets build a simple Journey using messages. The experience we want to create is:

![Demo Journey](https://images.ctfassets.net/40leysf4q6zg/5SjcYaSvCBiVniETMUDoZa/beab8932009d48ea3f23f78735e85ff6/ezgif.com-gif-maker__6_.gif)

Lets start by:
1. Create a new Journey
![image](https://user-images.githubusercontent.com/94021439/201551313-1604bf5e-5810-45e2-a11f-81a510dc5454.png)

2. Create your first [Interaction](https://github.com/artilectnz/documentation_v2/wiki/Interactions). Lets name it Interaction 2.

![image](https://user-images.githubusercontent.com/94021439/201557274-6dd43451-a526-466d-9976-70083f4b10c8.png)

3. Once your interaction is named, your Journey will look like:

![image](https://user-images.githubusercontent.com/94021439/201563942-1ed25393-06e8-4e43-931b-79c76ff97dda.png)

4. Then Add Interaction 3 and 4. 

![image](https://user-images.githubusercontent.com/94021439/201568789-f7970bac-99e6-43bb-9ba8-493e275e28b5.png)

5. Next, lets detail Interaction 2. Click Add Interaction:
![image](https://user-images.githubusercontent.com/94021439/201564200-9baf1d77-9102-4cbe-9d58-74376a4722c0.png)

6. Now, populate the Message, Responses, Channel (to App-Inbox)

![Populating Interaction Details](https://images.ctfassets.net/40leysf4q6zg/6lniJ3AgV2ZiHfIC6hGkhI/90da5b36cd28644aa6f89f778db40717/JourneyBuilding.gif)

Next, we want to direct the pathway of the "Good" and "OK" responses to Interaction 3, and the "Not Great" response to Interaction 4.  To do that, we are going to create multiple Interactions Details inside interaction 3 - one for each response.

<img width="1185" alt="image" src="https://user-images.githubusercontent.com/94021439/201757559-f812bb03-46fb-4cb5-a287-e54c079b0493.png">









