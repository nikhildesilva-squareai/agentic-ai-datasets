# Project 16: Constraints Reasoning Agent - Data Dictionary

## Field Descriptions

- **problem_id**: Unique CSP problem identifier
- **num_variables**: Number of variables
- **num_constraints**: Number of constraints
- **constraint_tightness**: Constraint density (0-1)
- **is_satisfiable**: Boolean satisfiability
- **solution_count**: Number of valid solutions
- **variable_types**: Domain type (binary, small_domain, large_domain)
- **constraint_types**: Types of constraints used
- **solve_time_ms**: Time to solve
- **search_nodes_explored**: Nodes in search tree
- **backtrack_count**: Number of backtracks
- **constraint_propagation_strength**: Propagation effectiveness (0-1)

## Signal

- 30% unsatisfiable problems
- 70% satisfiable with 1-24 solutions
- Solve time: 1-5000ms for satisfiable, 5000-30000ms for unsatisfiable
- Search complexity correlates with constraint tightness
