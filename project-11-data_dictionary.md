# Project 11: Adaptive Learning Agent - Data Dictionary

## Field Descriptions

- **student_id**: Unique student identifier
- **learning_style**: Preferred learning modality (visual, auditory, kinesthetic, reading/writing)
- **initial_performance**: Starting performance score (0-1)
- **final_performance**: Performance after all sessions (0-1)
- **performance_trajectory**: List of performance scores over sessions
- **improvement_rate**: Average improvement per session
- **engagement_score**: Engagement metric (0-1)
- **style_match_quality**: How well content matches learning style (0-1)
- **sessions_completed**: Number of learning sessions
- **course_id**: Course identifier

## Signal

- Performance ranges from 0.38 to 0.88
- Students with matched learning styles show 15-25% improvement advantage
- Improvement follows sigmoid growth pattern
- Learning style match quality strongly predicts engagement
