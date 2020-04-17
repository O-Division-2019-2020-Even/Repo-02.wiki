## virtual implementation mainly involves:
1. making the circuit connections for all the sub-systems.
1. 3-D modelling for all the sub-system parts and their assembly.
1. Flowchart of the code that we are going to be using.
1. bill of materials for all the sub-systems.
1. Interface program specifications.
1. flowchart for the code.
1. complete code required.

### circuit connections.
* components required for the horizontal movement:
* Servo motor (MG995)
* arduino 
* bread board
* wires for connection.
![image](https://user-images.githubusercontent.com/59929891/79370453-5063bd80-7f70-11ea-81c6-5617259e4320.png)

* components required for the vertical movement:
* servo motor
* arduino
* wires for connection 
![image](https://user-images.githubusercontent.com/59929891/79370764-dc75e500-7f70-11ea-920f-787c7b17431a.png)

* a combined circuit involving all the components.
![image](https://user-images.githubusercontent.com/59929891/79371476-13002f80-7f72-11ea-9112-d3060e7a7aa5.png)

### 3-D modelling subsystem and assembly
![image](https://user-images.githubusercontent.com/59929891/79413158-cdb91d80-7fc4-11ea-9c9c-454bb9d4c7bb.png)
![image](https://user-images.githubusercontent.com/59929891/79413262-0f49c880-7fc5-11ea-9166-cece8930c6c5.png)
![image](https://user-images.githubusercontent.com/59929891/79413386-72d3f600-7fc5-11ea-9237-350e6f4510d3.png)
![image](https://user-images.githubusercontent.com/59929891/79413579-f261c500-7fc5-11ea-8039-bd23ca665867.png)
![image](https://user-images.githubusercontent.com/59929891/79413808-95b2da00-7fc6-11ea-8f63-112f2355054b.png)
the vertical sub-system
![image](https://user-images.githubusercontent.com/59929891/79414056-47520b00-7fc7-11ea-8f27-caffcfae064e.png)
the horixontal sub-system
![image](https://user-images.githubusercontent.com/59929891/79414248-c21b2600-7fc7-11ea-8f78-0430aa6472f2.png)
assembly of both the sub-systems
![image](https://user-images.githubusercontent.com/59929891/79414377-11f9ed00-7fc8-11ea-97ca-54c9b770b262.png)

### bill of materials
![image](https://user-images.githubusercontent.com/59929891/79424866-788a0580-7fde-11ea-9cbe-f1f804172962.png)
![image](https://user-images.githubusercontent.com/59929891/79427230-ee43a080-7fe1-11ea-9e00-57f6c5c6c0e1.png)
![image](https://user-images.githubusercontent.com/59929891/79427012-9c9b1600-7fe1-11ea-897b-7349dcbba998.png)
 
motor sizing
400g->0.4kg
0.4x9.8->3.92
friction co-efficient taken=0.56
T=FxD
T=1.92x24
 =47.04->into kg->0.4704
the rpm require from the data sheet->200rpm

### Interface program specifications.
1. subsystems involved are-
* user interface.
* horizontal movement.
* vertical movement.
![image](https://user-images.githubusercontent.com/59929891/79539762-95890c00-80a4-11ea-9ecb-460717ba3ed7.png)
![image](https://user-images.githubusercontent.com/59929891/79539904-d84ae400-80a4-11ea-9ed2-7433bf0d6463.png)
![image](https://user-images.githubusercontent.com/59929891/79540002-09c3af80-80a5-11ea-82fb-562686e87756.png)
![image](https://user-images.githubusercontent.com/59929891/79540215-5f985780-80a5-11ea-8453-07b9b7616ca5.png)
![image](https://user-images.githubusercontent.com/59929891/79540303-92425000-80a5-11ea-9994-6428565cc134.png)
![image](https://user-images.githubusercontent.com/59929891/79540421-c453b200-80a5-11ea-8df9-990e42e35d50.png)


### Flowchart for the two sub-systems combined
![image](https://user-images.githubusercontent.com/59929891/79422755-0f54c300-7fdb-11ea-8a05-06a37ac10294.png)

### code for playing the tune.
#include servo.h
Servo servo1,servo3;

int ledPin = 13; // select the pin for the LED

void setup() {

Serial.begin(9600);

pinMode(ledPin, OUTPUT); // declare the ledPin as an OUTPUT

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

digitalWrite(ledPin,HIGH);

/* playKey(according to the tune selected);
};