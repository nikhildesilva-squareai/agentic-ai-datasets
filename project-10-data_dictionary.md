# Project 10: Autonomous Planning & Executor - Data Dictionary

## Field Descriptions

- **problem_id**: Unique identifier for the CSP problem
- **num_variables**: Number of decision variables
- **num_constraints**: Number of constraints
- **domain_size**: Size of variable domains
- **solvable**: Boolean indicating if problem has at least one solution
- **solution_count**: Number of valid solutions (0 if unsolvable)
- **difficulty**: Problem difficulty level (easy, medium, hard)
- **problem_type**: Category of problem (graph_coloring, scheduling, sat)
- **variables**: List of variables with their domains
- **constraints**: List of constraints and their specifications

## Signal

- 75% of problems are solvable
- 25% are unsatisfiable (solution_count = 0)
- Solution counts range from 1-12 for solvable problems
- Difficulty correlates with constraint tightness
