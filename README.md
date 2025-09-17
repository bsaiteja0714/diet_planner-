# Personal Diet Planner

Personal Diet Planner is a web application designed to help users track their daily nutrition and meals using both AI-powered food recognition and manual entry. The project provides a modern, interactive interface for logging meals, visualizing nutritional progress, and receiving dietary guidance.

## Features

- **AI Food Recognition:** Capture or upload images of your meals and let the app identify food items and estimate nutritional values using AI.
- **Manual Meal Entry:** Add meals manually with detailed nutritional information.
- **Meal Logging:** Keep a record of all meals consumed throughout the day.
- **Progress Visualization:** View charts and summaries of your daily calorie and macronutrient intake.
- **Diet Assistant Chat:** Interact with an AI assistant for meal suggestions, nutrition questions, and more.
- **Modern UI:** Responsive layout with glowing card effects and polished buttons for an engaging user experience.

## Folder Structure

```
diet-planner/
│
├── app.py                  # Main Flask backend application
├── requirements.txt        # Python dependencies
├── .env                    # Environment variables (API keys, etc.)
│
├── templates/
│   └── index.html          # Main HTML template
│
├── static/
│   ├── style.css           # CSS styles
│   └── script.js           # JavaScript logic
│
└── README.md               # Project documentation
```

## Getting Started

1. **Clone the repository:**
   ```
   git clone https://github.com/yourusername/diet-planner.git
   cd diet-planner
   ```

2. **Set up a virtual environment:**
   ```
   python -m venv .venv
   .venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   - Create a `.env` file in the project root.
   - Add your API key(s), for example:
     ```
     GROQ_API_KEY=your_groq_api_key_here
     ```

5. **Run the app:**
   ```
   python app.py
   ```
   - Open your browser and go to `http://127.0.0.1:5000/`

## Usage

- **Capture or Upload Food Images:** Use your webcam or upload images to analyze meals.
- **Log Meals:** Add meals either automatically (via AI) or manually.
- **Track Progress:** View your daily nutritional intake and progress charts.
- **Chat with Assistant:** Get dietary advice or meal suggestions from the built-in AI assistant.

## Technologies Used

- **Backend:** Flask (Python)
- **Frontend:** HTML, CSS, JavaScript
- **AI Integration:** Groq API (or similar for food recognition)
- **Charts:** Chart.js

## License

This project is for educational and personal use. Please keep your API keys secure and do not share them publicly.

---

Feel free to contribute or customize the app for your own dietary tracking needs!
