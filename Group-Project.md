## Golf Info

Read https://en.wikipedia.org/wiki/Golf for more information about GOLF. Below is the example of the golf scorecard.

![Golf Score card](https://github.com/zhamri/A201-STIA1113-Programming-1/blob/main/images/Golf-ScoreCard.jpg)

1. Each scorecard can be used to record the result of __SIX (6)__ players. 
1. A, B, C, D, E and F are representing the golfers' name (players' name).
1. UUM has 18 HOLES and every HOLE has different PAR value. The total PAR value is 72.
1. Handicap is the expertise level of a golfer. The highest handicap is 24 and the lowest handicap is 0. Better players are those with the lowest handicaps.

## Instruction

Write a Java program:
1. To store __SIX (6)__ golfer names as player A, B, C, D, E, and F. A to F can be called as Golfer_Id.
1. To store the Handicap number for each golfer.
1. To store the Golfer_Id, HOLE_No, and the Golfer_score for each hole.
1. To calculate the total_score for each golfer based on the finished hole.
1. To calculate the Netscore for each golfer (Netscore = total_score - Handicap).
1. To display the winner of the game based on the lowest Netscore.

Your application should also fulfil the following requirements.
1. Menu
1. Prompt user to enter an input
1. Using selection statement
1. Using repetition statement
1. Using array
1. Using method
1. Check the valid and invalid input


## Example of the output

```java
************************************************************************
                    Welcome to Golf Scoring System     
************************************************************************

Enter the name of Player-A: zhamri
Enter the handicap of Player-A: 24
 
Enter the name of Player-B: fikri
Enter the handicap of Player-B: 20
 
Enter the name of Player-C: muqri
Enter the handicap of Player-C: 15
 
Enter the name of Player-D: zikri
Enter the handicap of Player-D: 222
Handicap cannot higher than 24 or lower than 0.
Enter the handicap of Player-D: 22
 
Enter the name of Player-E: adan
Enter the handicap of Player-E: 11
 
Enter the name of Player-F: zaim
Enter the handicap of Player-F: 8
 
 
Enter the scores of Player-A : zhamri              
Hole-1 (5): 7
Hole-2 (4): 6
Hole-3 (4): 7
Hole-4 (4): 7
Hole-5 (5): 8
Hole-6 (3): 4
Hole-7 (4): 6
Hole-8 (3): 5
Hole-9 (4): 6
Hole-10(4): 7
Hole-11(4): 9
Hole-12(3): 4
Hole-13(5): 8
Hole-14(3): 4
Hole-15(4): 6
Hole-16(4): 5
Hole-17(5): 8
Hole-18(4): 7
 
Enter the scores of Player-B : fikri               
Hole-1 (5): 6
Hole-2 (4): 5
Hole-3 (4): 6
Hole-4 (4): 5
Hole-5 (5): 7
Hole-6 (3): 3
Hole-7 (4): 4
Hole-8 (3): 3
Hole-9 (4): 5
Hole-10(4): 6
Hole-11(4): 5
Hole-12(3): 3
Hole-13(5): 6
Hole-14(3): 4
Hole-15(4): 4
Hole-16(4): 4
Hole-17(5): 6
Hole-18(4): 5
 
Enter the scores of Player-C : muqri               
Hole-1 (5): 9
Hole-2 (4): 6
Hole-3 (4): 6
Hole-4 (4): 7
Hole-5 (5): 6
Hole-6 (3): 4
Hole-7 (4): 7
Hole-8 (3): 4
Hole-9 (4): 5
Hole-10(4): 6
Hole-11(4): 5
Hole-12(3): 3
Hole-13(5): 8
Hole-14(3): -7
Score cannot lower than 0.
Hole-14(3): 7
Hole-15(4): 4
Hole-16(4): 5
Hole-17(5): 7
Hole-18(4): 6
 
Enter the scores of Player-D : zikri               
Hole-1 (5): 5
Hole-2 (4): 5
Hole-3 (4): 5
Hole-4 (4): 4
Hole-5 (5): 6
Hole-6 (3): 3
Hole-7 (4): 4
Hole-8 (3): 3
Hole-9 (4): -6
Score cannot lower than 0.
Hole-9 (4): 6
Hole-10(4): 5
Hole-11(4): 6
Hole-12(3): 3
Hole-13(5): 6
Hole-14(3): 3
Hole-15(4): 4
Hole-16(4): 4
Hole-17(5): 6
Hole-18(4): 4
 
Enter the scores of Player-E : adan                
Hole-1 (5): 5
Hole-2 (4): 4
Hole-3 (4): 4
Hole-4 (4): 4
Hole-5 (5): 4
Hole-6 (3): 2
Hole-7 (4): 4
Hole-8 (3): 3
Hole-9 (4): 5
Hole-10(4): 3
Hole-11(4): 4
Hole-12(3): 3
Hole-13(5): 5
Hole-14(3): 3
Hole-15(4): 5
Hole-16(4): 3
Hole-17(5): 5
Hole-18(4): 7
 
Enter the scores of Player-F : zaim                
Hole-1 (5): 5
Hole-2 (4): 4
Hole-3 (4): 4
Hole-4 (4): 3
Hole-5 (5): 6
Hole-6 (3): 3
Hole-7 (4): 4
Hole-8 (3): 3
Hole-9 (4): 4
Hole-10(4): 4
Hole-11(4): 4
Hole-12(3): 3
Hole-13(5): 7
Hole-14(3): 4
Hole-15(4): 4
Hole-16(4): 4
Hole-17(5): 4
Hole-18(4): 5
 
Player-A zhamri                        
Player-B fikri                         
Player-C muqri                         
Player-D zikri                         
Player-E adan                          
Player-F zaim                          
 
 Hole  Par  Player-A  Player-B  Player-C  Player-D  Player-E  Player-F
------------------------------------------------------------------------
    1    5         7         6         9         5         5         5
    2    4         6         5         6         5         4         4
    3    4         7         6         6         5         4         4
    4    4         7         5         7         4         4         3
    5    5         8         7         6         6         4         6
    6    3         4         3         4         3         2         3
    7    4         6         4         7         4         4         4
    8    3         5         3         4         3         3         3
    9    4         6         5         5         6         5         4
   10    4         7         6         6         5         3         4
   11    4         9         5         5         6         4         4
   12    3         4         3         3         3         3         3
   13    5         8         6         8         6         5         7
   14    3         4         4         7         3         3         4
   15    4         6         4         4         4         5         4
   16    4         5         4         5         4         3         4
   17    5         8         6         7         6         5         4
   18    4         7         5         6         4         7         5
Total   72       114        87       105        82        73        75
------------------------------------------------------------------------
Handicap          24        20        15        22        11         8
------------------------------------------------------------------------
NetScore          90        67        90        60        62        67
------------------------------------------------------------------------
Winner is Player-D: zikri

************************************************************************
                             Thank You               
************************************************************************

```