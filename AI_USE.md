AI used : Claude.ai

Prompt 1:
Here is my Python program. Build a simple, mobile-friendly web page that does exactly the same thing. Keep every rule, number and condition from my code the same. Don't add new features.

# Brief:Quiz game 
# What the program does:Asks five questions on a CS 111 topic, one after another, gives feedback on each answer, and prints the final score with a message based on it.

# Score is currently at 0. Both a description and a notice are printed out for the user to read and take note of.
score = 0

print("These 5 questions are based on the Artificial Intelligence topic of Introduction to Computing and Information Systems")

print("Every answer must be in CAPITAL LETTERS and must be spelt correctly!")

# First Question has 5 possible answers. If one of the 5 is selected, than the score gets +1 added to it and a positive comment, else no +1 is added and a negative coment is given.
Question_1 = input("Question 1: Name 1 of the 5 elements of a good prompt? ")

if (Question_1 == 'ROLE') or (Question_1 == 'TASK') or (Question_1 == 'CONTEXT') or (Question_1 == 'OUTPUT FORMAT') or (Question_1 == 'CONSTRAINT'):

    score = score + 1
    
    print("Correct Answer. Element chosen is one of the 5.") 
    
else:

    print("Wrong Answer. Element chosen isn't one of the 5.")

# Second Question is either Y/N. Choosing Y add another +1 and positive comment, choosing N just gives a negative comment.

Question_2 = input("Question 2: Narrow AI is different from AGI due to it focusing on one task. Y/N? ")

if (Question_2 == 'Y'): 

    score = score + 1
    
    print("Correct Answer. Narrow AI learned capabilities focuses on one task domain.")
    
else:

    print("Wrong Answer. Narrow AI does focus on one task.") 

# Third Question has only one answer. If not written, then no score are awarded and a negative comment is given else a score and positive comment are given.

Question_3 = input("Question 3: In applications that use AI, what is the name of the system that helps in recommendation? ")

if (Question_3 == 'PREDICTIVE TEXT'): 

    score = score + 1
    
    print("Correct Answer. That is its name") 
    
else:

    print("Wrong Answer. That is not the name.") 

# Fourth Question follows a sequence. If the correct sequence is written, then a score and positive comment are given or just a negative score.

Question_4 = input("Question 4: AI systems goes through four sequences to turn information into useful output: COLLECTION, PATTERN RECOGNITION, PREDICTIONS AND ")

if (Question_4 == 'FEEDBACK'):

    score = score + 1
    
    print("Correct Answer. That is its name.") 
    
else:

    print("Wrong Answer. That is not its name.") 
    
# Fifth Question is either TRUE/FALSE. Choosing FALSE add another +1 and positive comment, choosing TRUE just gives a negative comment.

Question_5 = input("Question 5: The best AI systems the ones with the highest accuracy? TRUE/FALSE ")

if (Question_5 == 'FALSE'): 

    score = score + 1
    
    print("Correct Answer. Other factors like fairness, accountablilty, etc play a part in the decision making.") 
    
else:

    print("Wrong Answer. There are other factors that can determine a systems accuracy.")

# Once all questions are answered, the final score is given as the current score out of 5 and depending on the score, there are three possible comments you can get.

print("Final score is", score, "out of 5") 

if score == 5:

    print("You got everything corect. Great work!")
    
elif (score > 0) and (score < 5):

    print("Good job, but you can do better than this.")   
    
else:   

    print("You got everything wrong. Try again with your new understanding!")
    
What it changed: Added nothing beyond what the program does, so there's no restart button. Refresh the page to play again.

Prompt 2:
Can you now improve on these aspects of the web page: colours, layout, a clearer error message

What it changed: Updated the same page with the changes below (Colours, Layout and a Clearer error message). The quiz rules, answers, scoring and original messages are untouched.

Prompt 3:
Now can you turn this into a fully finished app/web page with a shareable link

What it changed: Your quiz is already live as a hosted web page, and I've made it a bit more finished by adding a "Play again" button on the final score card.

Prompt 4:
Optional challenge: Run my actual Python code in the browser using PyScript, instead of rewriting it.

What it changed: Built a PyScript version, but it can't run on the shareable claude.ai link, and hasn't been tested.

Prompt 5:
Can you correct some of the "off sounding" spellings, pronunciations and sentences in the code/web page/app.

What it changed: Fixed the wording in both the live web page (same link as before) and the PyScript file (ai-quiz-pyscript.html). The correct answers, scoring and all the rules are unchanged.

Prompt 6:
Can I get a new, updated link that has all the changes implemented

What it changed: Updated the page in place each time, including the spelling and wording fixes.
