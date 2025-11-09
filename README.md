# 🤖 AI Assistant Chatbot

A simple AI chatbot for HR, IT, and organizational support.  
Built using **FastAPI** (backend) and **Streamlit** (frontend).  

---

## 📋 Features
- Upload and read **PDF** or **TXT** files  
- Ask questions based on the uploaded document  
- Get short summaries of documents  
- Works completely **offline** (no API key required)

---

## 🛠️ How to Run

### 1. Clone the repository
```bash
git clone https://github.com/Bharathraj2006/Employee-ChatBot.git
cd Employee-ChatBot
```

### 2. Create a virtual environment
```bash
python -m venv chatenv
chatenv\Scripts\activate    
 
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the backend
```bash
uvicorn simple_chatbot:app --reload --port 8000
```

### 5. Run the frontend
```bash
streamlit run app.py
```

---

## 📁 Project Structure
```
ai-chatbot/
├── app.py                
├── simple_chatbot.py     
├── file.txt 
├── requirements.txt      
└── README.md           
```

---

## Sample page:

### Answer from the document:
![alt text](<output/Screenshot 2025-11-09 141812.png>)
![alt text](<output/Screenshot 2025-11-09 141836.png>)
![alt text](<output/Screenshot 2025-11-09 141859.png>)

### Summarize
![alt text](<output/Screenshot 2025-11-09 141941.png>)

## 🧑‍💻 Developer
Created by Bharath Raj P 
For learning and hackathon purposes 🚀
