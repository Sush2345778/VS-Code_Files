GenAI Streamlit Apps

A small collection of Python apps that starts with a basic Streamlit front end and moves on to AI chatbots powered by Google Gemini and OpenAI.

Project Structure
File	Description
firstapp.py	Introductory Streamlit form that collects a name and a short description
gemini_chat.py	General-purpose chatbot powered by Google Gemini
OPENAIBOT.py	Banking-only chatbot, "EVA ChatBot", powered by OpenAI
Features
1. First Front-End App (firstapp.py)
Text input for your name
Text area for a few words about yourself
Submit button that displays the entered details for verification
2. Gemini AI Chatbot (gemini_chat.py)
Uses the gemini-3.5-flash model through the google-genai SDK
API key entered securely in the sidebar (masked input)
Chat history kept for the current session
Clear Chat button to reset the conversation
Loading spinner and error messages
A send Balloons button, just for fun
3. EVA Banking Chatbot (OPENAIBOT.py)
Uses the gpt-4o-mini model through the OpenAI SDK
A system prompt makes the assistant act as a banker named Eva
Politely declines questions unrelated to banking
Sends the conversation history with each request, so it remembers earlier messages
Prerequisites
Python 3.10 or later
A Google Gemini API key (for gemini_chat.py)
An OpenAI API key (for OPENAIBOT.py)
Installation
Clone or download this project and open the folder in a terminal (for example, the VS Code terminal).
Create a virtual environment:
bash
python -m venv venv
Activate it:
bash
# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
Install the dependencies:
bash
python -m pip install -U streamlit google-genai openai
API Key Setup
Gemini
Create an API key in Google AI Studio.
Run the app and paste the key into the sidebar.
OpenAI
Create an API key on the OpenAI Platform.
Save the key, and nothing else, in a text file such as GENAIKey.txt.
In OPENAIBOT.py, change the file path to match your computer:
python
f = open("path/to/your/GENAIKey.txt")

Security note: Never commit API keys to version control. Keep the key file outside the project folder, or add it to .gitignore.

How to Run

Run any one app with Streamlit:

bash
streamlit run firstapp.py
streamlit run gemini_chat.py
streamlit run OPENAIBOT.py

The app opens in your browser, by default at http://localhost:8501.

Troubleshooting
Problem	Solution
ModuleNotFoundError	Activate the virtual environment and reinstall the dependencies
streamlit command not recognised	Use python -m streamlit run <file>.py
FileNotFoundError in OPENAIBOT.py	Correct the path to your API key file
Authentication error	Check that the key is valid and has no extra spaces or blank lines
Gemini error after sending a message	Check the API key, model name and usage quota
Known Limitations
Chat history is lost when the browser session is refreshed.
gemini_chat.py displays past messages but sends only the latest prompt to the model, so it does not remember earlier context.
OPENAIBOT.py uses a hardcoded key file path.
OPENAIBOT.py wraps each new reply in {}, so it is shown as a Python set until the page reruns.
Future Improvements
Send conversation history to Gemini
Load API keys from environment variables or Streamlit secrets
Stream responses as they are generated
Add a requirements.txt file
Validate empty fields in the front-end form
