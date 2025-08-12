How to run the project on Mac:

Create a virtual environment:
    python3 -m venv rasa_env
    
Activate the virtual environment:
    source rasa_env/bin/activate
    
Install the required packages:
    pip install -r requirements.txt
    
Train the Rasa model:
    rasa train
    
Start the action server (in a new terminal window/tab):
    rasa run actions
    
Run the chatbot in shell mode:
    rasa shell

<img width="1359" height="575" alt="Screenshot 2025-08-12 at 2 27 11 PM" src="https://github.com/user-attachments/assets/34a98991-e3b0-4f73-9b3b-e4cd35808566" />
