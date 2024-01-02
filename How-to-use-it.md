# Installation

These instructions assume that you have Python installed on your machine.


## Clone the repository

Clone the repository to your local machine using the following command:

~~~ zsh
git clone https://github.com/OndrejDudacek/Cellular-automata.git
~~~


## Navigate to the Directory

Change your working directory to the project directory:

~~~ zsh
cd Cellular-automata
~~~


## Install all dependencies

Make sure you have the necessary dependencies installed. You can install them using:

~~~ zsh
pip install pygame numpy
~~~



# Running the App

Execute the main script to launch the app:

~~~ zsh
python main.py
~~~



# Controls and functions


## Main page

You can choose between the Game of Life and Elementary Cellular Automaton using the provided buttons.

To exit the app, click the exit button or press the close button on the window.


## Game of Life

Use the mouse to click on cells to toggle their state.

Press the **SPACEBAR** to toggle the simulation on or off.

Press the **UP** or **DOWN ARROW** to change the simulation speed.

Press the **C** key to clear the current generation.

Press the **R** key to randomize the current generation.

Press the **1** key to load the initial state of the R-pentomino.

Press the **2** key to load the initial state of the Gosper glider gun.

Press the **3** key to load the initial state of an example pattern.


## Elementary CA

For Elementary Cellular Automaton, you'll be prompted to set the ruleset using the displayed input box.
Enter an integer between 0 and 255 to define the ruleset. Press 'Enter' to confirm.

Press the **SPACEBAR** to toggle the simulation on or off.

Press the **UP** or **DOWN ARROW** to change the simulation speed.

Press the **C** key to set the ruleset again.