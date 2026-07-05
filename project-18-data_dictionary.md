# Project 18: Production AI System (Capstone) - Data Dictionary

## Field Descriptions

- **recommendation_id**: Unique recommendation identifier
- **user_id**: User identifier
- **rank_position**: Recommendation rank (1-5)
- **item_id**: Recommended item identifier
- **confidence_score**: Model confidence (0-1)
- **predicted_probability**: Predicted conversion probability
- **converted**: Boolean conversion indicator
- **conversion_value**: Revenue from conversion (0 if no conversion)
- **item_category**: Product category
- **user_history_length**: User's interaction count
- **recommendation_diversity_score**: Diversity of recommendations (0-1)
- **freshness_hours**: Hours since item was added
- **personalization_level**: Personalization intensity
- **model_ensemble_size**: Number of models in ensemble
- **ranking_score**: Raw ranking score
- **diversity_penalty**: Applied diversity penalty
- **final_score**: Post-processing final score
- **served_at_timestamp**: When recommendation was served

## Signal

- Rank 1 recommendations: 100% conversion
- Confidence > 0.92: ~85-99% conversion rate
- Confidence < 0.5: ~5-15% conversion rate
- Rank 2-5: Conversion drops ~10% per rank
- Average recommendation value: $50-150
