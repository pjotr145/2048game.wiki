# Welcome to the 2048game wiki!
In this project I will try to recreate the game 2048 and try solving it with some different neural networks.

## The game 2048
if you don't know the game check https://2048game.com/

Since I'm using a dvorak keyboard and the game will not really be meant to be play manually the settings for this are probably not optimal.
Instead of using the arrow-key the "AWSD"-keys are used but since I am working on a dvorak keyboard that translates to the "a,oe"-keys used in the manually playing mode. I didn't want to spend to much time on this so after every move you will have to use "enter".   ;-)

I could be programmed shorter but since it will be used with Neural Networks I decided to code every move separately instead of coding one move and then rotating the board, do that move and than rotating the board back.

## Neural Networks
I have plans (oh so many) for possibly three different strategies.
1. Supervised learning. Using the NN from the book by Tariq Rashid - Making your own neural network. Try and generate "random" games that reach for example 265 as the highest field. Create maybe several thousands of those game-plays and use those to train the network. And then repeat with a higher max field. Not sure if this will work but interesting enough to try
2. Try creating a Reinforced Learning Neural Network. This is new to me so will need some study before implementing it.
3. Genetic algorithm and a neural network. Using a GA to create a lot of different NN's and then try to solve 2048. Interesting to see how GA's should be implemented with NN's. Is cross-over usefull? should the depth of the network also be a variable? 

Maybe using a library like tensorflow will be needed but first try will be with the 1 hidden layer network from the book by Tariq Rashid.

Lots of ideas so little time. Time will tell if all three options will be implemented.
