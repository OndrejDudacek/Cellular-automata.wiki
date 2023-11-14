The app is using pygame and numpy library. Also there is implemented my own library for buttons.

# Game of Life
Game of life is divided into functions which are then called from the main function named run. Run is called from the main file.
First function is init where are inicialiazed variables used in the game.
~~~python
def __init__(self, ALIVE, BACKGROUND, GRID_WIDTH, GRID_HEIGHT, CELL_SIZE, screen):
        self.ALIVE = ALIVE
        self.BACKGROUND = BACKGROUND
        self.GRID_WIDTH = GRID_WIDTH
        self.GRID_HEIGHT = GRID_HEIGHT
        self.CELL_SIZE = CELL_SIZE
        self.screen = screen
~~~
ALIVE and BACKGROUND are colors.
Screen is `pygame.display.set_mode((GRID_WIDTH, GRID_HEIGHT))`
# Ellementary cellular automata