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
- REPLAY_SIZE=10000 (depending on all_newlevels_v04)
- COLLECT_EXPERIENCE_SIZE=2000 (depending on all_newlevels_v04)
- **SYNC_TARGET_FRAMES=36000**

## all_newlevels_v06
- Maps: ['newlevel_2']
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- with NUM_TRAININGS_PER_EPOCH=50
- GAMMA=0.99
- REPLAY_SIZE=10000
- COLLECT_EXPERIENCE_SIZE=2000
- SYNC_TARGET_FRAMES=10000
- **NUM_WORKERS = 1**
- **GAME_TICK_SPEED = 100**
- **2x4 Dense Layers** 
- **LEARNING_RATE = 1e-3**

## all_newlevels_v07
- Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3']
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- **NUM_TRAININGS_PER_EPOCH=30**
- GAMMA=0.99
- **removed last conv layer**
- **smaller dense layers**

GAME_INFORMATION_DELAY=1 -> GAME_INFORMATION_DELAY=0

## all_newlevels_v08
- **Maps: ['newlevel_0', 'new_level_1', 'new_level_2']**
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- with NUM_TRAININGS_PER_EPOCH=50
- GAMMA=0.99

## all_newlevels_v09
- **Maps: ['newlevel_0', 'new_level_1', 'new_level_2']**
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- with NUM_TRAININGS_PER_EPOCH=50
- GAMMA=0.99
- **no regularization**

## all_newlevels_v10
- **Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3']**
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- with NUM_TRAININGS_PER_EPOCH=50
- GAMMA=0.99
- **no regularization**
- **REPLAY_SIZE=1000000**

## all_newlevels_v11
- **Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3']**
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- with NUM_TRAININGS_PER_EPOCH=50
- **GAMMA=0.9**
- **no regularization**
- **REPLAY_SIZE=50000**

## all_newlevels_v12
- Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3']
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- with NUM_TRAININGS_PER_EPOCH=50
- **GAMMA=0.95**
- no regularization
- REPLAY_SIZE=50000
- **STEP_INTERVAL=0.1**
- **SERVER_TICK_SPEED=50**

## all_newlevels_v13
- Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3']
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- with NUM_TRAININGS_PER_EPOCH=50
- GAMMA=0.95
- no regularization
- REPLAY_SIZE=50000
- STEP_INTERVAL=0.2
- SERVER_TICK_SPEED=50

## all_newlevels_v14
- Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3']
- Extensions: **none**
- with NUM_TRAININGS_PER_EPOCH=50
- GAMMA=0.95
- no regularization
- REPLAY_SIZE=50000
- STEP_INTERVAL=0.2
- SERVER_TICK_SPEED=50

## all_newlevels_v15
- Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3']
- Extensions: **['NoisyLayers']**
- with NUM_TRAININGS_PER_EPOCH=50
- GAMMA=0.95
- no regularization
- REPLAY_SIZE=50000
- STEP_INTERVAL=0.2
- SERVER_TICK_SPEED=50


## all_newlevels_v16
- Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3']
- Extensions: **['DoubleDQN', 'NoisyLayers']**
- with NUM_TRAININGS_PER_EPOCH=50
- GAMMA=0.95
- no regularization
- REPLAY_SIZE=50000
- STEP_INTERVAL=0.2
- SERVER_TICK_SPEED=50


## all_newlevels_v17
- Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3']
- Extensions: **['PriorityReplayBuffer', 'DoubleDQN', 'NoisyLayers']**
- with NUM_TRAININGS_PER_EPOCH=50
- GAMMA=0.95
- no regularization
- REPLAY_SIZE=50000
- STEP_INTERVAL=0.2
- SERVER_TICK_SPEED=50


## all_newlevels_v18
- Maps: ['newlevel_0', 'new_level_1', 'new_level_2', 'new_level_3', **'new_level_4', 'new_level_5'**]
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- with NUM_TRAININGS_PER_EPOCH=50
- GAMMA=0.95
- no regularization
- REPLAY_SIZE=50000
- STEP_INTERVAL=0.2
- SERVER_TICK_SPEED=50

## all_newlevels_v19
- Maps: [**'hard_0'**]
- Extensions: ['PriorityReplayBuffer', 'DuelingNet', 'DoubleDQN', 'NoisyLayers']
- with NUM_TRAININGS_PER_EPOCH=50
- GAMMA=0.95
- no regularization
- REPLAY_SIZE=50000
- STEP_INTERVAL=0.2
- SERVER_TICK_SPEED=50