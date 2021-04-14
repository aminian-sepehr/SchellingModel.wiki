# Welcome to the SchellingModel wiki!

## to run the project you need to compile the .cpp file first.In order to do that if you are on Linux use g++ or just find a propper compiler for other operating systems.
### your input is a .txt map you want to segregate and your output is both a ppm file and a final map on the terminal.  
in order to run the program you should call the program from the terminal in the following way:


`./a.out -f "input file Address" -s "Steps" -p "required satisfaction percentage"`

-f: this flag specifies that you are about to enter the input file address.

-s(optional): this flag determines that if you need to proceed only a limited amount of steps. Based on the randomness of the model you can't be sure that it ends eventually so in complex problems I suggest that you add steps to your model.

-p(optional): this flag sets the satisfaction percentage. By default, it is set to 30 percent.
## Note: if you want to set this please enter your number like this: if you want 50.2% just enter 50.2 ( not 0.502 or 50.2% or other unknown formats.) 

for a final example I provide you with this line of code in the terminal:

`./a.out -f map2.txt -s 15 -p 48`

