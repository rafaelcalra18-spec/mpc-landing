# mpc-landing

Learning the maths behind rocket landing, from linear algebra to model predictive control (MPC), one small project at a time. Started on the advice of Sam (ICLR Flight Dynamics), whose team works on landing the rocket and says it all goes back to MPC.

The full plan, with what to read, what to build and how to check each step, is in the doc "From PID to rocket landing": https://claude.ai/artifact/WEWKgvfEU8gFWsfRS5hePK

## Stages

1. Applied linear algebra: Boyd and Vandenberghe, *Introduction to Applied Linear Algebra* (VMLS). Projects 1 to 3, ending with linear quadratic control.
2. Convex optimization core: Boyd and Vandenberghe, *Convex Optimization*, chapters 1 to 4, with the EE364a lectures. Project 4 in CVXPY.
3. Landing and MPC: Projects 5 to 7, a toy landing as a cone program, then re-solved at every tick.
4. The real problem: the powered-descent guidance papers and the team's formulation.

Each project gets its own folder here when it starts.

## Setup

```
pip install -r requirements.txt
```
