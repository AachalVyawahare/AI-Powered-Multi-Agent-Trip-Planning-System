# 🤖 AI Trip Planner

An intelligent **multi-agent AI system** that generates complete, personalized travel plans, including destination suggestions, budget estimates, weather forecasts, hotel recommendations, and a detailed day-wise itinerary, all from a single user request.

> Final Year Project | Agentic AI | Python (Flask) + Mistral AI + MongoDB

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [System Architecture](#-system-architecture)
- [Agents](#-agents)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation & Setup](#-installation--setup)
- [Environment Variables](#-environment-variables)
- [Usage](#-usage)
- [Screenshots](#-screenshots)
- [Future Scope](#-future-scope)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

---

## 📖 Overview

Planning a trip usually means juggling many tabs: destinations, hotel prices, weather, budgets, and day-by-day schedules. **AI Trip Planner** automates this entire workflow using a team of specialized AI agents that collaborate to produce a ready-to-use travel plan.

The user simply enters their preferences (source, destination or interests, dates, budget, number of travelers), and the system returns a complete plan that can be **downloaded as a PDF** or **sent directly to their email**.

---

## 🚀 Features

- 🧠 **Multi-Agent Architecture**: specialized agents handle destinations, budget, weather, hotels, and itinerary
- ⚡ **Real-Time Planning**: plans are generated on demand using live weather and LLM reasoning
- 🗺️ **Day-Wise Itinerary**: structured morning / afternoon / evening schedule for every day
- 💰 **Smart Budget Estimation**: breakdown across travel, stay, food, and activities
- 🌦️ **Weather Insights**: forecast for the selected destination and travel dates
- 🏨 **Hotel Recommendations**: options matched to the user's budget
- 📄 **PDF Generation**: download your complete trip plan
- 📧 **Email Integration**: receive the plan directly in your inbox
- 🔐 **User Authentication**: secure signup / login with saved trip history
- 🎨 **Responsive UI**: clean frontend built with HTML, CSS, and JavaScript

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    U[👤 User] --> F[Frontend: HTML / CSS / JS]
    F --> B[Flask Backend]
    B --> A[(MongoDB: Users & Trips)]
    B --> O[🎯 Orchestrator Agent]

    O --> D[🌍 Destination Agent]
    O --> BU[💰 Budget Agent]
    O --> W[🌦️ Weather Agent]
    O --> H[🏨 Hotel Agent]
    O --> I[🗓️ Itinerary Agent]

    D --> M[Mistral AI LLM]
    BU --> M
    W --> API[Weather API]
    H --> M
    I --> M

    O --> R[Final Trip Plan]
    R --> P[📄 PDF Generator]
    R --> E[📧 Email Service]
```

**Workflow**

1. The user submits trip preferences through the web interface.
2. The **Orchestrator Agent** receives the request and delegates tasks to the specialized agents.
3. Each agent works on its own part of the plan using Mistral AI (and external APIs where needed).
4. The orchestrator merges all outputs into one coherent trip plan.
5. The plan is stored in MongoDB and can be exported as PDF or emailed to the user.

---

## 🤝 Agents

| Agent | Responsibility |
|-------|----------------|
| 🎯 **Orchestrator Agent** | Coordinates all agents, passes shared context, and assembles the final plan |
| 🌍 **Destination Agent** | Suggests destinations and attractions based on interests, season, and budget |
| 💰 **Budget Agent** | Estimates and breaks down costs (transport, stay, food, activities) |
| 🌦️ **Weather Agent** | Fetches and summarizes weather conditions for the travel dates |
| 🏨 **Hotel Agent** | Recommends accommodations that fit the budget and preferences |
| 🗓️ **Itinerary Agent** | Builds a detailed day-wise schedule using the outputs of other agents |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Python, Flask |
| **LLM** | Mistral AI |
| **Database** | MongoDB |
| **Frontend** | HTML, CSS, JavaScript |
| **PDF Generation** | ReportLab / FPDF *(update to what you used)* |
| **Email** | SMTP (smtplib / Flask-Mail) *(update to what you used)* |
| **Authentication** | Flask sessions / JWT with hashed passwords *(update to what you used)* |

---

## 📂 Project Structure

> Adjust this to match your actual folder layout.

```
ai-trip-planner/
│
├── app.py                  # Flask application entry point
├── requirements.txt        # Python dependencies
├── .env                    # Environment variables (not committed)
├── .env.example            # Sample environment file
│
├── agents/
│   ├── orchestrator.py
│   ├── destination_agent.py
│   ├── budget_agent.py
│   ├── weather_agent.py
│   ├── hotel_agent.py
│   └── itinerary_agent.py
│
├── utils/
│   ├── pdf_generator.py
│   ├── email_service.py
│   └── db.py
│
├── templates/              # HTML templates
├── static/                 # CSS, JS, images
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.9 or higher
- MongoDB (local installation or [MongoDB Atlas](https://www.mongodb.com/atlas))
- A [Mistral AI](https://console.mistral.ai/) API key
- An email account with an app password (for the email feature)

### Steps

**1. Clone the repository**

```bash
git clone https://github.com/<your-username>/ai-trip-planner.git
cd ai-trip-planner
```

**2. Create and activate a virtual environment** *(recommended)*

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file in the project root (see the section below).

**5. Run the application**

```bash
python app.py
```

**6. Open in your browser**

```
http://127.0.0.1:5000
```

---

## 🔑 Environment Variables

Create a `.env` file in the root directory:

```env
# Mistral AI
MISTRAL_API_KEY=your_mistral_api_key

# MongoDB
MONGO_URI=mongodb://localhost:27017/
DB_NAME=trip_planner

# Flask
SECRET_KEY=your_secret_key

# Email (SMTP)
EMAIL_ADDRESS=your_email@gmail.com
EMAIL_PASSWORD=your_app_password

# Weather API (if used)
WEATHER_API_KEY=your_weather_api_key
```

> ⚠️ **Never commit your `.env` file.** Add it to `.gitignore`.

---

## 💡 Usage

1. **Sign up / Log in** to your account.
2. Enter your trip details: destination (or interests), dates, budget, and number of travelers.
3. Click **Generate Plan**.
4. Review the generated plan: destinations, budget, weather, hotels, and the day-wise itinerary.
5. **Download as PDF** or **Send to Email**.
6. Access previously generated plans from your dashboard.

### Example Input

```
Destination : Goa
Duration    : 4 days
Budget      : ₹25,000
Travelers   : 2
Interests   : Beaches, nightlife, local food
```

### Example Output (summary)

- 📍 Recommended places and best areas to stay
- 💰 Budget breakdown (stay, travel, food, activities)
- 🌦️ Weather forecast for the travel dates
- 🏨 Suggested hotels within budget
- 🗓️ Day 1 → Day 4 detailed itinerary

---

## 📸 Screenshots

> Add screenshots of your project here.

| Login Page | Trip Input Form |
|:---:|:---:|
| ![Login](screenshots/login.png) | ![Form](screenshots/form.png) |

| Generated Plan | PDF Output |
|:---:|:---:|
| ![Plan](screenshots/plan.png) | ![PDF](screenshots/pdf.png) |

---

## 🔮 Future Scope

- ✈️ Live flight and train price integration
- 🗺️ Interactive map view with route optimization (Google Maps / Mapbox)
- 🌐 Multi-language support
- 📱 Mobile application (React Native / Flutter)
- 💳 Booking integration for hotels and transport
- 👥 Collaborative trip planning with shared plans
- 🧳 Personalized recommendations based on past trips

---

## 🤲 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📜 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Your Name**
Final Year B.E. / B.Tech, *Your Department*, *Your College Name*

- GitHub: [@your-username](https://github.com/your-username)
- LinkedIn: [your-profile](https://linkedin.com/in/your-profile)
- Email: your_email@example.com

---

⭐ If you found this project useful, please consider giving it a star!
