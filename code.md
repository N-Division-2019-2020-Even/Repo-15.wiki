#include <Servo.h>

Servo myservo;
 
int IRSensor = 2; 

int LED =13;

int motorpin =3;

int pos = 0;

void setup()
 
{
  
  pinMode(IRSensor,INPUT);

  pinMode(LED,OUTPUT);
 
 
}

void loop() 
{

 int statusSensor=digitalRead(IRSensor);

 if(statusSensor==1)                       // if copper wire not detected


 {

  digitalWrite(LED,LOW);

 }

 else 
              // if copper wire detected 

 {

  digitalWrite(LED,HIGH);   // LED turns on


  digitalWrite((motorpin,HIGH);     //motor starts to rotate


    for (pos = 0; pos <= 180; pos += 1) 

{          
                                             // servo starts too and fro motion 

    myservo.write(pos); 
             
    delay(15);                      

  }

  for (pos = 180; pos >= 0; pos -= 1) 

{ 

    myservo.write(pos);              

    delay(15);                       

  }
  
 }

}