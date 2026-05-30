# Network Security - Phishing Data Detection

A machine learning-based network security system for detecting phishing attacks using data ingestion, validation, transformation, and model training pipeline. This project includes both a training pipeline and a FastAPI-based web application for predictions.

## 📋 Overview

This project implements an end-to-end machine learning solution for network security threats, specifically focused on phishing data detection. It features:

- **Data Ingestion Pipeline**: Automated data collection and loading
- **Data Validation**: Schema and data quality validation
- **Data Transformation**: Feature engineering and preprocessing
- **Model Training**: Machine learning model training and evaluation
- **REST API**: FastAPI-based prediction service
- **Containerization**: Docker support for easy deployment

## 🎯 Key Features

- Comprehensive ML pipeline with logging and exception handling
- MongoDB integration for data management
- MLflow integration for experiment tracking
- FastAPI REST API for real-time predictions
- CSV file upload support for batch predictions
- CORS support for cross-origin requests
- Docker containerization for seamless deployment

## 🛠️ Prerequisites

- Python 3.10+
- MongoDB
- Docker (optional)

## 📦 Installation

### Using pip

1. Clone the repository:
```bash
git clone https://github.com/ranbeer06052009/NetworkSecurity.git
cd NetworkSecurity

2. Create a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Set up environment variables:
Create a `.env` file in the root directory:
```env
MONGODB_URL_KEY=your_mongodb_connection_string
```

### Using Docker

1. Build the Docker image:
```bash
docker build -t network-security:latest .
```

2. Run the container:
```bash
docker run -p 8000:8000 --env-file .env network-security:latest
```

## 🚀 Usage

### Training the Model

Run the training pipeline:
```bash
python main.py
```

Or use the FastAPI training endpoint:
```bash
curl http://localhost:8000/train
```

### Making Predictions

#### Via Web API

1. Start the FastAPI application:
```bash
python app.py
```

2. Open your browser and navigate to `http://localhost:8000/docs` for the interactive API documentation

3. Use the `/predict` endpoint:
   - Upload a CSV file with network security features
   - The model will return predictions for each record

#### Via Python Script

```python
from networksecurity.utils.main_utils.utils import load_object
from networksecurity.utils.ml_utils.model.estimator import NetworkModel
import pandas as pd

# Load preprocessor and model
preprocessor = load_object("final_model/preprocessor.pkl")
model = load_object("final_model/model.pkl")

# Create network model
network_model = NetworkModel(preprocessor=preprocessor, model=model)

# Make predictions
df = pd.read_csv("your_data.csv")
predictions = network_model.predict(df)
```

## 📁 Project Structure

```
NetworkSecurity/
├── networksecurity/              # Main package
│   ├── components/              # Pipeline components
│   │   ├── data_ingestion.py
│   │   ├── data_validation.py
│   │   ├── data_transformation.py
│   │   └── model_trainer.py
│   ├── exception/               # Custom exceptions
│   ├── logging/                 # Logging utilities
│   ├── pipeline/                # ML pipeline orchestration
│   ├── utils/                   # Utility functions
│   │   ├── main_utils/
│   │   └── ml_utils/
│   ├── entity/                  # Data entities and configs
│   └── constant/                # Constants and configurations
├── final_model/                 # Trained model artifacts
│   ├── model.pkl               # Trained ML model
│   └── preprocessor.pkl        # Data preprocessor
├── Network_Data/               # Raw network data
├── valid_data/                 # Validated data
├── prediction_output/          # Prediction results
├── templates/                  # HTML templates for web UI
├── app.py                      # FastAPI application
├── main.py                     # Training pipeline script
├── setup.py                    # Package setup configuration
├── requirements.txt            # Python dependencies
├── Dockerfile                  # Docker configuration
└── README.md                   # This file
```

## 📚 Dependencies

Key dependencies used in this project:

- **Data Processing**: pandas, numpy, scikit-learn
- **Database**: pymongo, certifi
- **Web Framework**: fastapi, uvicorn
- **ML Tracking**: mlflow
- **Configuration**: python-dotenv, pyaml
- **Serialization**: dill
- **Version Control**: dagshub

For a complete list, see `requirements.txt`

## 🔄 Pipeline Stages

1. **Data Ingestion**: Load data from MongoDB into training/test splits
2. **Data Validation**: Validate schema and data quality
3. **Data Transformation**: Apply preprocessing and feature engineering
4. **Model Training**: Train ML model using transformed data
5. **Prediction**: Use trained model for making predictions

## 🌐 API Endpoints

### GET /
Redirects to API documentation

### GET /train
Triggers the training pipeline
- Returns: "Training is successful"

### POST /predict
Makes predictions on uploaded CSV file
- **Parameter**: `file` (CSV file upload)
- **Returns**: HTML table with predictions

### GET /docs
Interactive API documentation (Swagger UI)

## 📊 Model Output

Predictions are saved to `prediction_output/output.csv` with:
- Original features from input CSV
- `predicted_column`: Model predictions

## ⚙️ Configuration

Configuration is managed through:
- `networksecurity/constant/training_pipeline.py`: Pipeline constants
- `networksecurity/entity/config_entity.py`: Configuration entities
- Environment variables (via `.env` file)

## 🐳 Docker Deployment

The project includes a Dockerfile for containerization:

```bash
# Build image
docker build -t network-security:latest .

# Run container
docker run -p 8000:8000 \
  -e MONGODB_URL_KEY="your_mongodb_url" \
  network-security:latest
```

## 📝 Logging and Monitoring

- All pipeline stages include comprehensive logging
- MLflow integration for experiment tracking and model versioning
- DagsHub integration for collaborative ML workflows

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 👤 Author

**Ranbeer Singh**
- Email: tridev06052009@gmail.com

## 📄 License

This project is open source and available under the MIT License.

## 🆘 Support

For issues, questions, or suggestions, please open an issue on the GitHub repository.
