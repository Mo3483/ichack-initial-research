# Tech Stack - SimCQC

## Frontend
- **React** - UI framework
- **JavaScript** - Frontend language
- **CSS** - Styling

## Backend/AI
- **Python** - Core language
- **Claude API** - Natural language to simulation parameters
- **JSON** - Data format for scenarios

## AI/ML Algorithms
- **Heuristic Minimax** - Baseline agent strategy
- **Reinforcement Learning** - Optimal move sequence generation

## Data & Metrics
- Distance distributions
- Displacement tracking
- Exploration metrics
- Vision and noise radius calculations

## Architecture

```
User (Natural Language)
         |
    Claude API
         |
 Simulation Parameters (JSON)
         |
    Scenario Engine
         |
  +------+------+
  |             |
Minimax      RL Model
  |             |
  +------+------+
         |
 Agent Strategies
         |
 Performance Metrics
```

## Key Technical Decisions

1. **Claude for NL Processing**: Converts human instructions to structured parameters
2. **Dual AI Approach**: Minimax for baseline, RL for optimization
3. **Object-Oriented Design**: For agent interactions
4. **React Frontend**: For scenario visualization and editing

## Resources Used
- **Claude API credits** - For natural language processing
- **Compute resources** - For RL training (limited by 24-hour constraint)

## Planned Future Tech
- Twin Delayed DDPG (TD3) algorithms
- Gazebo simulation environments
- ROS2 for autonomous systems
- Bellman equation-based off-policy RL

## Lessons for ICHack 2026

1. **GPU constraints matter**: 24 hours limits RL training significantly
2. **Small teams can compete**: 2-person team got HM
3. **Defense tech is relevant**: Helsing appreciated the military application
4. **Multiple AI approaches**: Combining minimax + RL shows sophistication
5. **Claude as translator**: Using Claude for NL->params is reusable pattern
6. **Be ambitious but realistic**: Complex ML needs careful scoping

## Technical Depth vs Demo Polish

SimCQC had impressive algorithmic depth (minimax + RL) but Cascade had better visual polish. For judge-facing tracks, visualization often wins over algorithmic sophistication.
