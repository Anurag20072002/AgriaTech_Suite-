# 🌿 Agritech Suite

An integrated web application built with Streamlit that provides smart technological solutions for agriculture.

## Features
- 🌱 **Plant Disease Prediction**: Predicts plant diseases from leaf imagery using Deep Learning capabilities (TensorFlow/Keras).
- 🌾 **Crop Recommendation**: Suggests optimal crops based on soil metrics (Nitrogen, Phosphorus, Potassium, pH) and environmental conditions.
- 🧪 **Fertilizer Recommendation**: Suggests the best fertilizer based on crop type and environmental variables.
- 🌤 **Weather Forecasting**: Real-time integration with the OpenWeatherMap API for accurate weather monitoring.

## 🚀 Installation & Running

1. **Clone the repository:**
   ```bash
   git clone https://github.com/gavhaneswastik/AgriaTech_Suite.git
   cd AgriaTech_Suite
   ```

2. **Install the dependencies:**
   It is recommended to use a virtual environment.
   ```bash
   pip install -r requirements.txt
   ```

3. **Download Model Files:**
   > **Note:** The machine learning models are too large to be hosted directly on GitHub due to file size limits.
   
   To use the prediction features, you must place the model files in their respective directories:
   - Place `plant_disease_prediction_model.h5` in the `Plant_Disease/` directory.
   - Place `crop_recommendation_model.pkl` and `label_encoder.pkl` in the `Plant_Recommendation/` directory.
   - Place `fertilizer_prediction_model.pkl` in the `Fertilizer_Recommendation/` directory.
   
   *(If you run the app without these models, the app will still launch, but prediction features will display a warning).*

4. **Run the application:**
   ```bash
   streamlit run app.py
   ```
