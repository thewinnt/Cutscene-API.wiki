The very basics of the mod.

To start with,

- you need a datapack
- your cutscenes will go into the `data/(namespace)/cutscenes` folder as json files.

A cutscene can specify these fields:
- `length` [number] (required) - the length of the cutscene in game ticks
- `path` and `rotation` [list of path segments] - specify the path and rotation of your camera using path segments
- `start_transition` and `end_transition` [transitions] - specify the transitions when entering and leaving a cutscene
- `disable_actions` [boolean or object] - allow you to disable certain actions or all of them at once (see [here](https://github.com/thewinnt/Cutscene-API/releases/tag/v1.3-1.20.1) for an incomplete list)
- `effects` [list of effects] - a list of on-screen effects for your cutscene
- `block_movement` and `block_rotation` [booleans] - allow blocking the player's movement and rotation when the camera path or rotation is not specified
- `hide_hand` and `hide_block_outline` [booleans] - should be self-explanatory
- `rotation_handler` [object] - how the player's mouse movement is handled during the cutscene

You can see some examples of cutscenes in the Example Cutscenes datapack in the repository. Some good ones IMO are [transition_test](https://github.com/thewinnt/Cutscene-API/blob/1.21.4/Example%20Cutscenes/data/cutscenes/cutscenes/tests/transition_test.json), [rotation_handler_test](https://github.com/thewinnt/Cutscene-API/blob/1.21.4/Example%20Cutscenes/data/cutscenes/cutscenes/tests/rotation_handler_test.json) and [seconds_test](https://github.com/thewinnt/Cutscene-API/blob/1.21.4/Example%20Cutscenes/data/cutscenes/cutscenes/tests/seconds_test.json)

Effects are well-explained in [these release notes](https://github.com/thewinnt/Cutscene-API/releases/tag/v1.5-1.20.4-neoforge).

To play a cutscene, you can run the `/cutscene start @s <id>` command, where `id` is the name of your cutscene. You can then stop it using `/cutscene stop`.