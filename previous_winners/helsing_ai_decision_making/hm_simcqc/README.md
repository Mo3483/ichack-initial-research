# SimCQC

**Track:** Helsing.ai - AI to Improve Human Decision Making
**Prize:** Honourable Mention (£30 Amazon Gift Card)
**Devpost:** https://devpost.com/software/simcqc
**GitHub:** https://github.com/danielfostiak/ic

## Project Overview

SimCQC is an AI-driven simulation platform designed to optimize decision-making in close-quarters combat (CQC) scenarios with the goal of reducing human casualties.

## What It Does

1. **Custom Scenario Creation**: Set walls, goals, attackers, and defenders
2. **Natural Language Input**: Claude API converts plain English to simulation parameters
3. **Random Scenario Generation**: For intuition development
4. **AI Strategy Optimization**: Uses minimax + reinforcement learning

The system employs:
- Heuristic minimax algorithm for baseline agent strategy
- Reinforcement learning trained on simulation statistics
- Performance evaluation via casualty counts and scoring

## Why It Succeeded

1. **Directly Relevant to Helsing**: Defense AI company would appreciate military simulation
2. **Sophisticated AI**: Combination of minimax AND reinforcement learning shows depth
3. **Claude Integration**: Natural language to simulation parameters is clever UX
4. **Clear Metrics**: Casualty reduction is measurable and meaningful
5. **Future Vision**: Plans for ROS2 and real autonomous systems

## Why It Was HM (Not Winner)

- Narrow military focus vs Cascade's broader commercial applicability
- 24-hour GPU constraints limited model training
- Less visually impressive than Cascade's 3D globe
- Potentially sensitive military subject matter for demos

## Team Members

- Oles Chaban
- Michael Chockler

## Technical Innovation

- **Heuristic Minimax**: For baseline strategy
- **Reinforcement Learning**: For optimal move sequences
- **Simulation Statistics**: Distance distributions, displacement, exploration metrics, vision/noise radius

## Challenges Faced

- Limited GPU resources in 24-hour window
- Defining objective functions for non-standard ML
- Complex heterogeneous data representation
- Frontend checkpoint implementation issues

## Future Plans

- Twin delayed deterministic policy gradient algorithms
- Custom Gazebo environments
- ROS2 for real-time autonomous aerial vehicle communication
- User-input coordination strategy recommendations
