# Project 15: Federated Learning Agent - Data Dictionary

## Field Descriptions

- **client_id**: Unique client identifier
- **num_local_samples**: Number of local training samples
- **local_batch_size**: Batch size for local training
- **local_rounds**: Number of local training rounds
- **local_loss_trajectory**: Loss over local rounds
- **local_final_loss**: Final loss after local training
- **global_model_accuracy**: Global model accuracy on client data
- **data_heterogeneity**: Non-IID data measure (0-1)
- **communication_rounds**: Total federated rounds
- **upload_size_mb**: Model upload size
- **model_update_magnitude**: Size of model updates

## Signal

- Local training: faster convergence
- Global model: slower convergence due to non-IID data
- High heterogeneity (0.7-0.9) creates optimization challenges
- Global accuracy lags local by 15-25% in heterogeneous settings
