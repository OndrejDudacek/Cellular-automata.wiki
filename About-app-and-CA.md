# About app

This application is my school project on cellular automata. When I presented it in class, I used [this](https://www.canva.com/design/DAFzxeilpL4/FSNip4YF2MTZOqsiwSZbDA/edit?utm_content=DAFzxeilpL4&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton) presentation I made.


# What are cellular automata

**Cellular automata** (singular = cellular automaton) are algorithms that evolve based on some rules. 

Cellular automatons are best explained as a **grid of cells**, they can be 1D, 2D, 3D grid, and so on. 

Cells can have **any shape** you want (for example hexagons, squares, triangles...). 

One "tick" when changes are applied is called **generation**. A new generation is computed by applying rules to one or more older generations. 

**A state of a cell** can be 1 or 0 or you can have more states like immune, infected, cured, and carrier. 

**A rule** can be something like this if the dead cell has 2 or more live neighbours, it becomes alive. 

When we are looking at rules we must know what **neighborhood** is used. In 2D grids, there are two main neighborhoods. **Moore's neighborhood** has nine cells in total with the main cell in the middle. The second one is called **von Neumann's neighborhood**, there are six cells (the main is in the middle again). This neighborhood consists of one cell above the main one, one down from the main cell, and one left and right. There is also an extended von Neumann's neighborhood it has the same cells as the original, but there is added one cell in each direction.

## Use cases 

1. **Simulation of Biological Systems:**
   Cellular automata can model biological systems, simulating the behavior of cells in tissues or the spread of diseases. By defining rules that govern cell interactions, CA can offer insights into complex biological processes.

2. **Traffic Flow Modeling:**
   CA can be applied to simulate traffic flow in urban areas. Each cell represents a section of road, and rules dictate how vehicles move based on neighboring conditions, helping optimize traffic patterns and congestion management.

3. **Terrain Generation:**
   In computer graphics and gaming, cellular automata are employed for terrain generation. By defining rules for land elevation, erosion, and vegetation growth, CA can produce realistic and varied landscapes.

4. **Cryptographic Applications:**
   Cellular automata find applications in cryptography for generating pseudorandom sequences. The chaotic and unpredictable nature of certain CA rules makes them suitable for creating cryptographic keys and ensuring secure communication.

5. **Pattern Recognition:**
   CA can be utilized in pattern recognition tasks. By training the automaton to recognize specific patterns, it can be applied to identify objects or features in images, making it valuable in fields like computer vision.

6. **Epidemiological Modeling:**
   Cellular automata are employed to model the spread of diseases within populations. Rules define how infections spread between cells, allowing researchers to study the impact of various factors on epidemic dynamics.

7. **Maze Generation:**
   CA can generate intricate mazes by defining rules that determine the connectivity of cells. This is useful in game development and robotics for creating challenging environments or solving pathfinding problems.

8. **Self-Replicating Structures:**
   Elementary cellular automata, in particular, can exhibit self-replicating structures. This property has implications in nanotechnology and the creation of autonomous systems capable of self-replication for various applications.

9. **Language Evolution Models:**
   Cellular automata can simulate language evolution, where each cell represents a linguistic element. By applying rules related to language change and interaction, researchers can explore the emergence and evolution of languages.

10. **Neural Network Simulations:**
    CA can be used to model simple neural networks, with cells representing neurons. The rules governing cell interactions can simulate basic learning processes and provide insights into neural network behavior.


## Game of Life:
The Game of Life is a classic example of a cellular automaton introduced by the British mathematician John Horton Conway in 1970. It is a 2D cellular automaton with simple rules but exhibits complex and unpredictable behavior.

### Rules:
Each cell in the grid can be in one of two states: alive (1) or dead (0).
- The evolution of the grid occurs in generations, where the state of each cell is determined by its neighbors in the previous generation.
- The rules are simple:
- Any live cell with fewer than two live neighbors dies (underpopulation).
- Any live cell with two or three live neighbors survives.
- Any live cell with more than three live neighbors dies (overpopulation).
- Any dead cell with exactly three live neighbors becomes alive (reproduction).
  
### Behavior:
Despite the simplicity of these rules, the Game of Life can exhibit complex and fascinating patterns, including oscillators, gliders, spaceships, and stable formations. It has attracted attention not only for its mathematical properties but also for its relevance in the study of emergent phenomena and complexity.


## Elementary Cellular Automaton:
An Elementary Cellular Automaton (CA) is a specific type of cellular automaton that operates on a one-dimensional grid of cells. Each cell has two possible states (0 or 1), and the evolution of the system is determined by a set of simple rules.

### Rules:
- The rules for an elementary CA are defined by an 8-bit binary number. Each bit of the binary number represents a possible configuration of a cell and its two neighbors (left and right).
- For example, the binary rule "11011010" means that if a cell and its neighbors are in the configuration "110," the cell becomes alive (1) in the next generation.
- There are a total of 256 possible elementary cellular automaton rules.

### Behavior:
Elementary cellular automata can display a wide range of behaviors, including periodic patterns, chaotic sequences, and self-replicating structures. The simplicity of the rules makes them an interesting subject for studying the emergence of complex behavior from basic principles.

