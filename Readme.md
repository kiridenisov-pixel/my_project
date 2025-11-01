# My Webservice

A minimal Flask web app deployable to [Render.com](https://render.com).

## Setup

1. **Clone the repository** (if you haven’t already):
git clone <your-repo-url>
cd <your-repo-folder>


2. **Create a virtual environment** (optional but recommended):
- Windows:
  ```
  python -m venv venv
  venv\Scripts\activate
  ```
- macOS/Linux:
  ```
  python -m venv venv
  source venv/bin/activate
  ```

3. **Install dependencies:**
pip install -r requirements.txt


4. **Run the app locally:**
python app.py

markdown
Copy code

5. **Open your browser** and visit:
http://127.0.0.1:5000


You should see the homepage: "🚀 Hello from Render + Flask!"


## Deployment

1. Push the project to a **GitHub repository**.

2. Go to [Render.com](https://render.com) → **New → Web Service**.

3. **Connect your GitHub repository**.

4. Render will detect `render.yaml` and automatically:
- Install dependencies
- Start the app with `gunicorn`

5. After a few moments, your web service will be live at the Render-generated URL.


## Project Structure

my-webservice/
├── app.py # Main Flask application
├── requirements.txt # Python dependencies
├── templates/
│ └── index.html # Homepage HTML
├── static/
│ └── style.css # CSS styling
├── render.yaml # Render deployment config
└── README.md # This documentation

## Notes

- Make sure Python 3.10+ is installed.
- `render.yaml` handles the build and start commands for Render deployment.
- You can add more routes or API endpoints as needed.