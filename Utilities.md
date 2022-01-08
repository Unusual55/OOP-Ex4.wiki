Welcome to the utilities wiki page!
Authored By Ofri Tavor and Nir Sasson.

# Dijkstree Data

This object contain two maps which we get as an output of Dijkstra algorithm:
1. The map of the distance of a single node to any other vertex in the graph.
2. The map of path of the shortest path from a single node to any other vertex in the graph.
That way we can keep all of the needed information for the algorithms before the simulation started, which allow us to make faster decisions as we keep all of the needed data.

# Json Parsers

## Json Control

Json Control is a class which we use in order to parse a string which contain the graph information into a DWGraph object

### Serializers

EdgeAdapter, NodeAdapter and GraphAdapter are classes which we use to parse the graph from string into a DWGraph object.

## Game Json

GameJson is a class which we use in order to parse string which contain data that we need for the simulation like the current agents, the current pokemon, the current score of the player, and the number of moves the player made so far

# Comparators

## Pokemon Comparator

This class is used in order to compare between pokemons by their value.

## Edge Comparator

This class is used in order to compare between edges by their values

# Move Task

This class extends Thread and is used in order to limit the number of moves by putting a thread to sleep for 99 milliseconds and make the main thread wait for it to finish before it continue to the next iteration.

# GUI utilities

## GUI Thread

This class extends Thread and used in order to run the GUI on different thread than the main thread, as well as send updates from the main thread to the GUI.

## Pokemon Randomizer

This class randomises the pokemon which appears in the GUI.

## VisPokemon

This class extends Pokemon and used as the visual pokemon, it contains the path to the pokemon sprite which we use in the simulation