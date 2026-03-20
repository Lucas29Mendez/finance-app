# Finance App (Stock Trading Simulator)

A web-based stock trading simulator built with Flask that allows users to manage a virtual portfolio by buying and selling stocks in real time.

This project was originally developed as part of Harvard's CS50 course and later refactored into a clean, standalone application.

---

## Features

* User registration and authentication
* Virtual cash balance system
* Buy stocks using real-time prices
* Sell stocks and update portfolio
* View current holdings and total portfolio value
* Transaction history tracking

---

## Tech Stack

* Backend: Python, Flask
* Database: SQLite
* Frontend: HTML, CSS (Jinja templates)
* Other: CS50 Finance API

---

## Project Structure

```id="y8q1z2"
finance-app/
│── app.py
│── helpers.py
│── requirements.txt
│── static/
│── templates/
│── README.md
│── .gitignore
│── LICENSE
```

---

## Installation & Setup

1. Clone the repository:

```bash id="n5j3kp"
git clone https://github.com/Lucas29Mendez/finance-app.git
cd finance-app
```

2. Install dependencies:

```bash id="2v8cml"
pip install -r requirements.txt
```

3. Run the application:

```bash id="k4x9pt"
flask run
```

4. Open your browser and go to:

```id="d9h2sa"
http://127.0.0.1:5000/
```

---

## How It Works

* Users create an account and receive a virtual cash balance
* Stock prices are retrieved using an API
* Transactions (buy/sell) are stored in a database
* Portfolio value updates dynamically based on current prices

---

## Future Improvements

* Add charts for portfolio performance
* Improve UI design
* Add dark mode
* Improve mobile responsiveness

---

## Notes

* This project is for educational purposes only (no real money involved)
* Originally built for CS50, then improved for portfolio use

---

## Author

Lucas Armando Mendez Estevez

---

## License

This project is licensed under the MIT License.
