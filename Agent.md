The main class for the little creatures running around.

# Properties:

## x
The x position of the agent

## y
The y position of the agent

## mx
The x position the agent will move to next

## my
The y position the agent will move to next

## genes
The genes for this agent. Scroll down for more details.
## flaggedForDeath
if true, will not survive this generation

## hasKilled
if true, cannot kill again this generation

## speed
the distance between the current x and y and the mx and my (before checking for collisions or out of bounds)

# Brains
How the little brains for each creature works. Each creature is different, built on the genes.
The gene is formatted like this: `[r,g,b,inputs,inter,outputs]`

## r,g,b
The color of the creature in RGB. Each species has a different color, and the color is guaranteed to change with mutations, so color is used to represent unique species.

## inputs
The inputs given to each creature's brain. Each of these inputs have a parameter following the initial character. They can be either a:

`c` "Constant". Parameters: (One constant number)

`r` "Random". Parameters: (min,max)

`d` "Depends on the output of a function". Parameters: (name of function in a table)

The current functions are:

    1. distanced, returns 1 if the closest other agent is closer than 2, else 0
    2. distanceToPoint, returns 1 if the distance to (60,30) is less than 30, else 0
    3. getTime, returns the time (increases by 0.5 every frame)

You can add your own functions in the table inside `agent.js`

During random generation and mutations, the input types and parameters are changed but not where it feeds to. The last number in the input corresponds to the index of the interneuron the input will feed to.

## inter
The interneurons that take input from the input neurons and feeds output to the output neurons. Each interneuron also has a type, the same as inputs. Instead of corresponding to their output value, for the inters, this corresponds to the multiplier. Each interneuron takes input from the input neurons, multiplies it by the multiplier, then feeds it to its outputs. The outputs are listed after `F:` and separated by `;`. They can either be other interneurons `i` or motor (output) neurons `m`

## output
The output neurons read the values fed to them by the interneurons and do actions accordingly. Each neuron has a specific purpose.

1. `Mw`: Move west. Decreases the X position by value
2. `Me`: Move east. Increases the X position by value
3. `Mn`: Move north. Decreases the Y position by value
4. `Ms`: Move south. Increases the Y position by value
5. `KILL`: If `enableKillNeuron = true`, kills the nearest different species agent if value is 1



