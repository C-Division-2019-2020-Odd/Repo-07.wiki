# PROGRAM

#include<Stepper.h>

#include<Servo.h>

const float stepper_rev = 32;

const float gear_ratio  = 64;

const float step_rev=stepper _rev*gear_ratio;

int StepsRequired;

int i=0;j=0;k=0;



Servo myServo;

Stepper myStepper1(stepper_rev, 14, 15, 16, 17);

Stepper myStepper2(stepper_rev, 18, 19, 20, 21);

Stepper myStepper3(stepper_rev, 22, 23, 24, 25):

  
void setup()

{
  myServo.attach(7);

  myStepper1.setSpeed(1);

  myStepper2.setSpeed(1);

  myStepper3.setSpeed(1);

}

void loop() 

{
  for (pos = 0; pos <= 45; pos += 1) 

  { 
    myservo.write(pos);   
          
    delay(15);     
                 
  }
  for (pos = 45; pos >= 0; pos -= 1) 

  { 
    myservo.write(pos);     
        
    delay(15);              
         
  }
  i++;

  if(i==50)

  {
  StepsRequired = step_rev /10;

  myStepper1.step(StepsRequired);

  i=0;

  j++;

  }
  if(j==10)

  {
    StepsRequired = step_rev /6;

    myStepper2.step(StepsRequired);

    k++;

    j=0;

  }
  if(k==6)

  {
    StepsRequired = step_rev /12;

    myStepper3.step(StepsRequired);

    k=0;
  }

}