# Smart Boats - Training an Algorithm

For this project my goal was learning about repetitious algorithm training. To give us a starting point [@YvensFaos](https://github.com/YvensFaos/SmartBoats), a lecturer from Creative Media and Game Technologies at Saxion University of Applied Sciences, has constructed a simulation of boats and pirates that evolve through generations. These actors are both trying their best to gain as many points as possible within their environments. After every simulated run the best of them, judged by the points system, is used to evolve the species forward.

##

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
 * **Survival Time:** The time the agent was inside of the Gas Zone.
 * **Health Remaining:** Health points at the end of the simulation.
 * **Gas Boxes Collected:** Number of Gas Boxes retrieved.

Other values collected include:
 * **Speed**
 * **Sight**
 * **Item Weights** (Box, GasBox and other Cows)

Agents were then evaluated based on a fitness function that took into account both the number of boxes collected and their survival time. Using this number the best performing agents were selected for evolution into the next generation, including slight modifications to encourage diversity.


### References

Cow Models: https://elbolilloduro.itch.io/animals-low-poly?download




# The Process

### Setup

The first step I undertook was making the project visually distinct from the normal SmartBoats project. To do this I envisioned the experiment as a field of grazing cows searching for haybales. The Gas Zones would be large transparent bubbles within the field that would house different poisonous haybales. I reskinned the boats using models found online and changed the material color of the floor for the grass.

I also made 2 seperate scenes, one with 4 small Gas Spheres spread across the field and another with 1 large Gas Sphere in the middle.

##
![OneSphere](https://github.com/user-attachments/assets/e56cbb17-0078-451e-88bf-08b6717997c4)
![MultiSpheres](https://github.com/user-attachments/assets/56825b46-8ee6-4af7-912f-c7e3c063aa13)
##

Within these scenes the values are identical.
 * **300 Regular Boxes**
 * **174 Gas Boxes**
 * **125 Cows**
 * **3.5 Mutation Factor**
 * **35% Mutation Chance**

##


### Utility Functions

To evaluate the agents in the simulation, specifically their behaviour within the Gas Sphere, a new method of evaluation had to be created. This function is used to detemine which agents can pass on their traits to the next generation.

The new method encourages survival in the riskier areas and discourages reckless behaviour without reward. Hopefully resulting in them recognizing risk but being able to also see the reward that comes with it.


##
`survivalTimeInGas * healthFactor * 2.0f` 

Rewards survival time in gas, adjusted for remaining health

##
`+ points + (inGasZone ? points * 0.5f : 0)`

Incentivizes collecting boxes, more so when done in gas


##
`+ (inGasZone && points <= 0 ? -10.0f : 0.0f)`

Penalizes agents who risk gas zones with no payoff



# Results

## Fitness over Generations

The fitness progression of the agents was tracked for both setups:
 * MultiBubbles Scene (4 GasSpheres spread out)
 * OneBubble Scene (1 large GasSphere in the center)

The following graphs show both the highest fitness during the generation as well as the average fitness at the time over 372 rounds of training with the same seed.

![MultiBubbles graph372](https://github.com/user-attachments/assets/82ec44f5-41b2-4042-96da-81aed1f177ca)
![OneBubble graph372](https://github.com/user-attachments/assets/831a2ef1-9cc2-43d8-9920-6c4620343661)


**MultiBubbles**
 * **Winners** (orange): The fitness is high early on, but there is no clear sign of evolution or skill ceiling being reached. Drops start to appear regularly after ~100 generations.

 * **Average** (blue): Very low and stable. They do not come close to the winner's fitness values at any time.

**OneBubble**
 * **Winners** (blue): Starts spiky, but clearly rises over time. After gen ~150 especially more consistent high fitness is visible.

 * **Average** (green): They have slight but noticable growth. The agents are learning more as a whole, meaning they are slightly evolving, but still can not compare to the winners.




## Pattern Recognition

After extensive testing, multiple distinct patterns emerged:

 * **Avoiders:** Agents that consistently avoided the Gas Sphere and the Gas Boxes. They heavily prioritzed survival over rewards. These were distinct by their high health value and low collected boxes.
 * **Risk Takers:** Agents that valued collectables over their own life. Seeing the Gas Sphere as traversable but dangerous. These were often the winners since they had the best possibility to gain high point totals.
 * **Balanced Agents:** Agents that experienced the Gas Sphere, but didn't take much advantage of the possible rewards. Escaping the area quickly to achieve a balance between survival and their point total.

These patterns were often indicitive of where the species was going as a whole. Sometimes adapting drastically to whichever pattern was seen as successful at the time.

## Conclusion

* **OneBubble** has outperformed the MultiBubble test in creating reliable and better agents consistently. Not only did the winners get significantly better, it showed signs of the average population also growing. This means that this test environment has a stronger chance of evolving the optimal gatherers and survivors.
