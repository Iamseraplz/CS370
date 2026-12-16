# CS 370 | Pirate Intelligent Agent

## What I worked on

For this project, I used deep Q-learning to teach a pirate to find treasure in a maze. The starter code included the maze, the rules for moving around it, the neural network, and the functions for testing the pirate. I was also given the experience replay class and an outline for the training function, `qtrain()`.

I wrote the loop that starts the pirate in a random open spot and lets it either try a random legal move or pick the move the network thinks will work best. After each move, I saved what happened, including the reward and whether the game ended. I used batches of those saved experiences to train the network and updated the target network every 50 games.

## How I approach a problem

The first time I saw a 100% win rate in the training log, the pirate still had quite a bit of training left to do. At epoch 283, it had won its last 32 games. It took until epoch 536 to pass the check that tested every valid starting position. With random starting spots, the pirate could win 32 games in a row and still miss a spot it struggled with.

That gap is a good example of how I approach a problem. I start by figuring out what I need the program to do, break it into smaller pieces, and test each one. When a result looks good, I also want to know what the test actually covered. In this case, the question was whether the pirate could find the treasure from anywhere in the maze.

## Why the work matters

I think a big part of computer science is taking something that sounds simple and figuring out how to get a computer to do it reliably. Even "find the treasure" meant deciding what the pirate could see, what moves it could make, and how it would learn from a bad move. Those decisions matter because people depend on software to work in situations the developer might never have thought to try.

## My ethical responsibilities

If a pirate gets stuck in a maze, the worst thing that happens is it loses a game. If a hiring system keeps screening out qualified people, someone could lose out on a job without ever knowing why. A high overall accuracy score could easily hide that problem.

I have a responsibility to protect the information people share, check who is being affected by errors, and give users a way to question a decision. I also owe the organization an honest explanation of what I tested, where the system failed, and what I still don't know. I wouldn't want someone making a decision about releasing software based on a 100% score without knowing what that number means.

## Running the notebook

The notebook uses the course files `TreasureMaze.py`, `GameExperience.py`, and `requirements.txt`. Place them alongside the notebook and run the cells in order in Jupyter. The results above come from my original training run. Random starting positions and moves can change the results on another run.
