Welcome to the pokemon game wiki page!
Authored By Ofri Tavor and Nir Sasson.

# Agent

In this wiki page we will introduce the AgentV1 class, which represents our agent in the multi agent system simulator.
Each agent have its properties which we can get from the client like its id, position, score, speed, source and destination.
Except for the properties we mentioned above, each agent have more properties which we use in order to help him catch pokemons, get a better understanding of his environment in terms of understand if he is stuck and can’t catch his target after the estimated time, his target, the path to the target and the target estimated catch time



The sprite of the AgentV1 in the game is looking like a Master Ball from pokemon games.


# Pokemon

In this wiki page we will introduce the Pokemon class, which represents our targets in the multi agent system simulator.
Each pokemon have properties which we get from the client, like its value, position and type.
A property we added to every pokemon is the history of agents that was assigned to catch him, since we want to avoid any case of many agents trying to catch one pokemon, we will not assign the same agent to the same pokemon more than once. That way we made the agents smarter and acknowledge that they can reach better score if they will cooperate
In this simulation we have all 898 pokemons and they’re shiny forms, if the type of the pokemon is 1, the sprite of it’s regular form will  appear in the GUI, otherwise it’s shiny form will appear.
Example for difference between regular and shiny forms:

| Regular Form | Shiny Form |
|--------------|------------|
|              |            |
|              |            |
 	 
 	 

For more information about pokemon forms:
https://pokemondb.net/pokedex/shiny

# Positioning Algorithm

In this wiki page we will introduce you to the positioning algorithm we used in our assignment.
By positioning we mean the selection of the starting positions of the agents before the simulation started.
This class is a singleton, which means it’s an object that can be created only once.
We created Pokemon comparator and Edge comparator which compare by the value of the edge and the value of the pokemon.
1.	Get a sorted list of the edges in the graph, which we sorted using the edge comparator.
2.	Loop through the list and assign the agents with the source node of the edges.
3.	If there are agent that did not get an assignment
4.	Create a sorted list of pokemons using the pokemon comparator
5.	Loop through the list
6.	Assign the agent to a node which have an edge that a pokemon is located on.
7.	if there are agents we didn’t assign yet, we will assign them to the center node.


# Allocation Algorithm

In this wiki page we will introduce you to the allocation algorithm we used in this assignment.

## Decision Making

Each time before running the algorithm, we update the current Hash Maps so they will match the current scenario and the algorithm will be relevant.
This algorithm is based on greedy algorithm, always go to the closest pokemon, which allow the agent to get points faster and get faster, This algorithm is also make the agent smarter:

**Environment understanding:**

If the agent is trying to catch a pokemon for a long time and fails, it means something happened, he is maybe stuck in a loop between two edges and it takes a lot of time to catch the pokemon. This algorithm will notice that the agent is stuck, and reallocate the agent target to avoid time wasting.

**Adaptive and flexibility:**

The agent will notice if there is a pokemon which he can catch faster than its current target and will try to catch it first, that way the agent will get more points.

**Cooperation between the agents:**

If agent a is trying to catch a pokemon which agent b can catch faster, they will switch they’re targets, and they are allowed to do it once per pokemon per agent, which means if they switched targets, they can’t switch it again, that way they will avoid a race for the same pokemons.

**Time dependant decision making:**

The algorithm does not take into account the distance between an agent and a pokemon in the calculations, it will only take into account the time that the agent need in order to catch the pokemon.


## Algorithm

1. create a HashMap for the allocated pokemons

2. Loop through the agents

>2.1 If the agent is not available, continue to the next agent.

>2.2 If the agent didn’t catch his target after the estimated time, remove and mark his target

>2.3 Loop through the available pokemons

>>3.1 If the pokemon is marked, continue to the next pokemon

>>3.2 If there are more than one agent, if the pokemon was already been assigned once to the agent, and its not the agent’s current target, continue to the next pokemon.

>>3.3 If the pokemon is the current target of the agent, add it to the allocated HashMap so other agents will know.

>>3.4 If this pokemon is closer than any other pokemon to the agent, keep it’s string representation and distance

>2.4 If no pokemon was assigned continue to the next agent

>2.5 If there are more than one agent

>>2.5.1 If the current agent is will catch the pokemon faster than the agent that already been assigned to catch this pokemon

>>>2.5.1.1	Switch the agents targets

>>>2.5.1.2	Add the switched agent id to the past allocation of the pokemon, and the new agent id to the past allocation of it’s previous target

>>2.5.2 Advance the agent to the next move

>2.6 Set the pokemon as the target of the agent

>2.7 Advance the agent next move

4. Return the HashMap of the agents.