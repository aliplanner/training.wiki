# Chatbots made easy workshop.

## After this you’ll be a Chatbot SUPER HERO!

* We will learn how to create an agent
* Then we will create a dialog with Dialogflow
* We will also test the dialog using Google Home Simulator
* Continue with building some custom entities

## What do we need?
* A fully charged laptop
* Internet connection
* A google user account (make sure you are logged with only one account in your browser)
* Some Node.js or JavaScript knowledge is helpful
* And that’s it, the ride begin in a few seconds

## Let’s create an agent
1. Let’s start by logging into Dialogflow. https://dialogflow.com/ 
2. Agents are best described as NLU modules.
3. Click on the “CREATE AGENT”

![](https://github.com/aliplanner/training/blob/master/images/let's%20create%20an%20agent.png)

4. Agent Name “sales_agent_assistant”, or what ever you like. We are creating an assistant to help us sell a used car. Choose API V2.

![](https://github.com/aliplanner/training/blob/master/images/sales_agent_assistant.png)

## What is an intent, let’s create one
5. An intent represents a mapping between what a user says and what action should be taken by your software.
6. Click on “CREATE INTENT”

![](https://github.com/aliplanner/training/blob/master/images/create_intent.png)

7. Name it “how to sell my car” and click on save. 
8. clicking on “Add Training Phrases”. 
9. Sample training phrases:
* I need some assistance to sell my car
* I am not sure how to sell my used car
* What is the easiest way to sell my car 
* Show me how to sell my car
* I am selling my car
* I want to sell my used car
* I need help with selling my car

![](https://github.com/aliplanner/training/blob/master/images/add_intent_phrases.png)

10. Now let’s add a response to this Intent. Click on “Add Response” link. For now we can add two sample responses for this step
* “Sure, I can help you with that. I will walk you through all the steps you need to take and things to know to sell your car to a private buyer in state of California. Are you selling online or in person?”
* “Absolutely, I will show how to sell your car to a private buyer in California, I will walk you through the steps and will provide you with all the information you need to know. Are you planning to sell it online or in person?”

11. Click on save and lets test the intent 
12. Click on “See how it works in Google Assistant”
13. Let’s test this on Google Home Assistant (AoG).
* Enter or say: “Talk to my test app”
* Let’s try one of the phrases we created

![](https://github.com/aliplanner/training/blob/master/images/simulator.png)

## Good Job
14. Congratulations
* We just created our first agent
* Added an intent with a few training phrases
* And tested it on Google Assistant! 

![](https://github.com/aliplanner/training/blob/master/images/good_job.png)

## How to extract information
15. What are entities and NER
16. Any important data you want to get from a user's request, will have a corresponding entity
17. Click on create entity
18. Call it “sell_method”

![](https://github.com/aliplanner/training/blob/master/images/create_entities.png)

19. Let’s create the following values and synonyms:
* Online : online, via internet, through the internet, through web, web, internet, digitally.
* In person: offline, old school, face 2 face, face to face.
20.  Click on “Allow automated expansion and Save.

![](https://github.com/aliplanner/training/blob/master/images/entity_variations.png)

## Let’s add a follow up intent
21. Click on create new intent and check on the follow up intent and select ”Custom”

![](https://github.com/aliplanner/training/blob/master/images/create_follow_up_intent.png)

22. Let’s call this intent: “online or in person”.
23. Let’s add the following phrases:

* In person
* Online
* Face 2 face
* I prefer to do it face to face
* I am old school
* I like to do it in the old school way
* Via web
* Through the internet
* It will be digitally
* I am selling in person

![](https://github.com/aliplanner/training/blob/master/images/phrases_with_entities.png)

## Let’s add a follow up intent

24. Let’s make sure that following values are visible in “Action and parameters” section:
25. Click on required and add the following prompts:
* Is it an online sell or in person?
* Are you selling in person or online?

![](https://github.com/aliplanner/training/blob/master/images/add_actions_2.png)

26. Now let’s add a few responses:
* Alright you are selling $sell_method, now it is best to have an estimate about the value of your car. Have you done your homework and have the value of the car at hand?
* Sure, $sell_method it is. Let's continue by determining the value of your car. Have you asked around how much your car is worth?
* $sell_method, to continue we would need to know how much your car is worth. Do you know about the value of your car?
27. Please save the intent and let’s test it on Google Assistant

## Let’s test the follow up intent
28. Let’s test this on Google Home Assistant (AoG).
* Enter or say: “Talk to my test app”
* Enter or say: “I am selling my car”
* Enter or say: “online” or “in person”

![](https://github.com/aliplanner/training/blob/master/images/simulator_intent_sell_methond.png)

## You are awesome
29. Congratulations
* We just created a follow up intent
* Created custom entities
* Extracted the custom entities
* And tested it on Google Assistant!

![](https://github.com/aliplanner/training/blob/master/images/you_are_awesome.png)

## Let’s create another entity
30. Name it “know_car_value”. Let’s add the following variations:
* Yes: yes, yep, sure, of course, I got it, I am covered, I have done my homework, I know the value, I know, I have done my research, yeah, I am good, aha.
* No: no, nope, nah, I am not sure, I am not sure how to do it, how can I do it, I need help with that, negative, I forgot to do it, I have to do it, show me how to do it, can you help with that, can you do it for me, please help me, find the price for me, you do it, can you do it on my behalf, can you do it

31. Make sure “Allow automated expansion” is checked. 














