Before I begin, I want to lay out some definitions:

Character: a single letter
Token: This can correspond to a number of things, but in this context I am talking about a single explicit command. So `M 1.1 1.2 1.3 1.4` would be tokenized into `[M 1.1 1.2, L 1.3 1.4]`
Current: In the array of characters, this is the index of the character we are currently looking at
Consume: To do something with the current character, and then move onto the next character.

# Tokenizer Documentation (15 Minute Read): 
First, inside of initialize, we create an array of characters from the input string:
![image](https://user-images.githubusercontent.com/37567672/87618722-8ab43680-c6e8-11ea-9e86-4de18ca6698c.png)
I did this because I want to walk along that string and it feels clumsy to work with strings when doing positions. Anyways, this is rather minor. 

Here is the actual tokenizer parser, which is a very simple state machine:
![image](https://user-images.githubusercontent.com/37567672/87618641-58a2d480-c6e8-11ea-9c95-6aecfe6290b6.png)
We start out by consuming the whitespace (either adding to the current command if it is initialized (see add to command below) or discarding these characters by advancing (incrementing the current index of interest).) This is done because svgs technically allow for zero or more whitespaces at the beginning.
Here is a look inside consume whitespace:
![image](https://user-images.githubusercontent.com/37567672/87619048-47a69300-c6e9-11ea-9fcb-57cb88193eb2.png)
You will notice that consume white space is a recursive VI, and this is because of the zero or more category. We want to match everything one character at a time, which simplifies the process quite a bit.
And add to command ensures that we only add to a command that is initialized (ie no white space at the beginning of commands):
![image](https://user-images.githubusercontent.com/37567672/87619307-f21eb600-c6e9-11ea-935f-41a1024f38d3.png)
Furthermore, note that consume whitespace wont consume anything if the current command is not whitespace:
![image](https://user-images.githubusercontent.com/37567672/87619149-83415d00-c6e9-11ea-8ede-bb3487b5afdb.png)

## State: Get Command:
Jumping back out the the tokenizer, let's go inside the while loop to the first case: "Get Command". You will see that the first thing we do is check if this character is a command. According to the svg specification, there is nothing else allowed besides whitespace before the first command, so if there is something then this isnt a valid svg. Taking a look inside "Is Command?":
![image](https://user-images.githubusercontent.com/37567672/87619643-aa4c5e80-c6ea-11ea-99bc-4ecaa76ad186.png)
we can see that it is looking to see if current character matches any of the different commands using match pattern.

So lets make the assumption that this is indeed a command. Then we would set this as the command using.... "Set Command":
![image](https://user-images.githubusercontent.com/37567672/87619923-4a09ec80-c6eb-11ea-9ded-5988c8831e83.png)
This will take the current command, and if it is not empty, will add it to the list of tokens. If it is empty, then it does not get added to the list of tokens. Furthermore, it will initialize a new command string starting with the command type (moveto, lineto etc so M, L etc)
The next VI that is called if it is found to be the beginning of a command sequence is the "Get Expected Coords":
![image](https://user-images.githubusercontent.com/37567672/87620174-de744f00-c6eb-11ea-9ddc-86bf536fce8b.png)
This is fairly simple... it takes the command type and provides the associated number of coordinates.
Finally, the last VI called in this sequence is advance, which basically makes the command type character no longer the active character anymore.

Before moving onto the next state, I want to call attention to the initialization of the shift register with the number zero: this is for the coordinate count (I will add a label once I finish typing this out). Furthermore, if the character is not a command, then we produce an error which will exit the tokenizer: (error 1 is improper input, which is appropriate here)
![image](https://user-images.githubusercontent.com/37567672/87620402-740fde80-c6ec-11ea-8956-8e37dc9eac7f.png)

## State: Get Coordinate
Ok so moving onto the next state, here we are going to parse the actual coordinates (well the first one at least). This looks complicated at first, but its actually relatively simple once its explained:
![image](https://user-images.githubusercontent.com/37567672/87621293-72dfb100-c6ee-11ea-9be8-d67f0ae55c6d.png)
So the first thing we do is just read out the expected coordinates. There are a lot of different possibilites, but the only ones that are odd (as in the number 1) are Horizontal Lineto, Vertical Lineto, and close path takes zero. So they are special cases rather than the rule. Two or more numbers (and being even) is what all the other commands use, so that is what we will start with here.

The first thing that we do is we consume any whitespace that is there in between the command type and the number. Then we will also consume the sign, which is + or -.  The insides of consume sign look relatively close to those of consume whitespace:
![image](https://user-images.githubusercontent.com/37567672/87621117-11b7dd80-c6ee-11ea-9415-cb3842672208.png)
If the character is a sign, it is added to the command, we advance, then we consume any whitespace that may exist between the number and sign, even though there shouldnt be any. 

The next VI that is called is the consume coordinates. This basically will consume any values that are allowed inside a number until it gets to a value that is not allowed. This is a recursive VI like the consume whitespace VI:
![image](https://user-images.githubusercontent.com/37567672/87621383-ab7f8a80-c6ee-11ea-8c4b-ee2d3bc0e7ae.png)
Similar to the other VIs before it, it checks using match pattern if it is an allowed value. It is important to note that commas are not allowed in numbers in svg files. Only numbers like `10123.456` are allowed, not `10,123.456` . It will keep consuming until it reaches a character that is not allowed. If it is the top level call though, it will bring an error because it expects there to be a valid number. If it isnt, that just means it terminated the number for the coordinate:
(Top level = True):
![image](https://user-images.githubusercontent.com/37567672/87621713-63149c80-c6ef-11ea-9912-6bd8171fb1b5.png)
(Top level = False):
![image](https://user-images.githubusercontent.com/37567672/87621754-7d4e7a80-c6ef-11ea-9050-7396dae4d031.png)
This is also used to detect when there is an incorrect number of coordinates as a side effect.

After consume coordinates, you can see that we have a consume whitespace, consume comma, and then another consume whitespace. These are the delimiters that are allowed in between the numbers that make up the coordinate pair. You must have at least one, but you can have any number of whitespace, and the comma is optional. 
Taking a look at consume comma:
![image](https://user-images.githubusercontent.com/37567672/87621970-0c5b9280-c6f0-11ea-8e25-efa831ca0e8f.png)
at this point this should be rather self explanatory. It looks for a comma, and if it exists, it consumes it. If not, it just moves on.

Jumping back out into the state, we can then see that for 2+ characters it will repeat the consumption of the sign and the number for the second number. 