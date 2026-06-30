# Aicomplaint — Smart Complaint Classification System

An AI-powered complaint management web application that automatically classifies college complaints into departments using Machine Learning, generates ticket IDs, notifies the responsible department via email, and provides an admin dashboard for tracking and resolving tickets.

---

## Features

- **AI Classification** — TF-IDF + Multinomial Naive Bayes model classifies complaints into departments (Network, Electricity, Academic, Canteen, Maintenance)
- **Confidence Scoring** — Returns per-class probabilities; flags low-confidence predictions for human review
- **Ticket Management** — Auto-generates unique ticket IDs and stores them in a SQLite database
- **Email Notifications** — Sends email alerts to the responsible department inbox on new ticket creation
- **Admin Dashboard** — View all tickets, filter by status, resolve tickets, and override department assignment
- **Statistics API** — Real-time stats: tickets by category, status breakdown, average confidence
- **Auto-Retraining** — `retrain.py` merges human-verified resolved tickets back into training data and retrains the model

---

## Project Structure

```
Aicomplaint/
└── complaint_classifier/
    ├── app.py              # Flask web app (routes, API, DB logic)
    ├── train.py            # Train the ML model from complaints.csv
    ├── retrain.py          # Retrain model using resolved tickets from DB
    ├── predict.py          # Load model and classify complaint text
    ├── notify.py           # Send email notifications via SMTP
    ├── requirements.txt    # Python dependencies
    ├── complaints.db       # SQLite database (auto-created)
    ├── data/
    │   └── complaints.csv  # Labelled training dataset
    ├── model/
    │   ├── classifier.pkl  # Trained Naive Bayes model
    │   └── vectorizer.pkl  # TF-IDF vectorizer
    ├── templates/
    │   ├── index.html      # User complaint submission page
    │   └── admin.html      # Admin dashboard
    └── static/
        └── style.css       # Stylesheet
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python, Flask |
| ML Model | scikit-learn (TF-IDF + Multinomial Naive Bayes) |
| Database | SQLite |
| Frontend | HTML, CSS, JavaScript |
| Notifications | SMTP (Gmail) |
| Model Storage | joblib |

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/BRIJESHTHEPOWER/Aicomplaint.git
cd Aicomplaint/complaint_classifier
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Train the model

```bash
python train.py
```

This reads `data/complaints.csv`, trains a TF-IDF + Naive Bayes classifier, and saves `model/classifier.pkl` and `model/vectorizer.pkl`.

### 4. (Optional) Configure email notifications

Set environment variables before running the app:

```bash
set SMTP_USER=your_email@gmail.com
set SMTP_PASS=your_app_password
```

If not set, the app logs notifications to the console instead of sending emails.

### 5. Run the Flask app

```bash
python app.py
```

Visit `http://localhost:5000` in your browser.

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/classify` | Submit a complaint for classification |
| `GET` | `/api/tickets` | List all tickets (optional `?status=` filter) |
| `PATCH` | `/api/tickets/<id>/resolve` | Resolve a ticket (optionally override category) |
| `GET` | `/api/stats` | Get statistics (by category, status, confidence) |

### Example: Submit a complaint

```bash
curl -X POST http://localhost:5000/api/classify \
     -H "Content-Type: application/json" \
     -d '{"complaint": "The Wi-Fi in the library has been down for three days."}'
```

**Response:**
```json
{
  "ticket_id": "AB12CD34",
  "category": "Network",
  "confidence": 0.923,
  "all_probs": {"Network": 0.923, "Electricity": 0.031, ...},
  "needs_review": false,
  "status": "open"
}
```

---

## Departments

| Department | Handles |
|-----------|---------|
| Network | Wi-Fi, internet, connectivity issues |
| Electricity | Power, lighting, electrical faults |
| Academic | Classes, faculty, curriculum issues |
| Canteen | Food quality, mess, cafeteria |
| Maintenance | Infrastructure, plumbing, cleanliness |

---

## Retraining the Model

After resolving tickets in the admin dashboard, you can retrain the model to include human-verified labels:

```bash
python retrain.py
```

This merges the original `complaints.csv` with resolved tickets from the database and overwrites the saved model artifacts.

---

## Requirements

```
flask
scikit-learn
pandas
joblib
```

---

## License

This project is open-source and available under the [MIT License](LICENSE).
