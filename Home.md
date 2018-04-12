# SemSyn : Punch Liner 

## Introduction

The project is about one of the emerging areas in artificial intelligence where we are looking for a better and smarter way of interacting with computers. With the emergence of several chatbots such as [Alexa](https://www.alexa.com/), [Siri](https://www.apple.com/ios/siri/), [Cortana](https://support.microsoft.com/en-us/help/17214/windows-10-what-is), [Bixby](http://www.samsung.com/global/galaxy/apps/bixby/), [Jibo](https://www.jibo.com/) and many others in the last few years is enough to understand the requirement of the market. However, there hasn't beeen a chatbot which is more social, as we like to say "human-like", and the target of this project is to come up with different ways of adding more "life" to the chat bot by making interactions smoother and fluent.

Most of the conversational bots created before 2012 were dominated by rule based algorithms which made it repetitive, and ineffective. However, there has been a significant improvement in these systems with the help of deep learning techniques. In a typical neural model, there are two types of model, i.e, end-to-end and modular.  

* Related Work

## Architecture 
![](https://github.com/y12uc231/Capstone/blob/master/Screen%20Shot%202018-04-12%20at%201.13.06%20AM.png)
## Outputs 
### 1. Semantic Parser :- 
       Utterance :  show me flight from ci0 to ci1
       Original :  lambda $0 e ( and ( flight $0 ) ( from $0 ci0 ) ( to $0 ci1 ) )
       Prediction :  lambda $0 e ( and ( flight $0 ) ( from $0 ci0 ) ( to $0 ci1 ) )

       Utterance :  show me the flight that go from ci0 to ci1\\
       Original :  lambda $0 e ( and ( flight $0 ) ( from $0 ci0 ) ( to $0 ci1 ) )
       Prediction :  lambda $0 e ( and ( flight $0 ) ( from $0 ci0 ) ( to $0 ci1 ) )

       Utterance :  what are the cost of morn flight from ci0 to ci1
       Original :  lambda $0 e ( exists $1 ( and ( flight $1 ) ( during_day $1 morning:pd ) ( from $1 ci0 ) ( to $1 ci1 ) ( = ( fare $1 ) $0 ) ) )
       Prediction :  lambda $0 e ( exists $1 ( and ( flight $1 ) ( during_day $1 morning:pd ) ( from $1 ci0 ) ( to $1 ci1 ) ( = ( fare $1 ) $0 ) ) )

       Utterance :  show me the flight from ci0 to ci1\\
       Original :  lambda $0 e ( and ( flight $0 ) ( from $0 ci0 ) ( to $0 ci1 ) )
       Prediction :  lambda $0 e ( and ( flight $0 ) ( from $0 ci0 ) ( to $0 ci1 ) )

       Utterance :  ground transport in ci0
       Original :  lambda $0 e ( and ( ground_transport $0 ) ( to_city $0 ci0 ) )
       Prediction :  lambda $0 e ( and ( ground_transport $0 ) ( to_city $0 ci0 ) )
### 2. Conversations :- 
![conv1](https://github.com/y12uc231/Capstone/blob/master/Screen%20Shot%202018-04-04%20at%201.29.14%20PM.png)
## Milestones 
| Milestones        | Due           | Status  |
| ------------- |:-------------:| -----:|
| Review [Alexa 2017 Proceddings](https://developer.amazon.com/alexaprize/proceedings)     | 1 Feb | Completed on 29 Jan |
| Designing model architecture and attain preliminary results  | 15 Feb      |   Discussed with Prof. Anatole and completed on 22 Feb |
| Natural Language Understanding Module (Semantic Parsing) results  |    3 March    |    91% Accuracy on ATIS dataset was achieved on 10 March  |
| Dialog State Tracker Module data collection and processing  |    14 March    |    Completed on 15 March with 150 more movie review sentences  |
| UI Prep for chatbot  |    21 March    |    Completed on 23 March with API.AI bot  |
| Reinforcement Learning Module  |    5 April    |    In process  |
| End to End Training  |    20 April    |    In Process  |
|Tuning | Till graduation | In Process



