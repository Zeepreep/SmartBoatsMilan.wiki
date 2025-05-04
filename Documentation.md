# Smart Boats - Training an Algorithm

For this assignment I'd been tasked with learning about repetitious algorithm training. To give us a starting point @YvensFaos, a lecturer from Creative Media and Game Technologies at Saxion University of Applied Sciences, has constructed a simulation of boats and pirates that evolve through generations. These actors are both trying their best to gain as many points as possible within their environments. After every simulated run the best of them, judged by the points system, is used to evolve the species forward.


### New Additions & Objectives 


To investigate adaptive behaviours I introduced 2 new elements into the environment. 

* The 'Gas Sphere', this is a hazardous zone that inflicts damage to the agents within it's bounds every second.
* The 'Gas Boxes', boxes that spawn exclusively within the Gas Sphere, function identically to regular boxes.

The task I had set for myself was seeing how these actors would act when presented with a new objective dense, but poisonous environment. Seeing if they would eventually realize they were dying from the poison and create their own risk-analysis to see if taking chances was worth it.


### Justification

Evolutionary algorithms are a fascinating element of artificial intelligence, specifcally in my field of Game Development they are incredibly useful to train Non-Player Characters (NPCs). Using algorithms to train more dynamic and responsive NPCs can lead to a more engaged experience by the player. Giving the NPC the chance to evolve it's own behaviour that is unpredictable, even by the developers themselves.

### Methodology

To see how agents would adapt to foreign environments, the main focus was the agent's values and how they would change between iterations. These iterations would last 15 seconds each.

The Gas Sphere inflicted 10 damage per second while the agent was inside, with the agents having a total of 100 health. This means they should have enough time within the Gas Sphere to grab the Gas Boxes and retreat.

The primary values recorded for each agent were:
 * Survival Time: The time the agent was inside of the Gas Zone.
 * Health Remaining: Health points at the end of the simulation.
 * Gas Boxes Collected: Number of Gas Boxes retrieved.

Other values collected include:
 * Speed
 * Sight
 * Item Weights (Box, GasBox and other Cows)