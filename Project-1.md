
## Team Infrastructure

[GITHUB LINK](https://github.com/SAREC-Lab/CARS6/tree/project1/project1)

[TRELLO LINK](https://trello.com/invite/b/RqyrWWEP/1ed13915ed88eee01fbc8a5ddde9c389/assignment-4)

## Maneuvers
(25 points: Elegant design, clean code, full functionality implemented in code, sufficient documentation)

When defining our design for the state machine, we needed to define how these states interact. Due to our need for versatility, we could not make it a hierarchical path. With that said we decided to have a start state “Planning” in which each state returns to after completion in order to know its next command. This reduces complexity and confusion when moving on to the next state, and within our task plan specifications. From the “Planning” state the car is able to go to any of the additional 8 states and creates an open concept for the capabilities of our paths.

![Planning state](https://photos.app.goo.gl/2wUFxcp1MPCySmDj9)

## Task Plan Specification 
(25 points: DSL, parser, ability to follow the plan at runtime)
Describe your DSL in the readme.txt associated with this branch.

For our Task Plan specifications we plan to use a JSON file and define the plan using a data dictionary. An example of this DSL is shown below:

![Example Task Plan](https://photos.app.goo.gl/SqbBKvH5q29xcAj18)

We decided to use this DSL for our project because of its versatility and usability. Applying new attributes to each state is easily accomplished for more complex paths. Additionally, formatting the JSON file in this manner makes it easier to parse in the directions correctly and make sure that each attribute is correctly defined

## Requirements & Traceability
(10 points)
List your requirements, design definitions, and trace matrix in the readme.txt associated with this branch.

**Requirements and Design Definitions:**

R1 - The UGV moves the directed amount of feet within one foot.
> D1- The UGV loads in data from any correctly formatted task plan from the JSON file in the order 
> given.

> D2- The UGV successfully returns to plan state after performing each task plan element.

> D3- The UGV shall complete a full 8 part task plan and then stop. 

**Trace Matrix 1:**

> R1, D1

> R1, D2

> R1, D3


**Trace Matrix 2:**

> D1, plan_parser.py 

> D2,  Statemachine.py, forward.py, backward.py, turnL.py, turnR.py, circleL.py, circleR.py, plan.py, threepoint.py

> D3, stop.py

## Testing Strategy

In order to test our code and verify that meets the design requirements and definitions, we needed a robust testing strategy. After compiling the code and making sure each state was properly connected to one another, we began running the task plans in the simulator. This allowed us to visualize what we hope our physical car will be able to accomplish. There was some difficultly in keeping the code consistent between group members, but these issues were resolved quickly.

After using the simulator outside of class, we needed to make sure these results would be achieved using the actual car. To continue to test the robustness of our code, we created an additional four task plans that used a variety of combinations of states. These would be our test cases in both the simulator and in person.

When working with the physical car we were prepared to have a necessary learning curve. We had some issues getting the code to run in the car, and getting our car to run in general. Because of these technical problems we decided to run all of our tests in the simulator. We made more task plans to test the code, and made test cases for each state to make sure they were running in the correct order.

After adjusting the code many times in order to pass the tests and design definitions, our car was running smoothly in the simulator. Unfortunately we were unable to run the code with our actual car and therefore were not able to see how the car really ran. We realized there are a plethora of task plan combinations that our code would need to work with and that only using 5-6 plans is a limitation to our code and design. Given the time constraint and numerous issues with the hardware, we recognize the room for improvement within our testing strategies.


## Development, Deployment, and Demo Links
(25 points: Does it work? Is it tested sufficiently/smartly? Evidenced by the demo)

[Simulation of Plan 1](https://youtu.be/tWZHZlGVEfk)

[Simulation of Plan 2](https://youtu.be/Nni5WkIDzvQ)






