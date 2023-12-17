The main idea of this encoding is to represent the Flatland environment as a graph on which agents can arrive and depart at vertices and traverse along edges.

## Preprocessing

Before any graph can be created some preprocessing has to be done to ensure easy identification of paths and vertices

#### Possible Transitions

In order to construct paths from transitions, first valid transitions have to be defined.
A transition from `P` to `P'` is possible if and only if there exists a valid `delta` from `cell(P,O,D)` to `cell(P',_,_)`.

```python
poss_trans((X,Y),O,(X',Y'),D) :-    cell((X,Y),O,D),
                                    cell((X',Y'),_,_),
                                    delta(D, (DX,DY)),
                                    X'=X+DX,
                                    Y'=Y+DY.
```

| attribute | description      |
| --------- | ---------------- |
| `(X,Y)`   | From position    |
| `O`       | From orientation |
| `(X',Y')` | To position      |
| `O'`      | To orientation   |

#### Number Of Choices

It is mostly possible to differentiate cells that should and should not be turned into vertices of the graph by the amount of choices they allow. Thus providing a count for each cell (type would actually be sufficient) is advisable.

```prolog
count(P,O,C) :-             C = #count{D:cell(P,O,D)},cell(P,O,_).
```

| attribute | description       |
| --------- | ----------------- |
| `P`       | Position          |
| `O`       | Orientation       |
| `C`       | Number of choices |

## Creating The Graph

To generate a graph first vertices have to be defined, then outgoing paths are created for each vertex. A path is turned into an edge if start and end points of a path are a vertices.

#### Vertex

Vertices are the points of interest of the environment. These include start and target positions and any position where collisions are possible. The latter consists of all cells that are not straight, a simple left turn or a simple right turn. So any cell that has either at least one directions with more than one choice or is a crossing. (one choice in each directions)

For this reason there are multiple definitions for vertices.

```prolog
vertex(P) :-                schedule(_,P,_,O,_).
vertex(P) :-                schedule(_,_,P,O,_).
vertex(P) :-                cell(P,O,D), count(P,O,C), C>1.
vertex(P) :-                cell(P,0,_), count(P,0,1),
                            cell(P,1,_), count(P,1,1),
                            cell(P,2,_), count(P,2,1),
                            cell(P,3,_), count(P,3,1).
```

| attribute | description |
| --------- | ----------- |
| `P`       | Position    |

#### Path

A path is a sequence of possible transitions starting at some vertex and ending as soon as another vertex is found. This ensures that all path elements except the first and last only require forward movements and don't allow collisions.

```prolog
path(P,O,D,P',D,1) :-       vertex(P),
                            poss_trans(P,O,P',D).

path(P,O,D,P'',D',L+1) :-   path(P,O,D,P',O',L),
                            poss_trans(P',O',P'',D'),
                            not vertex(P').
```

| attribute | description                                   |
| --------- | --------------------------------------------- |
| `P`       | From position                                 |
| `O`       | Orientation of the agent at the start of path |
| `D`       | Direction in which the agent enters the path  |
| `P'`      | To position                                   |
| `D'`      | Direction in which the agent exits the path   |
| `L`       | Length of the path                            |

#### Edge

Since vertices are already defined, only edges are missing to complete the representation of a graph. An edge is simply the last instantiation of a path where the end point is another vertex.

```prolog
edge(P,O,D,P',D',L) :-      vertex(P), vertex(P'), path(P,O,D,P',D',L).
```

| attribute | description                                   |
| --------- | --------------------------------------------- |
| `P`       | From position                                 |
| `O`       | Orientation of the agent at the start of path |
| `D`       | Direction in which the agent enters the path  |
| `P'`      | To position                                   |
| `D'`      | Direction in which the agent exits the path   |
| `L`       | Length of the path                            |

## Choice And Impact

All atoms in the following section follow the `WHO`, `WHERE`, `WHEN` schema and define which agent did something at a certain location and time.

#### Arrival

This defines the time at which some agent arrives at a certain vertex, starting with the starting position of the agent, where the agent 'arrives' at the time step the agent would spawn in Flatland.

```prolog
arrival(ID,P,O,E) :-        schedule(ID,P,_,O,E).
```

| attribute | description                    |
| --------- | ------------------------------ |
| `ID`      | Identifier of the agent        |
| `P`       | Position                       |
| `O`       | Orientation at time of arrival |
| `T`       | Time of arrival                |

#### Occupied

If an agent arrived at a certain vertex, then said vertex is marked as occupied by the agent at the time of arrival.

```prolog
occupied(ID,P,O,T) :-       arrival(ID,P,O,T).
```

| attribute | description                                |
| --------- | ------------------------------------------ |
| `ID`      | Identifier of agent occupying the position |
| `P`       | Position                                   |
| `D`       | Orientation of the agent                   |
| `T`       | Time of occupation                         |

#### Choice of Departure

If an agent occupies a vertex at some time step, they may choose to either depart in some direction onto an edge or occupy the position for another time step.

```prolog
1{departure(ID,P,D,T):cell(P,O,D);occupied(ID,P,O,T+1)}1:-    vertex(P),
                                                              occupied(ID,P,O,T),
                                                              limit(L),
                                                              T<L/2,
                                                              not done(ID,T).
```

| attribute | description                       |
| --------- | --------------------------------- |
| `ID`      | Identifier of the departing agent |
| `P`       | Position                          |
| `D`       | Direction of departure            |
| `T`       | Time of departure                 |

#### Blocked

If an agent departs in direction of an edge, then it is marked for the duration the agent is on it.

```prolog
blocked(ID,P,P',B) :-       departure(ID,P,D,T), edge(P,_,D,P',D',L), B=T..T+L-1.
```

| attribute | description                 |
| --------- | --------------------------- |
| `P`       | From position               |
| `P'`      | To position                 |
| `B`       | Blocked time steps duration |

#### Arriving For Short Edges

If the agent departed from a vertex and the next cell is also a vertex, then the agent arrives at the vertex in the next time step.

```prolog
arrival(ID,P',D',T+1) :-    departure(ID,P,D,T), edge(P,_,D,P',D',1).
```

#### Arriving For Long Edges

If the next cell is not a vertex, so if the edge is longer than 1, then this opens up a choice. In the last cell of the path describing the edge the agent may choose to arrive at the vertex or to halt for another time step. The atoms `arrive` and `wait` describe the actions resulting in `arrival` or `blocked`. For this rule alone they would be not required, but it helps later in the transformation to Flatland actions.

```prolog
1{arrive(ID,P',D',B);wait(ID,P,P',B)}1 :-   departure(ID,P,D,T),
                                            edge(P,_,_,P',D',L),
                                            L>1,
                                            B>=(T+L-1),
                                            blocked(ID,P,P',B),
                                            limit(L'),
                                            B<L'/2.
```

Waiting blocks the edge one more time step

```prolog
blocked(ID,P,P',T+1) :- wait(ID,P,P',T).
```

Arriving results in arrival at the vertex in the next time step

```prolog
arrival(ID,P',D,T+1) :- arrive(ID,P',D,T).
```

#### Target reached

If an agent arrives at a vertex representing their target, then they are marked as done.

```prolog
done(ID,T) :-               arrival(ID,P,_,T),schedule(ID,_,P,_,_).
```

| attribute | description                    |
| --------- | ------------------------------ |
| `ID`      | Identifier of the agent        |
| `T`       | Time of arrival at destination |

## Flatland Transformations

Because Flatland uses actions `left`,`forward`,`right` and `halt`, the solutions have to be transformed accordingly.

#### Halting

If an agent did not depart from a vertex they occupy, then they chose to halt.

```prolog
agent_action(ID,4,T) :-     occupied(ID,P,_,T), not departure(ID,P,_,T), not done(ID,T).
```

| attribute | description                                                  |
| --------- | ------------------------------------------------------------ |
| `ID`      | Identifier of the agent                                      |
| `A`       | `1` - Left turn, `2` - Forward, `3` - Right turn, `4` - Halt |
| `T`       | Time of arrival at destination                               |

Waiting (on the last path-segment) directly results in a halting action.

```prolog
agent_action(ID,4,T) :-     wait(ID,_,_,T).
```

#### Forward

If an agent only had one choice when departing, then the agent must've moved forward.

```prolog
agent_action(ID,2,T) :-     occupied(ID,P,O,T), departure(ID,P,_,T), count(P,O,1).
```

If an agent departed in the same direction they arrived in, then they also must've moved forward.

```prolog
agent_action(ID,2,T) :-     occupied(ID,P,O,T), departure(ID,P,O,T).
```

If an agent departed onto an edge, then the only choice of movement afterwards is forward (until the last segment of the edge).

```prolog
agent_action(ID,2,F) :-     departure(ID,P,D,T),
                            edge(P,_,D,P',D',L),
                            F=(T+1)..T+L-2,
                            L>1,
                            not done(ID,F).
```

If an agent decided to arrive, then that required a forward movement off the edge.

```prolog
agent_action(ID,2,T) :-     arrive(ID,_,_,T).
```

#### Turns

If an agent departed while having multiple choices and the choice resulted in a counter clockwise rotation, then the agent must've turned left.

```prolog
agent_action(ID, 1, T) :-   occupied(ID,P,O,T),
                            departure(ID,P,D,T),
                            D=(O+3)\4,
                            count(P,O,C),
                            C>1.
```

If an agent departed while having multiple choices and the choice resulted in a clockwise rotation, then the agent must've turned right.

```prolog
agent_action(ID, 3, T) :-   occupied(ID,P,O,T),
                            departure(ID,P,D,T),
                            D=(O+1)\4,
                            count(P,O,C),
                            C>1.
```

## Constraints

The following constraints ensure collision-free paths and require all agents to reach their targets.

#### Done

Every agent must reach their target at some point in time.

```prolog
:- not done(ID,_), schedule(ID,_,_,_,_).
```

#### Vertex Collisions

Two agents can't occupy the same vertex.

```prolog
:- arrival(ID,P,_,T), occupied(ID',P,_,T), ID!=ID'.
```

#### Edge Collisions

Two agents can't take opposing paths at the same time.

```prolog
:- blocked(ID,P',P,B), blocked(ID',P,P',B), ID!=ID'.
```

Two agents can't take the same path at the same time. (This was a deliberate choice, as moving backwards is not possible in Flatland, this constraint ensures that no trains are stuck behind another in case malfunctions are introduced)

```prolog
:- blocked(ID,P,P',B), blocked(ID',P,P',B), ID!=ID'.
```

## Optimization

Currently this encoding only optimizes for the time agents are done.

```prolog
#minimize {T:done(_,T)}.
```
