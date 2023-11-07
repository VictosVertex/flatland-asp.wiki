# Basic Instance

> **Disclaimer**
> Keep in mind that this project is in very early development, so even basic representations may still be subject to change

The basic instance aims to provide all basic ASP literals necessary to test various types of encodings.
Since the main idea of Flatland is to have **agents** choose **actions**, based on the **cell** they are on, to get from a starting location to a **target** location, the basic instance will implement a 1-to-1 representation of these foundation elements of Flatland.

<details>
<summary>Table of Contents</summary>

1. [Cells](#cells)
1. [Agents](#agents)

</details>

## Cells

Cells are the most basic building blocks of Flatland, the basic instance represents them as:

```sh
cell(X,Y,C,O).
```

- X - X-Coordinate
- Y - Y-Coordinate of the cell
- C - [Cell Type](Flatland.md#cell-types) represented as an integer
- O - Orientation (N=0, E=1, S=2, W=3)

<details>
<summary>Example</summary>

```sh
cell(3,2,1,2).
```

Represents a cell at position (3,2) (or (2,3) in Flatland) which is a straight rail (1) oriented south (2)

</details>

## Possible Actions

At each decision step the agent has to pick an action from their action space. This action space is defined by the cell type, cell orientation and orientation of the agent. Also each action may or may not result in a change in the agent's orientation. To make this information readily available it is condensed in one literal.

```sh
possible_action(C,Oa,A,OC).
```

- C - [Cell Type](Flatland.md#cell-types) represented as an integer
- O - Orientation of the **agent**
- A - Action to be performed
- OC - Orientation change induced by the action

<details>
<summary>Example</summary>

```sh
possible_action(1,1,4,0).
```

Represents the halting (4) action an eastward (1) oriented agent on a straight track (1) can choose, which does not change the orientation (0).

</details>

## Agents

Agents represent trains which have the task to get from their starting position to a target station. To convey this idea agents in FlatlandASP are represented by two literals, the **agent** (which describes the **starting** properties of the agent) and the **agent_target**.

```sh
agent(I,X,Y,O,D).
```

- I - identifier (handle number)
- X - X-Coordinate
- Y - Y-Coordinate
- O - Orientation (N=0, E=1, S=2, W=3)
- D - Earliest departure (time step)

```ASP
agent_target(I,X,Y).
```

- I - identifier of the **agent**
- X - X-Coordinate
- Y - Y-Coordinate
<details>
<summary>Example</summary>

```sh
agent(0,2,3,2,0).
agent_target(0,5,2).
```

Represents an agent with Id 0, at position (2,3) (or (3,2) in Flatland) oriented south (2). The agent may depart immediately (D=0) and has to reach the train station at location (5,2).

</details>
