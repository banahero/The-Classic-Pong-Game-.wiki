# The pong header file i used!
I used this pong library in the beginning of my program to get an idea of how to program my led matrix with the pong game.

/*
 * Pong.hpp
 *
 *  Created on: Jan 28, 2016
 *      Author: Matteo Rotundo
 */

#ifndef PONG_HPP_
#define PONG_HPP_


/* Starting position for the Vaus */
#define Pad_yL 11
#define Pad_yR 17
#define Pad1X 1
#define Pad2X 30

/* Rows&Columns for the Matrix */
#define RMATRIX 32
#define CMATRIX 32




#define NOTEST

extern unsigned char t_ball;
extern unsigned char t_pad1;
extern unsigned char t_pad2;

// Constants and library for TESTING

#ifdef TEST

#include "Test/MockMatrix.hpp" // Test library

#define BLUE 0, 0, 7
#define BLACK 0, 0, 0


#endif

// Libraries for the application

#ifdef NOTEST

#include <Adafruit_GFX.h>   // Core graphics library
#include <RGBmatrixPanel.h> // Hardware-specific library


#endif


typedef enum DirectionPad{LEFT, RIGHT} DirectionPad;
typedef enum DirectionBall{NL, N, NR, SL, S, SR} DirectionBall;



class Pad {
public:
  unsigned char lastL, lastR; // y coordinates
  unsigned char x;  // coordinate x
  void movePad(DirectionPad);
  Pad(int coordx);
};

class Ball {
public:
	unsigned char x, y;
	DirectionBall dirB;
	Ball();
};

class MapGame {

#ifdef TEST
public:
  RGBmatrixPanel matrix;
#endif

public:
  Pad pad1 = Pad(1);
  Pad pad2 = Pad(30);
  Ball ball;

  void checkDirBall();
  void invertDirBall();
  void movePad1(DirectionPad dirV);
  void movePad2(DirectionPad dirV);
  void moveBall();
  void shotShore();
  bool checkImpactPad1(int x, int y);
  bool checkImpactPad2(int x, int y);
  void modBallDirImpact(int x, int y);
  void modBallDirImpact2(int x, int y);
  bool checkImpactWall(int x, int y);

  void displayVaus();

};
#endif /* PONG_HPP_ */

// These is where i defined the Color i want to use i used the color black as my default backgound since the matrix is black. The color blue is used for my paddles, and red is to keep my score and green is the ball of the Led matrix.

#define BLUE 0, 0, 7
#define BLACK 0, 0, 0
#define RED 7, 0, 0
#define GREEN 0, 7, 0
#define WHITE 255, 255, 255

// Constants for the matrix for matrix.

#define CLK 8  
#define OE  9
#define LAT 10
#define A   A0
#define B   A1
#define C   A2
#define D   A3

These are where i defined my buttons for the 4 push buttons.
const uint8_t BLEFT1 = 12;
const uint8_t BRIGHT1 = 13;
const uint8_t BLEFT2 = A4;
const uint8_t BRIGHT2 = A5;

// This is where i defined how many points for winning the match 
#define FINALSCORE 5
// This  Acceleration for the paddle after a button press, this part i got form a github example.
#define ACCEL 5
// Maximum period of a paddle
#define TPAD_MAX 60
// Minimum period of a paddle
#define TPAD_MIN 30

// Actual and old Points of every player
unsigned char points_p1 = 0;
unsigned char points_p2 = 0;
unsigned char oldpoints_p1 = 0; 
unsigned char oldpoints_p2 = 0;


// Last direction of each pad
DirectionPad last_action1;
DirectionPad last_action2;


/* This function prints on screen the introduction of the game
 */

void intro() {

    matrix.setCursor(5, 9); 
    matrix.setTextSize(1);    
    matrix.setTextColor(matrix.Color333(WHITE));
    matrix.print('P');
    matrix.print('O');
    matrix.print('N');
    matrix.print('G');
    matrix.setCursor(5, 18);   // start at top left, with one pixel of spacing
    matrix.print('G');
    matrix.print('A');
    matrix.print('M');
    matrix.print('E');
    
    delay(3000);

    for (int i=0; i<RMATRIX; i++) // This is what loops to get the Pong Game every single time the reset button is pressed.
        for(int j=0; j<CMATRIX; j++)
            matrix.drawPixel(i, j, matrix.Color333(RED)); 
}

/* This function prints on screen the points of the players. 
 * It erases the points screen only when it's needed in order 
 * to avoid blinking.
 */

void showPoints() 
{
  matrix.setCursor(5, 0); 
  matrix.setTextSize(1);    
  matrix.setTextColor(matrix.Color333(GREEN));
  switch(points_p1) {
    case 0:
      matrix.print('0');
        break;
    case 1:
      if (oldpoints_p1 != points_p1) {
          matrix.setCursor(5, 0); 
          matrix.setTextColor(matrix.Color333(BLACK));
          matrix.print('0');
          oldpoints_p1 = points_p1; 
      }
      matrix.setTextColor(matrix.Color333(GREEN));
      matrix.setCursor(5, 0); 
      matrix.print('1');
        break;
    case 2:
    if (oldpoints_p1 != points_p1) {
          matrix.setCursor(5, 0); 
          matrix.setTextColor(matrix.Color333(BLACK));
          matrix.print('1'); 
          oldpoints_p1 = points_p1;
      }
      matrix.setCursor(5, 0); 
      matrix.setTextColor(matrix.Color333(GREEN));
      matrix.print('2');
        break;
    case 3:
   
      if (oldpoints_p1 != points_p1) {
          matrix.setCursor(5, 0); 
          matrix.setTextColor(matrix.Color333(BLACK));
          matrix.print('2');
          oldpoints_p1 = points_p1; 
      }
      matrix.setCursor(5, 0); 
      matrix.setTextColor(matrix.Color333(GREEN));
      matrix.print('3');
        break;
     case 4:
     
    if (oldpoints_p1 != points_p1) {
          matrix.setCursor(5, 0); 
          matrix.setTextColor(matrix.Color333(BLACK));
          matrix.print('3'); 
          oldpoints_p1 = points_p1;
      }
      matrix.setCursor(5, 0); 
      matrix.setTextColor(matrix.Color333(GREEN));
      matrix.print('4');
     break;

    case 5:  
    if (oldpoints_p1 != points_p1) {
          matrix.setCursor(5, 0); 
          matrix.setTextColor(matrix.Color333(BLACK));
          matrix.print('4'); 
          oldpoints_p1 = points_p1;
      }
      matrix.setCursor(5, 0); 
      matrix.setTextColor(matrix.Color333(GREEN));
        matrix.print('5');
         break;
  }

  matrix.setCursor(20, 0); 

  switch(points_p2) {
    case 0:
      matrix.print('0');
        break;
    case 1:
      if (oldpoints_p2 != points_p2) {
          matrix.setCursor(20, 0); 
          matrix.setTextColor(matrix.Color333(BLACK));
          matrix.print('0');
          oldpoints_p2 = points_p2; 
      }
      matrix.setTextColor(matrix.Color333(GREEN));
      matrix.setCursor(20, 0); 
      matrix.print('1');
        break;
    case 2:
    
    if (oldpoints_p2 != points_p2) {
          matrix.setCursor(20, 0); 
          matrix.setTextColor(matrix.Color333(BLACK));
          matrix.print('1'); 
          oldpoints_p2 = points_p2;
      }
      matrix.setCursor(20, 0); 
      matrix.setTextColor(matrix.Color333(GREEN));
      matrix.print('2');
        break;
    case 3:
   
      if (oldpoints_p2 != points_p2) {
          matrix.setCursor(20, 0); 
          matrix.setTextColor(matrix.Color333(BLACK));
          matrix.print('2');
          oldpoints_p2 = points_p2; 
      }
      matrix.setCursor(20, 0); 
      matrix.setTextColor(matrix.Color333(GREEN));
      matrix.print('3');
        break;
     case 4:
     
       if (oldpoints_p2 != points_p2) {
          matrix.setCursor(20, 0);
          matrix.setTextColor(matrix.Color333(BLACK));
          matrix.print('3'); 
          oldpoints_p2 = points_p2;
      }
      matrix.setCursor(20, 0); 
      matrix.setTextColor(matrix.Color333(GREEN));
      matrix.print('4');
     break;

    case 5:  
    if (oldpoints_p2 != points_p2) {
          matrix.setCursor(20, 0); 
          matrix.setTextColor(matrix.Color333(BLACK));
          matrix.print('4'); 
          oldpoints_p2 = points_p2;
      }
      matrix.setCursor(20, 0); 
      matrix.setTextColor(matrix.Color333(GREEN));
        matrix.print('5');
         break;
  }

}

/* This function ends the game. It shows points and the screen of the winner. 
 * Then it blocks forever.
 *
 */
void endGame()
{    
     showPoints();
     matrix.setCursor(10, 9);  
     matrix.setTextSize(1);    
     matrix.setTextColor(matrix.Color333(WHITE));
    if (points_p1 == FINALSCORE) {
       matrix.print('P');
       matrix.print('1');
       matrix.setCursor(5, 18);   
       matrix.print('W');
       matrix.print('I');
       matrix.print('N');
       matrix.print('S');
     }
     else if(points_p2 == FINALSCORE) {
       matrix.print('P');
       matrix.print('2');
       matrix.setCursor(5, 18);   
       matrix.print('W');
       matrix.print('I');
       matrix.print('N');
       matrix.print('S');
     }
   while(1);
}
/* It's the manager of the screen. It does not use the delay in
 * order to make the system more responsive. Like a timeline scheduling
 * every 50 ms it does a polling on the buttons and eventually executes
 * the selected action.
 * And every 35 ms it updates the movement of the ball.
 * 
 * 
 */
 
class GraphicHandler {

public:
  void drawPad1() {
      matrix.drawLine(mg.pad1.x, mg.pad1.lastL, mg.pad1.x, 
          mg.pad1.lastR, matrix.Color333(BLUE));
  }
   void drawPad2() {
      matrix.drawLine(mg.pad2.x, mg.pad2.lastL, mg.pad2.x, 
          mg.pad2.lastR, matrix.Color333(BLUE));
  }
  void deletePad1() {
      matrix.drawLine(mg.pad1.x, mg.pad1 .lastL, mg.pad1.x, 
          mg.pad1.lastR, matrix.Color333(BLACK));
  }

  void deletePad2() {
      matrix.drawLine(mg.pad2.x, mg.pad2.lastL, mg.pad2.x, 
          mg.pad2.lastR, matrix.Color333(BLACK));
  }
  void buttonsActionP1()
  {  
    int ledstate0 = digitalRead(BLEFT1);
    int ledstate1 = digitalRead(BRIGHT1);
    
    if (ledstate0 == HIGH) {
        deletePad1();
        mg.movePad1(LEFT);
        drawPad1();
        // If the Direction is the same of the last
        // then acceleration
        if (last_action1 == LEFT) {
           if (t_pad1 > TPAD_MIN)
           t_pad1 -= ACCEL;
        }
        else t_pad1 = TPAD_MAX;
        last_action1 = LEFT;
    }   
    if (ledstate1 == HIGH) {
        deletePad1();
        mg.movePad1(RIGHT);
        drawPad1();
        if (last_action1 == RIGHT) {
          if (t_pad1 > TPAD_MIN)
            t_pad1 -= ACCEL;
        }    
        else t_pad1 = TPAD_MAX;
        last_action1 = RIGHT;
    }
    // If there's no button press, then deceleration 
     if (ledstate0 == LOW && ledstate1 == LOW)
            if(t_pad1 < TPAD_MAX)
              t_pad1 = TPAD_MAX;
    
      
  }

  void buttonsActionP2() 
  {
    // BLEFT2 and BRIGHT2 are low sensitive
    int ledstate3 = digitalRead(BLEFT2);
    int ledstate2 = digitalRead(BRIGHT2);
  
    if (ledstate3 == HIGH) {
        deletePad2();
        mg.movePad2(LEFT);
        drawPad2();
        // If there's no change of direction
        // then acceleration
        if (last_action2 == LEFT ) {
           if (t_pad2 > TPAD_MIN)
           t_pad2 -= ACCEL;
        }
        else t_pad2 = TPAD_MAX;
        last_action2 = LEFT;
     
    }
    
    if (ledstate2 == HIGH) { 
        deletePad2();
        mg.movePad2(RIGHT);
        drawPad2();
         if (last_action2 == RIGHT) {
          if (t_pad2 > TPAD_MIN)
            t_pad2 -= ACCEL;
        }    
        else t_pad2 = TPAD_MAX;
        last_action2 = RIGHT;
    }
    // If there's no button press, then deceleration 
      if (ledstate2 == LOW && ledstate3 == LOW)
            if(t_pad2 < TPAD_MAX)
              t_pad2 = TPAD_MAX;
      
  }
// This timer part i got it from an example code on GitHub from the Matteo Rotundo pong example i used this to increase the pace of the ball when the paddle hit is in a different direction 
 
**__void update()__** 
  **__{ __**
    **__unsigned long currentMillis;   __**
    **__unsigned long previousMillis1 = 0;__**
    **__unsigned long previousMillis2 = 0;__**
    **__unsigned long previousMillis3 = 0;__**


    **__while(1) {__**
  
    **__currentMillis = millis();__**

    **__// Every t_pad1 handling PAD1__**
    **__if ((currentMillis - previousMillis1) >= t_pad1) {__**
         **__previousMillis1 = currentMillis;__**
         **__buttonsActionP1();__**

    **__}__**
    **__// Every t_pad2 handling PAD2__**
    **__if ((currentMillis - previousMillis2) >= t_pad2) {     __**
         **__previousMillis2 = currentMillis; __**
         **__buttonsActionP2();__**
    **__}__**
    **__// Every t_ball moving the ball__**
    **__if ((currentMillis - previousMillis3) >= t_ball) {__**
        **__previousMillis3 = currentMillis;__**
        **__matrix.drawPixel(mg.ball.x, mg.ball.y, __**
            **__matrix.Color333(BLACK));__**
        
        **__if (mg.ball.x == 1 && mg.ball.y >= mg.pad1.lastL __**
            **__&& mg.ball.y <= mg.pad1.lastR)__**
            **__drawPad1();__**
        **__else if(mg.ball.x == 30 && mg.ball.y >= mg.pad1.lastL __**
            **__&& mg.ball.y <= mg.pad1.lastR)__**
            **__drawPad2();__**
        
        **__mg.moveBall();__**
        **__matrix.drawPixel(mg.ball.x, mg.ball.y, __**
            **__matrix.Color333(RED));__**
     
     **__// Eventually increasing __**
     **__if (mg.ball.x == 0) __**
        **__points_p2++;__**
      **__else if(mg.ball.x == 31)__**
        **__points_p1++;__**

      if( points_p1 == FINALSCORE || points_p2 == FINALSCORE)
         endGame();

     showPoints();
     
    }
    }
   
  }
};


void setup()
{   
  // For A Random Start 
    randomSeed(analogRead(0));
    int randn = random(10);
    
    pinMode(BLEFT1, INPUT);
    pinMode(BRIGHT1, INPUT);
    pinMode(BLEFT2, INPUT);
    pinMode(BRIGHT2, INPUT);
    
    matrix.begin();
  
 
  
    //intro();
    // Draw Paddle1
    matrix.drawLine(mg.pad1.x, mg.pad1.lastL, mg.pad1.x, 
        mg.pad1.lastR,matrix.Color333(BLUE));

    // Draw Paddle2
    matrix.drawLine(mg.pad2.x, mg.pad2.lastL, mg.pad2.x, 
       mg.pad2.lastR,matrix.Color333(BLUE));

    if (randn < 5)
      // Draw Ball
      matrix.drawPixel(mg.ball.x, mg.ball.y, 
          matrix.Color333(RED));
      else {
        mg.ball.x = 30;
        matrix.drawPixel(mg.ball.x, mg.ball.y, 
             matrix.Color333(RED));
        mg.ball.dirB = S;
      }
}

GraphicHandler gh;

void loop() 
{
    gh.update();

 
}



