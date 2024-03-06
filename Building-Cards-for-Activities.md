# Cards for Activities

Cards for Activities Require configuration in order to perform as desired. This is because Activity Cards can be interacted with. If you haven't already, you should review [Creating Cards](https://github.com/artilectnz/documentation_v2/wiki/Creating-Cards) first.

Lets looks at simple configurations for Activity cards:

![image](https://github.com/artilectnz/documentation_v2/assets/94021439/441b7222-540d-45d8-9a33-71e13916e645)

The important part of the card setup is ensuring the response type is appropriately setup. In the case above, because the response type is Boolean (yes / no) the buttons on the card will be automatically rendered (the system knows you want to press Yes or No, and not Yes AND No)

It gets more complex if you have categorical or numeric range values you want presented on the card. 

## Numeric range input

Consider the activity following, which asks participants to measure their exercise intensity on the Borg Scale (10-point version)

![image](https://github.com/artilectnz/documentation_v2/assets/94021439/7def66c4-8891-4b3c-9f93-d7536589735b)

We can see that from a configuration perspective, we want to card to render the scale on a 0-10 point range, with a default value of 3.  The description field is used to provide guidance on answering the question. 

## Multi-measure input

Consider the activity following, which captures minutes walked, and exercise intensity:

![image](https://github.com/artilectnz/documentation_v2/assets/94021439/71ffa24a-e845-4501-a901-4f995f1981ee)

It is important the each measure is formatted appropriately. Note, minutes walked could be captured using a slider by changing the response type to Numeric Range. 


## Categorical input

