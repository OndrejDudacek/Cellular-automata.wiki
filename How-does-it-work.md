The app is using pygame and numpy library. Also there is implemented my own library for buttons.

# main
Initializes Pygame and creates a screen.
Creates instances of GameOfLife and ElementaryCA classes.
Creates instances of Button class for each game and exit button.
Runs the game selected by the user or exits the program.

# Game of Life
A class representing the Game of Life.

## Attributes:
- ALIVE (tuple): A tuple representing the RGB color code for live cells.
- BACKGROUND (tuple): A tuple representing the RGB color code for dead cells.
- GRID_WIDTH (int): The width of the grid in pixels.
- GRID_HEIGHT (int): The height of the grid in pixels.
- CELL_SIZE (int): The size of each cell in pixels.
- screen (pygame.Surface): The surface to draw the game on.

## Methods
### update(currentGen): 
Updates the current generation of cells based on the rules of the Game of Life.
~~~python
def update(self, currentGen):
        nextGen = np.zeros((self.GRID_HEIGHT // self.CELL_SIZE, self.GRID_WIDTH // self.CELL_SIZE))

        for row, col in np.ndindex(currentGen.shape):
            alive = np.sum(currentGen[row-1:row+2, col-1:col+2]) - currentGen[row, col]
            
            if currentGen[row, col] == 1:
                if alive < 2 or alive > 3:
                    nextGen[row, col] = 0
                elif 2 <= alive <= 3:
                    nextGen[row, col] = 1
            else:
                if alive == 3:
                    nextGen[row, col] = 1

        return nextGen
~~~
### draw(currentGen): 
Draws the current generation of cells on the screen.
~~~python
def draw(self, currentGen):
        for row, col in np.ndindex(currentGen.shape):
                rect = pygame.Rect(col *self.CELL_SIZE, row * self.CELL_SIZE, self.CELL_SIZE, self.CELL_SIZE)
                if currentGen[row, col] == 1:
                    pygame.draw.rect(self.screen, self.ALIVE, rect)
                else:
                    pygame.draw.rect(self.screen, self.BACKGROUND, rect)
        pygame.display.update()
~~~
### run(): 
Runs the Game of Life.
~~~python
run(self):
        pygame.init()
        delay = 0.01
        currentGen = np.zeros((self.GRID_HEIGHT // self.CELL_SIZE, self.GRID_WIDTH // self.CELL_SIZE))

        self.screen.fill(self.BACKGROUND)
        self.draw(currentGen)
        
        pygame.display.set_caption("Game of Life")

        running = False

        while True:
            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    pygame.quit()
                    return

                elif event.type == pygame.KEYDOWN:
                    if event.key == pygame.K_ESCAPE:
                        return False
                    
                    if event.key == pygame.K_SPACE:
                        running = not running

                    if event.key == pygame.K_DOWN and delay > 0.00125:
                        delay = delay / 2
                    if event.key == pygame.K_UP and delay < 1.2:
                        delay = delay * 2

                    if event.key == pygame.K_c:
                        currentGen = np.zeros((self.GRID_HEIGHT // self.CELL_SIZE, self.GRID_WIDTH // self.CELL_SIZE))
                        self.draw(currentGen)
                        delay = 0.01

                    if event.key == pygame.K_r:
                        currentGen = np.random.randint(2, size=(self.GRID_HEIGHT // self.CELL_SIZE, self.GRID_WIDTH // self.CELL_SIZE))
                        self.draw(currentGen)

#                   if event.key == pygame.K_s:
#                       np.save('my_array.npy', currentGen)

                    if event.key == pygame.K_1:
                        currentGen = np.load('examples/The R-pentomino.npy')
                        self.draw(currentGen)
                    if event.key == pygame.K_2:
                        currentGen = np.load('examples/Gosper glider gun.npy')
                        self.draw(currentGen)
                    if event.key == pygame.K_3:
                        currentGen = np.load('examples/example.npy')
                        self.draw(currentGen)
                    

                if pygame.mouse.get_pressed()[0]:
                    pos = pygame.mouse.get_pos()

                    row = pos[1] // self.CELL_SIZE
                    col = pos[0] // self.CELL_SIZE

                    currentGen[row, col] = 1 - currentGen[row, col]
                    self.draw(currentGen)

            if running:
                currentGen = self.update(currentGen)
                self.draw(currentGen)
                pygame.display.update()
                time.sleep(delay)
~~~


# Elementary cellular automata
A class representing an elementary cellular automaton.

## Attributes:
- ALIVE (tuple): RGB color code for live cells.
- BACKGROUND (tuple): RGB color code for dead cells.
- GRID_WIDTH (int): Width of the grid in pixels.
- GRID_HEIGHT (int): Height of the grid in pixels.
- CELL_SIZE (int): Size of each cell in pixels.
- screen (pygame.Surface): The surface to draw the grid on.
- mainGrid (numpy.ndarray): The current state of the grid.
- currentRow (int): The current row being updated.
- ruleset (str): The ruleset for the cellular automaton.

## Methods:
### nextGen(): 
Updates the grid to the next generation based on the ruleset.
~~~python
def nextGen(self):
        nextGen = np.copy(self.mainGrid)
        ruleset_int = [int(bit) for bit in self.ruleset]

        for col in range(1, self.GRID_WIDTH // self.CELL_SIZE - 1):
            neighbourhood = str(int(self.mainGrid[self.currentRow][col-1])) + str(int(self.mainGrid[self.currentRow][col])) + str(int(self.mainGrid[self.currentRow][col+1]))
            nextGen[(self.currentRow + 1) % (self.GRID_HEIGHT // self.CELL_SIZE)][col] = ruleset_int[7 - int(neighbourhood, 2)]

        self.currentRow = (self.currentRow + 1) % (self.GRID_HEIGHT // self.CELL_SIZE)
        self.mainGrid = nextGen
~~~
### draw(): 
Draws the current state of the grid on the screen.
~~~python
def draw(self):
        for col in range(self.GRID_WIDTH // self.CELL_SIZE):
            rect = pygame.Rect(col * self.CELL_SIZE, self.currentRow * self.CELL_SIZE, self.CELL_SIZE, self.CELL_SIZE)
            if self.mainGrid[self.currentRow][col] == 1:
                pygame.draw.rect(self.screen, self.ALIVE, rect)
            else:
                pygame.draw.rect(self.screen, self.BACKGROUND, rect)
        pygame.display.update()
~~~
### drawStart(): 
Draws the initial state of the grid on the screen.
~~~python
def drawStart(self):
        self.mainGrid = np.zeros((self.GRID_HEIGHT // self.CELL_SIZE, self.GRID_WIDTH // self.CELL_SIZE))
        self.mainGrid[0, self.GRID_WIDTH // self.CELL_SIZE // 2] = 1
        self.currentRow = 0

        for row, col in np.ndindex(self.mainGrid.shape):
            rect = pygame.Rect(col * self.CELL_SIZE, row * self.CELL_SIZE, self.CELL_SIZE, self.CELL_SIZE)
            if self.mainGrid[row][col] == 1:
                pygame.draw.rect(self.screen, self.ALIVE, rect)
            else:
                pygame.draw.rect(self.screen, self.BACKGROUND, rect)
        pygame.display.update()
~~~
### setRuleset(): 
Allows the user to set the ruleset for the cellular automaton.
~~~python
def setRuleset(self):
        font = pygame.font.Font(None, 60)
        user_text = ''
        input_rect = pygame.Rect(self.GRID_WIDTH // 2 - 70 // 2, self.GRID_HEIGHT // 2 - 32 // 2, 160, 70)        
        color = pygame.Color(60, 60, 60)

        while True:
            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    pygame.quit()
                    exit()

                if event.type == pygame.KEYDOWN:
                    if event.key == pygame.K_ESCAPE:
                        return False
                    if event.key == pygame.K_RETURN:
                        self.ruleset = format(int(user_text), '08b')[-8:]
                        print(self.ruleset)
                        return
                    elif event.key == pygame.K_BACKSPACE:
                        user_text = user_text[:-1]
                    else:
                        if event.unicode.isdigit() and int(user_text + event.unicode) < 256:
                            user_text += event.unicode

            self.screen.fill(self.BACKGROUND)
            pygame.draw.rect(self.screen, color, input_rect)

            text_surface = font.render(user_text, True, (255, 255, 255))  
            self.screen.blit(text_surface, (input_rect.x + 10, input_rect.y + 10))

            input_rect = pygame.Rect(self.GRID_WIDTH // 2 - (72 + 20) // 2, self.GRID_HEIGHT // 2 - (41 + 20) // 2, 72 + 20, 41 +20)
            pygame.display.update()
~~~
### run(): 
Runs the cellular automaton.
~~~python
def run(self):
        pygame.init()
        delay = 0.01
        running = False
        
        pygame.display.set_caption("Elementary Ca")
        if self.setRuleset() == False:
            return False
        self.drawStart()
        while True:
            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    pygame.quit()
    
                elif event.type == pygame.KEYDOWN:
                    if event.key == pygame.K_ESCAPE:
                        return False
                    
                    if event.key == pygame.K_SPACE:
                        running = not running

                    if event.key == pygame.K_c:
                        self.setRuleset()
                        self.drawStart()
    
                    if event.key == pygame.K_DOWN and delay > 0.00125:
                        delay = delay / 2
                    if event.key == pygame.K_UP and delay < 1.2:
                        delay = delay * 2
            
            if running:
                self.nextGen()
                self.draw()
            
            time.sleep(delay)
~~~

# Buttons
A class to represent a button in a Pygame GUI.

## Atributes
- x (int): The x-coordinate of the button's center.
- y (int): The y-coordinate of the button's center.
- image (str): The filepath to the image to be displayed on the button.
- image_hover (str): The filepath to the image to be displayed on the button when the mouse hovers over it.
- clicked (bool): Whether or not the button has been clicked.

## Methods
### draw(surface): 
Draws the button on the given Pygame surface and returns whether or not the button has been clicked.
~~~python
def draw(self, surface):
		action = False
		surface.blit(self.image, (self.rect.x, self.rect.y))
		if self.rect.collidepoint(pygame.mouse.get_pos()):
			surface.blit(self.image_hover, (self.rect_hover.x, self.rect_hover.y))
			if pygame.mouse.get_pressed()[0] == 1 and self.clicked == False:
				self.clicked = True
				action = True

		if pygame.mouse.get_pressed()[0] == 0:
			self.clicked = False

		return action
~~~