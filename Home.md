# Problem Definition 
## Need Statement: for the upcoming event in KLE-TECH, there is a need for robot which can play musical instruments to entertain the audience.
### 1.1 QUESTION AND ANSWER
|question|answer|objective/function/constraint|
|--------|------|-----------------------------|
|Should the machine be automatic or manual?|Should the machine be automatic or manual?|objective|
|Machine should be fixed or portable?|The Machine should be portable|objective|
|What should be the maximum weight of Machine?|Less than 2kgs|objective|
|What should be the Size of Machine|dimensions should be 2ft x 2ft x 2ft|constraint|
|Should the machine be user friendly?|yes|objective|
|What other features are expected?|It should have a indicator to indicate when the machine has switched on and off|function|
||It should play the tune continuously|
|| It should play at least one tune|
|How much machine can cost?| Try to make it within Rs 3000|Constraint|

1.2 BASIC SURVEY AND REQUIREMENTS

|Observation from Surveys|Requirements|
|------------------------|------------|
|1. Weight of Machine|It should be easy to carry and transportable|
|2. No of operations|The machine should work fine for at least 8 to 10 attempts|
|3. Cost Machine|should be built with minimum budget|
|4.Number of tunes|Should be played at least once|
|5. Materials to be used|Materials used to build, must be non toxic and light weight|

1.3 IDENTIFYING CLIENT'S OBJECTIVE.

|sl.no|objective|
|-----|---------|
|1.|We need to design a musical bot which is capable of playing the musical instrument melodiously-_keyboard_|
|2.|The machine should be portable.|
|3.|The musical bot should be able to play 1-2 tunes on the keyboard|
|4.|There should be no sound produced in the movement|
|5.|The musical bot built should be user-friendly.|

1.4 IDENTIFYING CONSTRAINTS.

|sl.no|constraints|
|-----|-----------|
|1.|It should be able to play 1-2 tunes.|
|2.|plastic/wood should be used for support|
|3.|The set duration for the musical bot to play the tune is 30-45 seconds|
|4.|The size of the musical bot should not exceed 2x2x2 ft|
|5.|The bot should be portable|
|6.|The budget of the musical bot should not exceed Rs.3000|
|7.|The time for completion of the project should not exceed 12 weeks|
|8.|The bot should not exceed the weight 2-2.5 kg|

1.6 IDENTIFYING FUNCTIONS

|sl.no|functions|
|-----|---------|
|1.|It will be having an indicator to show if the bot is turned ON or turned OFF.|
|2.|It will be able to produce a proper rhythm.|
|3.|If there are two notes it will be able to shift from one note to the other without resistance|
|4.|The bot will be able to sense if the key has been pressed properly|

## PROBLEM DEFINITION
Design a musical bot that is able to play rhythmic sounds in the keyboard.The machine should be portable and user friendly. The machine designed should not exceed the size of 2x2x2. The bot should be able to produce rhythmic sounds without any resistance from the arm. There should be an indicator present that will show whether the bot is turned ON or OFF. The weight of the bot must be such that it is not heavy and is portable. Budget for designing the bot must not exceed Rs.3000.

# 2.CONCEPT DESIGN AND ARCHITECTURE  
### FUNCTION TREE
![image](https://user-images.githubusercontent.com/59929891/73628542-87674a00-4676-11ea-9e79-66f8a227066a.png)


### FUNCTION CLUSTERING

![image](https://user-images.githubusercontent.com/59929891/73897087-e57c7300-48aa-11ea-8699-53c4fd35636c.png)



### MORPHOLOGICAL-CHART
![image](https://user-images.githubusercontent.com/59929891/73766832-9ea05780-479c-11ea-9fa9-927a21ed4993.png)

### CONCEPT GENERATION
concept 1.

![image](https://user-images.githubusercontent.com/59929891/73860636-d7eecb00-4861-11ea-94f2-e73f50cffe47.png)

concept 2.

![image](https://user-images.githubusercontent.com/59929891/73861055-8266ee00-4862-11ea-8d52-4554a2b3844a.png)

concept 3.

![image](https://user-images.githubusercontent.com/59929891/73861639-50a25700-4863-11ea-8703-5392146d789c.png)

concept 4.

![image](https://user-images.githubusercontent.com/59929891/73862816-19cd4080-4865-11ea-9862-9e34424fdc32.png)


concept 5.

![image](https://user-images.githubusercontent.com/59929891/73862082-05d50f00-4864-11ea-982c-3d4d292bf0d4.png)
FINAL CONCEPT


![image](https://user-images.githubusercontent.com/59929891/73863194-b7287480-4865-11ea-95c2-480e37c19a48.png)


CONCEPT SELECTION

A)WEIGHTAGE TO OBJECTIVE



![image](https://user-images.githubusercontent.com/60000877/73867412-acbda900-486c-11ea-8830-6b582f5d4a4e.png)


 B)PUGH CHART


![image](https://user-images.githubusercontent.com/59966406/73871834-94ea2300-4874-11ea-8131-25dd3c2260f3.png)




C)JUSTIFICATION:


|concept 1|objective|score given|justification|
|---------|---------|-----------|-------------|
||ease of use|-|can play only fixed tunes,cant play more than one|
||portability|-|we should see to it that not even a single finger is damaged while moving|
||cost|+| depends on the materials used|
||durability|0|it is durable|
||use of standard parts|-|motor for pressing but no horizontal movement|
||efficiency|-|fingers are fixed thus limiting the number of tunes that can be played|

|concept 2|objective|score given|justification|
|---------|---------|-----------|-------------|
||ease of use|datum|easier movement because of rack and pinion mechanism|
||portability|datum|it is portable|
||cost|datum|depends on the materials used|
||durability|datum|can be used for longer run|
||use of standard parts|datum|motor for movement of fingers up and down and rack and pinion mechanism for horizontal movement|
||efficiency|datum|can play more than one tune due to easier movement of fingers| 

|concept 3|objective|score given|justification|
|---------|---------|-----------|-------------|
||ease of use|-| one switch on each keyboard|
||portability|+|it is portable|
||cost|-|as many motors are used might me more expensive|
||durability|-|can be used depending on how long the motors run|
||use of standard parts|+|as many motors as the no of keys on the keyboard are used|
||efficiency|-|is efficient enough to play the desired tune|

|concept 4|objective|score given|justification|
|---------|---------|-----------|-------------|
||ease of use|+|just one finger that can move and play multiple tunes|
||portability|0|it is portable|
||durability|+| as only one finger is used, chances of getting damaged are less|
||use of standard parts|+|only one DC and one servo motor is used|
||efficiency|++|as only one finger is used that can be moved in x-axis and one motor to press the key through finger, many tunes with proper rhythm can be played|

|concept 5|objective|score given|justification|
|---------|---------|-----------|-------------|
||ease of use|-|fingers cant be moved|
||portability|+|it is portable|
||cost|0|depends on materials|
||durability|-|as sensors are used, may get damaged easily|
||use of standard parts|+|parts like motors,sensors etc used to build multiple fingers|
||efficiency|-|fingers fixed and cant move thus limitig the number of tunes|


### finalised design=concept 4



![image](https://user-images.githubusercontent.com/59929891/73880492-8a378a00-4884-11ea-95eb-8143822a765f.png)









 
 