So, I ran into a few problems with my code. All of these I have fixed already.

Problem 1:
My questions didn't show up on the screen. (Refer to lines 40 - 41)

The code looked like this:
for i in range(len(questionlist)):
    answer = (questionlist[i])
    if answer.lower() == answer_list[i].lower():
        score += 10
        print("Congrats!, \n You got some more points! \n Your score is now {}".format(score))

Fix:
It appears I had forgotten to make the user be able to answer the questions. So it skipped the questions, and just printed the success and failure message. The code that fixed it looked like: 
answer = input(questionlist[i])

Problem 2:
I wasn't sure how to make my multi choice answers go down in a print statement without pressing Enter:

What I expected to happen:
A:
B:

Fix:
I learnt what \n was and how it worked. That was very helpful. I added it at the start of the questions and at the beginning of a new answer

New code:
A: \n B: #\n allows the code to ignore the space and make a new line without having to actually make a new line

Problem 3:
I wasn't really sure how to clear my screen and pause the program.

My display box was just a big mess

Fix: 
Mr. McGuire taught me that importing OS and Time allowed me to both pause my program (Time) and clear the screen (OS)

time.sleep(1) # Wait one second
os.system('clear') # Clears the screen

Problem 4:
I added in a piece of code saying whether or not you failed or pass. However for some reason, whenever I failed I didn't get my else message. It just printed the pass message. Turns out, I forgot to say else.

The code looked a little something like this:

if score = 60:
   print("Congrats! You did a very good job and appear to know more than the average human when it comes to Dusky Dolphins!") print("To think I had such high hopes for you... No matter, perhaps you should study more.")

fix:
else:
   print("To think I had such high hopes for you... No matter, perhaps you should study more.")


Problem 5:

I added a max character input with my username, but it didn't work.

The code looked a little something like this:
name = input_with_limit("Enter your name (max 10 characters): ", 10)
print(Name:, name)

fix:
print("Name:", name)
