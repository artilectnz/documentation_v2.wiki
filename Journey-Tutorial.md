# This is a tutorial on how to build a simple Journey

Our Journey will consist of a simple series of cards, timed over a week. Here is an illustration of the Journey we are going to create in this session.

![Demo Journey](https://images.ctfassets.net/40leysf4q6zg/5SjcYaSvCBiVniETMUDoZa/beab8932009d48ea3f23f78735e85ff6/ezgif.com-gif-maker__6_.gif)

So - to make this happen, we will:
* Create a new Journey
![image](https://github.com/artilectnz/documentation_v2/assets/94021439/e76aae99-50be-4f19-931c-76cc4fbd4f60)

* Add [Interactions](https://github.com/artilectnz/documentation_v2/wiki/Interactions) 
![image](https://github.com/artilectnz/documentation_v2/assets/94021439/d2a6931b-eeff-4412-879e-32677b1dc39a)

* Add a transition (the transition is what happens between two interactions - it defines the 'trigger' that moves from one interaction to the next, and also the experience that is presented to the participant. The experience could be to deliver content, an SMS, an activity, a survey or PROM etc.
![image](https://github.com/artilectnz/documentation_v2/assets/94021439/62c22bff-a179-4ca9-bf2a-f2f26c3b8ab3)

* Define the [Pathway](https://github.com/artilectnz/documentation_v2/wiki/Pathways) where the Journey branches at ("Good" or "OK" versus "Not great")



Lets start by:
1. Create a new Journey

2. Create your first [Interactions](https://github.com/artilectnz/documentation_v2/wiki/Interactions). Lets label them 10, 20, 30, 40

3. Next, lets complete Interaction 10. The job now is to populate the Message, the Responses, and the Channel, which we want to go to the App-Feed.
![image](https://github.com/artilectnz/documentation_v2/assets/94021439/c2203786-d81f-46ad-94ee-b80fe18d6400)

Great. Next, we want to direct the pathway of the "Good" and "OK" responses to Interaction 30, and the "Not Great" response to Interaction 40.  To do that, we are going to create multiple Interactions Details inside interaction 20 - one for each response.
![image](https://github.com/artilectnz/documentation_v2/assets/94021439/f588e846-b5a3-462f-b65d-7aa4643bac14)

Once done, your Journey should look like:
![image](https://github.com/artilectnz/documentation_v2/assets/94021439/0f814ddb-ec70-4436-b949-3b83b8ecc4ba)

There you have it - you've built your first Journey.  The graph view should look something like this (once you have sorted it):
![image](https://github.com/artilectnz/documentation_v2/assets/94021439/1204806c-b8d4-44a3-a267-c02d8910cb3f)


In tutorial 2, we're going to introduce you to attachments as a means to enrich your Journey with:
- Content
- Action plans, and
- Surveys







