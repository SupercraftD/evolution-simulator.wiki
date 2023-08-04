# Overview

At the beginning of the simulation, `agentCount` agents are created and given random genes by `genRandomGenes()`. They will start moving immediately. Each generation, those who meet the criteria can reproduce. If `enforceAgentCount` is true, they will reproduce until we reach `agentCount`. Otherwise, they will all reproduce once. 

Mutations occur randomly, changing the color and one neuron of the creature.

# Variables
you can mess around with these variables

## WIDTH
the width of the canvas

## HEIGHT
the height of the canvas

## ZOOMSCALE
the scale the canvas is displayed. Does not affect actual size or positions

## globalSpeedScale
the scale that each creature's movements are multiplied by

## agentCount
the amount of starting agents and agents each generation if `enforceAgentCount` is true.

## genLength
the length, in milliseconds, for each generation. In manual mode, the next generation will not begin until you press the next button. However, the criteria for survival is still applied after `genLength` and not when you press the button.

## enableKillNeuron
allows agents to flag others for death

## mutationCutOff
`random(100)` must be greater than `mutationCutOff` to mutate. This happens for each new agent.

## survivalCriteria
A function, given each agent, returns whether or not that agent survives. 

# Interface

## Generation Modes

1. Manual. Each generation, press the button manually to go to the next generation
2. Automatic. After `genLength`, the next generation starts immediately.

## Paused
press space to pause

## Agent clicking
Click an agent to log it in the console

## Dominant species
Each generation, the species with the most survivors is logged in the console.