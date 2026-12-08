Student Performance ML

This project looks at student data from xAPI-Edu-Data.csv and predicts student performance using a Streamlit app.

What is in the repo:
student_performance_ml.ipynb is where I did the data exploration and experiments.
train.py and model.py handle training the model and making predictions.
app.py is the Streamlit web app.
model.joblib, metrics.json, and model_metadata.json hold the saved model, evaluation results, and model info, along with the other output files.
sample_input.csv and xAPI-Edu-Data.csv are the data files.
requirements.txt and requirements-dev.txt list the packages needed.

How to run it:
First install the requirements with pip install -r requirements.txt
Then run python train.py if you want to train the model again.
Finally run streamlit run app.py to open the app.
