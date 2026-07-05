# Project 14: Collaboration Agent - Data Dictionary

## Field Descriptions

- **session_id**: Unique collaboration session identifier
- **num_users**: Number of concurrent users
- **num_operations**: Total edit operations
- **document_size_bytes**: Document size
- **session_duration_seconds**: Session length
- **write_write_conflicts**: Number of concurrent write conflicts
- **conflict_rate**: Conflicts per operation
- **lock_efficacy_score**: Effectiveness of locking (0-1)
- **ot_success_rate**: Operational transformation success rate (0-1)
- **average_latency_ms**: Mean operation latency
- **conflict_resolution_strategy**: Resolution method used
- **resolution_success_count**: Successful resolutions
- **user_satisfaction**: User satisfaction score (0-1)

## Signal

- Conflict rate: 0-33% of operations
- Lock efficacy: 70-99%
- OT success rate: 85-99%
- User satisfaction correlates with latency and conflict resolution
