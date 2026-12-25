AgriGuard AI – Plant Disease Detection and Advisory System

About the Project

AgriGuard AI is a web-based application that uses Artificial Intelligence and Deep Learning to identify plant diseases from leaf images. It predicts diseases in Bell Pepper, Potato, and Tomato plants and provides information about symptoms, treatment, and prevention.

The system helps users identify possible crop diseases and access useful plant-care recommendations.

Key Features

- Upload plant leaf images for disease detection.
- AI-based disease prediction.
- Supports 15 classes across Bell Pepper, Potato, and Tomato.
- Displays prediction confidence and plant health status.
- Provides disease descriptions, treatment, and prevention suggestions.
- User registration and login.
- User dashboard and prediction history.
- Admin dashboard for managing users and scan records.
- Stores application data using Supabase with local JSON fallback.
- Generates downloadable PDF reports.

Technologies Used

- Programming Language: Python
- Backend: Flask
- AI and Deep Learning: TensorFlow, Keras, ONNX Runtime
- Image Processing: Pillow, NumPy, OpenCV
- Frontend: HTML, CSS, JavaScript, Tailwind CSS
- Database: Supabase PostgreSQL
- PDF Generation: jsPDF

Supported Crops

1. Bell Pepper
2. Potato
3. Tomato

The project supports 15 disease and healthy-leaf categories across these crops.

How It Works

1. The user logs into the application.
2. The user uploads a plant leaf image.
3. The system checks the uploaded image.
4. The AI model processes the image and predicts the class.
5. The application displays the prediction and confidence.
6. Disease information and care recommendations are provided.
7. The prediction is saved in the user's history.

Project Structure

agriguard-ai/
│
├── api/
├── static/
├── templates/
├── app.py
├── predict.py
├── disease_info.py
├── supabase_client.py
├── labels.txt
├── plant_disease_model.onnx
├── plant_disease_model.tflite
├── requirements.txt
├── Dockerfile
└── vercel.json

Installation and Setup

1. Clone the Repository

git clone https://github.com/syed-azkar/agriguard-ai.git

2. Open the Project Folder

cd agriguard-ai

3. Install Dependencies

pip install -r requirements.txt

4. Configure Environment Variables

Create a ".env" file and configure the required application settings, including your Supabase credentials and Flask secret key.

Do not upload private credentials or API keys to GitHub.

5. Run the Application

python app.py

Open the local URL displayed by Flask in your browser.

Project Objective

The main objective of AgriGuard AI is to assist users in identifying common plant diseases through image-based prediction and provide useful treatment and prevention information.

Future Enhancements

- Support for more crop varieties.
- Improved prediction accuracy.
- Mobile application support.
- Regional language support.
- Weather-based crop advisory.

Disclaimer

AgriGuard AI provides AI-generated predictions and general plant-care suggestions. Results should be verified with an agricultural expert before making important crop-treatment decisions.