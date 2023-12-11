# Fixed Line Generator

In Flatland start- and endpoints as well as starting orientations of agents are defined using
line generators. The most commonly used generator for basic environments is the `SparseLineGen` (`sparse_line_generator`) which assigns agents to random starting and ending positions and chooses a random (but feasible) orientation.

At some point however more control over these points may be required. This is where the Fixed Line Generator comes in. It provides the functionality to set every start and end point for every agent manually.

# How To Use The Fixed Line Generator

> **Attention:**
> All provided positions and orientations have to be valid.
> A valid position is any position that holds a station.
> A valid orientation is any orientation at the starting location which results in a valid path.

1.  For each agent create a tuple `(start, target, orientation)`
    where start and target are of the form `(Y,X)` and orientation is an integer.
     <details>
     <summary>Example</summary>

    ```python
     ((0,1), (3,2), 3)
    ```

    Defines an agent starting at (0,1) with westward orientation (3) and the target at (3,2).
     </details>

2.  Combine all tuples in an array
    <details>
    <summary>Example</summary>

    ```python
     [((0,1), (3,2), 3),((3,2), (0,1), 1)]
    ```

    Defines start, target and orientation for two agents.
    </details>

3.  Create a FixedLineGen with the array as an argument

    <details>
    <summary>Example</summary>

    ```python
     FixedLineGen([((0,1), (3,2), 3),((3,2), (0,1), 1)])
    ```

    Defines start, target and orientation for two agents.

    </details>

4.  Provide the FixedLineGen to the `RailEnv` instantiation

    > **Attention:**
    > The number specified in `number_of_agents` has to be qualt to the number of provided agent-tuples in the `FixedLineGen`

    <details>
    <summary>Example</summary>

    ```python
    env = RailEnv(width=grid_transition_map.width,
                       height=grid_transition_map.height,
                       rail_generator=rail_from_grid_transition_map(
                           grid_transition_map, optionals),
                       line_generator=FixedLineGen(
                        [((0,1), (3,2), 3),((3,2), (0,1), 1)]
                        ),
                       number_of_agents=2,
                       obs_builder_object=GlobalObsForRailEnv()
                       )
    ```

   </details>
