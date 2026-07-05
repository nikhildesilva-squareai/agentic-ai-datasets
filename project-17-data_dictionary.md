# Project 17: Causal Reasoning Agent - Data Dictionary

## Field Descriptions

- **dataset_id**: Unique dataset identifier
- **num_samples**: Sample size
- **has_confounder**: Boolean indicating unobserved confounding
- **confounder_bias**: Magnitude of confounding bias (0-0.82)
- **true_treatment_effect**: True causal effect
- **observed_treatment_effect**: Effect biased by confounding
- **effect_estimation_error**: Bias magnitude
- **backdoor_criterion_satisfied**: Whether backdoor paths are closed
- **num_potential_confounders**: Number of potential confounders
- **controlled_confounders**: Number of confounders adjusted for
- **spurious_correlation_strength**: Strength of spurious associations (0-1)
- **causal_graph_density**: Graph connectivity (0-1)
- **num_variables**: Total variables
- **propensity_overlap**: Covariate overlap (0-1)

## Signal

- Confounder bias: 0.0-0.82
- 60% of datasets have unobserved confounding
- True effects: 0.1-0.8
- Spurious correlations mislead causal inference
- High propensity overlap improves estimation
