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
The genes for this agent. Find out how it works [here](#Brains)

## flaggedForDeath
if true, will not survive this generation

## hasKilled
if true, cannot kill again this generation

## speed
the distance between the current x and y and the mx and my (before checking for collisions or out of bounds)

# Brains
How the little brains for each creature works.