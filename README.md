SHL AI Intern Assessment: Grammar Scoring Engine
This is my submission for the SHL AI Team internship assessment (Task 2).
The project is a machine learning pipeline that takes a spoken audio sample and outputs a grammar score from 1 to 5. My best public score on the Kaggle leaderboard was “0.886 RMSE”.

🚀 How to Run
This notebook is best run in Google Colab to take advantage of the free GPU and pre-installed dependencies.
1.  Open the ‘SHL_Assessment.ipynb’ file in Google Colab.
2.  Change the runtime to GPU (T4).
3.  The notebook will install ‘OpenAI-whisper’ and ‘language-tool-python’.
4.  Run all cells from top to bottom.

🛠️ Approach & Pipeline
I built a two-stage pipeline that first used "OpenAI Whisper" ("small" model) to transcribe the audio files into text. 
Then, I trained a “Ridge Regression” model to predict the grammar score based on advanced features extracted from the text (error counts, word counts, and specific error types like 'GRAMMAR', 'SPELLING', 'PUNCTUATION', etc.). This simple, robust model was chosen to prevent the overfitting that I encountered with more complex tree-based models.

📊 Final Results
Model: 'Ridge' Regressor
Features: Whisper ("small") transcriptions, error counts, word counts, and error-type categories.
Validation RMSE: 0.7354524001718299
Public Leaderboard RMSE:0.886
 
