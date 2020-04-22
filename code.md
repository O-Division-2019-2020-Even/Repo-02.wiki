### the code for our bot is:
#include servo.h
Servo servo1,servo3;

void setup() {

Serial.begin(9600);

servo1.attach(9);

delay(10);

servo1.write(110); // put finger at starting position

servo3.attach(11);

delay(10);

servo3.write(71); // position slider at starting position

delay(5000); // wait 5 seconds before beginning

}

void playKey(int slidePos) {

servo3.write(slidePos); // move slider servo to key position

delay(300); // give slider time to get there

servo1.write(85); // move finger down and press key

delay(100); //give time to move finger down

servo1.write(110); //pick finger back up

delay(300); //give time to pick finger up before next slider move

}

void loop() {
 (Cetk song)

playKey(71); playKey(60); playKey(83); playKey(170); delay(400); playKey(116); delay(2000);
};



### the flow chart for our bot is 

![image](https://user-images.githubusercontent.com/59929891/79959161-6b1ec080-84a1-11ea-9881-3302e6951f90.png)


### the circuit connection made in thinker cad:

![image](https://user-images.githubusercontent.com/59929891/79955876-0497a380-849d-11ea-856e-2762dcee726b.png)

