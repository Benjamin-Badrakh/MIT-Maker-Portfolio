/*
This code is meant to interface a microcontroller to the Tektronix 336 digital control panel. It features multiplexed buttons and switches.

LLMs had no role in the creation of this code.
*/
                    
                    //Pins on Control Panel
  #define D0     2  //3
  #define D1     3  //4
  #define D2     4  //5
  #define D3     5  //6
  #define WA0    6  //10
  #define WA1    7  //11
  #define A0     8  //15
  #define A1     9  //16
  #define KEY    10 //14
  #define UA0    11 //13
  #define UA1    12 //12
  int n = 0;
  //Buttons
  int Menu            = 0;
  int Menu1           = 0;
  int Menu2           = 0;
  int Menu3           = 0;
  int Menu4           = 0;
  int Menu5           = 0;
  int MenuLast        = 0;
  int Enter           = 0;
  int Inv             = 0;
  int DlyLeft         = 0;
  int DlyRight        = 0;
  //Coupling
  int CoupleCH1       = 0;
  int CoupleCH2       = 0;
  //Knob Switches
  int CH1VarSw        = 0;
  int CH2VarSw        = 0;
  int HoldoffSw       = 0;
  int BDlySw          = 0;
  //Rotary Encoders
  int CH1             = 0;
  int CH2             = 0;
  int TB              = 0;
  //These have light also
  int VModeCH1        = 0;
  int VModeMenu       = 0;
  int DispNonStore    = 0;
  int DispStore       = 0;
  int View            = 0;
  int Mag             = 0;
  int TAuto           = 0;
  int TNorm           = 0;
  int TSingle         = 0;
  int TReset          = 0;
  int TSCH1           = 0;
  int TSMenu          = 0;
  int TCAC            = 0;
  int TCMenu          = 0;
  //Light Booleans
  int LVModeCH1       = 0;
  int LVModeMenu      = 0;
  int LDispNonStore   = 0;
  int LDispStore      = 0;
  int LView           = 0;
  int LMag            = 0;
  int LTAuto          = 0;
  int LTNorm          = 0;
  int LTSingle        = 0;
  int LTReset         = 0;
  int LTSCH1          = 0;
  int LTSMenu         = 0;
  int LTCAC           = 0;
  int LTCMenu         = 0;
void setup() {
  //Serial.begin(9600);
  pinMode(D0, OUTPUT);
  pinMode(D1, OUTPUT);
  pinMode(D2, OUTPUT);
  pinMode(D3, OUTPUT);
  pinMode(WA0, OUTPUT);
  pinMode(WA1, OUTPUT);
  pinMode(A0, OUTPUT);
  pinMode(A1, OUTPUT);
  pinMode(KEY, OUTPUT);
  pinMode(UA0, OUTPUT);
  pinMode(UA1, OUTPUT);

  digitalWrite(KEY, LOW);
}

void Write(){
  //Writes the word bits to the File Register
  //delay(500);
  digitalWrite(KEY, LOW); //Remove Write Protection
  digitalWrite(UA0, HIGH);
  digitalWrite(UA1, LOW);
  digitalWrite(WA0, HIGH);  //Write
  digitalWrite(WA1, HIGH);
  //delay(500);
  //Refresh Write
  digitalWrite(WA0, LOW);   //Refresh
  digitalWrite(WA1, LOW);
  digitalWrite(KEY, LOW); //Write Protect
  digitalWrite(UA0, HIGH);
  digitalWrite(UA1, HIGH);
  //delay(500);
}
void LOff(){
  pinMode(D0, OUTPUT);
  pinMode(D1, OUTPUT);
  pinMode(D2, OUTPUT);
  pinMode(D3, OUTPUT);
  digitalWrite(D0, LOW);
  digitalWrite(D1, LOW);
  digitalWrite(D2, LOW);
  digitalWrite(D3, LOW);
  Write();
}
void Drive(int a, int b){
  pinMode(D0, OUTPUT);
  pinMode(D1, OUTPUT);
  pinMode(D2, OUTPUT);
  pinMode(D3, OUTPUT);
  if (a == 0){
    digitalWrite(D0, HIGH);
    digitalWrite(D1, LOW);
    digitalWrite(D2, LOW);
    digitalWrite(D3, LOW);
  } else if (a == 1){
    digitalWrite(D0, LOW);
    digitalWrite(D1, HIGH);
    digitalWrite(D2, LOW);
    digitalWrite(D3, LOW);
  } else if (a == 2){
    digitalWrite(D0, LOW);
    digitalWrite(D1, LOW);
    digitalWrite(D2, HIGH);
    digitalWrite(D3, LOW);
  } else if (a == 3){
    digitalWrite(D0, LOW);
    digitalWrite(D1, LOW);
    digitalWrite(D2, LOW);
    digitalWrite(D3, HIGH);
  }
  Write();
  if (b == 0){
    digitalWrite(A0, LOW);
    digitalWrite(A1, LOW);
  } else if (b == 1){
    digitalWrite(A0, HIGH);
    digitalWrite(A1, LOW);
  } else if (b == 2){
    digitalWrite(A0, LOW);
    digitalWrite(A1, HIGH);
  } else if (b == 3){
    digitalWrite(A0, HIGH);
    digitalWrite(A1, HIGH);
  }
  //delay(1);
}
//Pre-read prepares things to be read
void preRead(int A, int B, int C){
  //Ensure pinmode OUTPUT
  pinMode(D0, OUTPUT);
  pinMode(D1, OUTPUT);
  pinMode(D2, OUTPUT);
  pinMode(D3, OUTPUT);
  //Set Address U220 blank before enabling write, addresses to Y7
  digitalWrite(D0, HIGH);
  digitalWrite(D1, HIGH);
  digitalWrite(D2, HIGH);
  //Set Address Level to enable U220 write
  digitalWrite(KEY, LOW);
  digitalWrite(UA0, LOW);
  digitalWrite(UA1, LOW);
  //Address
  digitalWrite(D0, A); //Address to U220 outputs
  digitalWrite(D1, B);
  digitalWrite(D2, C);
  //Disable U220 write
  //enable switch feedback buffers and turn everything else off
  digitalWrite(KEY, LOW);
  digitalWrite(UA0, LOW);
  digitalWrite(UA1, HIGH);
  //Switch pinmodes
  pinMode(D0, INPUT);
  pinMode(D1, INPUT);
  pinMode(D2, INPUT);
  pinMode(D3, INPUT);
}
void Read(){
  //read buttons
  preRead(0,0,0); //Set Y0 Address, Enables U220 Write
  if (digitalRead(D1) == LOW){
    Menu = 1;
  } else {
    //Drive(3,2);
    //Serial.println("Not pressed");
    Menu = 0;
  }
  if (digitalRead(D2) == LOW){
    Menu4 = 1;
  } else {
    Menu4 = 0;
  }
  if (digitalRead(D3) == LOW){
    Enter = 1;
  } else {
    Enter = 0;
  }
  //Add more for Y0 Address
  //Rotary CH1 Read
  preRead(0,1,1);
  CH1 = 0;
  if (digitalRead(D0) == LOW){
    CH1 = CH1 + 1;
  }
  if (digitalRead(D1) == LOW){
    CH1 = CH1 + 2;
  }
  if (digitalRead(D2) == LOW){
    CH1 = CH1 + 4;
  }
  if (digitalRead(D3) == LOW){
    CH1 = CH1 + 8;
  }
  //Rotary CH2 Read
  preRead(1,0,1);
  CH2 = 0;
  if (digitalRead(D0) == LOW){
    CH2 = CH2 + 1;
  }
  if (digitalRead(D1) == LOW){
    CH2 = CH2 + 2;
  }
  if (digitalRead(D2) == LOW){
    CH2 = CH2 + 4;
  }
  if (digitalRead(D3) == LOW){
    CH2 = CH2 + 8;
  }
  //Rotary for Timebase
  preRead(0,0,1);
  TB = 0;
  if (digitalRead(D0) == LOW){
    TB = TB + 1;
  }
  if (digitalRead(D1) == LOW){
    TB = TB + 2;
  }
  if (digitalRead(D2) == LOW){
    TB = TB + 4;
  }
  if (digitalRead(D3) == LOW){
    TB = TB + 8;
  }
}
void updateLight(){
  LOff();
  if (LTSCH1 == 1){
    Drive(3,0);
  }
  if (LVModeCH1 == 1){
    Drive(2,2);
  }
  delay (1);
  if (LDispStore == 1){
    Drive(0,3);
  }
  if (LVModeMenu == 1){
    Drive(0,2);
  }
  if (LTCMenu == 1){
    Drive(1,0);
  }
  if (LDispNonStore == 1){
    Drive(2,3);
  }
  if (LMag == 1){
    Drive(1,1);
  }
   if (LTReset == 1){
    Drive(3,2);
  }
  if (LView == 1){
    Drive(1,3);
  }
  if (LTAuto == 1){
    Drive(3,1);
  }
  if (LTNorm == 1){
    Drive(2,1);
  }
  
  if (LTSingle == 1){
    Drive(0,1);
  }
  if (LTSMenu == 1){
    Drive(2, 0);
  }
  if (LTCAC == 1){
    Drive(0,0);
  }
}
void loop(){
  //Drive(3,3);
  //delay(10);
  Read();
  //Drive(3,3);
  //delay(10);
  //Logic Code
  //For CH1 Knob
  if (CH1 == 0){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH1 == 1){
  LVModeCH1       = 1;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH1 == 2){
  LVModeCH1       = 0;
  LVModeMenu      = 1;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH1 == 3){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 1;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH1 == 4){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 1;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH1 == 5){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 1;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH1 == 6){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 1;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH1 == 7){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 1;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH1 == 8){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 1;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH1 == 9){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 1;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH1 == 10){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 1;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH1 == 11){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 1;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH1 == 12){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 1;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH1 == 13){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 1;
  LTCMenu         = 0;
  } else if (CH1 == 14){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 1;
  }
   else if (CH1 == 15){
  LVModeCH1       = 1;
  LVModeMenu      = 1;
  LDispNonStore   = 1;
  LDispStore      = 1;
  LView           = 1;
  LMag            = 1;
  LTAuto          = 1;
  LTNorm          = 1;
  LTSingle        = 1;
  LTReset         = 1;
  LTSCH1          = 1;
  LTSMenu         = 1;
  LTCAC           = 1;
  LTCMenu         = 1;
  }
  for (int i = 0; i < 1; i++){
    updateLight();
    if (CH1 != 0){
      delay(2);
    }
    //LOff();
  }
  //For CH2 Knob
  if (CH2 == 0){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH2 == 1){
  LVModeCH1       = 1;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH2 == 2){
  LVModeCH1       = 0;
  LVModeMenu      = 1;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH2 == 3){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 1;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH2 == 4){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 1;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH2 == 5){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 1;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH2 == 6){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 1;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH2 == 7){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 1;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH2 == 8){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 1;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH2 == 9){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 1;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH2 == 10){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 1;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH2 == 11){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 1;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH2 == 12){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 1;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (CH2 == 13){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 1;
  LTCMenu         = 0;
  } else if (CH2 == 14){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 1;
  }
   else if (CH2 == 15){
  LVModeCH1       = 1;
  LVModeMenu      = 1;
  LDispNonStore   = 1;
  LDispStore      = 1;
  LView           = 1;
  LMag            = 1;
  LTAuto          = 1;
  LTNorm          = 1;
  LTSingle        = 1;
  LTReset         = 1;
  LTSCH1          = 1;
  LTSMenu         = 1;
  LTCAC           = 1;
  LTCMenu         = 1;
  }
  for (int i = 0; i < 1; i++){
    updateLight();
    if (CH2 != 0){
      delay(2);
    }
    //LOff();
  }
  //Time Base Light
  if (TB == 0){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (TB == 1){
  LVModeCH1       = 1;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (TB == 2){
  LVModeCH1       = 0;
  LVModeMenu      = 1;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (TB == 3){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 1;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (TB == 4){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 1;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (TB == 5){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 1;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (TB == 6){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 1;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (TB == 7){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 1;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (TB == 8){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 1;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (TB == 9){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 1;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (TB == 10){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 1;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (TB == 11){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 1;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (TB == 12){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 1;
  LTCAC           = 0;
  LTCMenu         = 0;
  } else if (TB == 13){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 1;
  LTCMenu         = 0;
  } else if (TB == 14){
  LVModeCH1       = 0;
  LVModeMenu      = 0;
  LDispNonStore   = 0;
  LDispStore      = 0;
  LView           = 0;
  LMag            = 0;
  LTAuto          = 0;
  LTNorm          = 0;
  LTSingle        = 0;
  LTReset         = 0;
  LTSCH1          = 0;
  LTSMenu         = 0;
  LTCAC           = 0;
  LTCMenu         = 1;
  } else if (TB == 15){
  LVModeCH1       = 1;
  LVModeMenu      = 1;
  LDispNonStore   = 1;
  LDispStore      = 1;
  LView           = 1;
  LMag            = 1;
  LTAuto          = 1;
  LTNorm          = 1;
  LTSingle        = 1;
  LTReset         = 1;
  LTSCH1          = 1;
  LTSMenu         = 1;
  LTCAC           = 1;
  LTCMenu         = 1;
  }
  for (int i = 0; i < 1; i++){
    updateLight();
    if (TB != 0){
      delay(2);
    }
    //LOff();
  }
  //Serial.print("CH1: ");
  //Serial.println(CH1);
  //Serial.print("CH2: ");
  //Serial.println(CH2);
  //Serial.print("TB: ");
  //Serial.println(TB);
  //delay(2000);
  //LOff();
}
