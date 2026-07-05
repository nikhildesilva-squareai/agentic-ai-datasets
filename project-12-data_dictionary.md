# Project 12: Multimodal Agent - Data Dictionary

## Field Descriptions

- **example_id**: Unique example identifier
- **modality_types**: List of modalities (text, image, audio)
- **text_content**: Text content if present
- **image_width/height**: Image dimensions if present
- **audio_duration_seconds**: Audio length if present
- **alignment_score**: Cross-modal alignment (0-1)
- **alignment_quality**: Categorical quality assessment
- **semantic_consistency**: Semantic agreement across modalities (0-1)
- **temporal_sync**: Audio-visual synchronization (0-1) if applicable
- **cross_modal_coherence**: Overall coherence score (0-1)

## Signal

- Alignment scores range 0.08 (severe misalignment) to 0.94 (perfect)
- 20% severe misalignment (0.08-0.35)
- 30% moderate alignment (0.35-0.70)
- 50% good/perfect alignment (0.70-0.94)
