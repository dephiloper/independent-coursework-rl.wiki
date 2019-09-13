## all_newlevels_v01
- Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3']
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- with NUM_TRAININGS_PER_EPOCH=50
- GAMMA=0.99

## all_newlevels_v02
- Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3']
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- **with NUM_TRAININGS_PER_EPOCH=20**
- GAMMA=0.99

## all_newlevels_v03
- Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3']
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- with NUM_TRAININGS_PER_EPOCH=50
- **GAMMA=0.9**

## all_newlevels_v04
- Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3']
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- with NUM_TRAININGS_PER_EPOCH=50
- GAMMA=0.99
- **REPLAY_SIZE=100000**
- **COLLECT_EXPERIENCE_SIZE=5000**
- SYNC_TARGET_NET_FRAMES=10000

## all_newlevels_v05
- Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3']
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- with NUM_TRAININGS_PER_EPOCH=50
- GAMMA=0.99
- REPLAY_SIZE=100000 (depending on all_newlevels_v04)
- COLLECT_EXPERIENCE_SIZE=5000 (depending on all_newlevels_v04)
- **SYNC_TARGET_FRAMES=35000**

## all_newlevels_v06
- Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3']
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- with NUM_TRAININGS_PER_EPOCH=50
- GAMMA=0.99
- REPLAY_SIZE=10000
- COLLECT_EXPERIENCE_SIZE=2000
- SYNC_TARGET_FRAMES=10000
- **NUM_WORKERS = 3**
- **GAME_TICK_SPEED = 100**
- **2x4 Dense Layers** 
- **LEARNING_RATE = 1e-3**
