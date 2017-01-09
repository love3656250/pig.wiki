Welcome to the pig wiki!

const int buttonPin1= 2; 
const int buttonPin2= 4; 
const int ledPin1 = 12; // 宣告 LED 為 D10 的常數
const int ledPin2 = 13; // 宣告 LED 為 D10 的常數
int buttonState1 = 0;
int buttonState2 = 0;

void setup () {
pinMode(ledPin1, OUTPUT); // 初始化 LED pin1 為輸出
pinMode(ledPin2, OUTPUT); // 初始化 LED pin2 為輸出
pinMode(buttonPin1, INPUT); // 初始化 按鍵開關 pin1 為輸入
pinMode(buttonPin2, INPUT); // 初始化 按鍵開關 pin2 為輸入
}

void loop (){
buttonState1 = digitalRead(buttonPin1); // 讀取button1的狀態
buttonState2 = digitalRead(buttonPin2); // 讀取button2的狀態
if (buttonState1 == HIGH ) {
  digitalWrite(ledPin1,HIGH);
}
else {
  digitalWrite(ledPin1, LOW);
}
if (buttonState2 == HIGH) {
  digitalWrite(ledPin2,HIGH);
}
 else{
  digitalWrite(ledPin2, LOW);
}
}

