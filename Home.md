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



