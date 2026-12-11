# StockPulse Prophet

A real time stock price forecasting web application developed and maintained by Noble Singh. Using Facebook Prophet time series forecasting, this Python and Flask application models historical market trends and generates 30 day price projections for major publicly traded equities.

![StockPulse Prophet Interface](src/static/images/main_page.png)

## Key Features

* Real time stock market forecasting powered by the Facebook Prophet time series algorithm
* Interactive web interface built with Flask, HTML, and Bootstrap templates
* Multi variate single step forecasting strategy for US listed equities
* Visual model validation charts for major technology tickers including Meta, Microsoft, and Alphabet

## Technology Stack

* **Language:** Python
* **Forecasting Engine:** Facebook Prophet, Pandas, NumPy
* **Web Framework:** Flask, Jinja2 HTML Templates

## Model Validation Analysis

**Meta (FB) 30 Day Forecast Validation**
![FB Validation](src/static/images/fb_forecast_30_day_validation.png)

**Microsoft (MSFT) 30 Day Forecast Validation**
![MSFT Validation](src/static/images/msft_forecast_30day_validation.png)

**Alphabet (GOOGL) 30 Day Forecast Validation**
![GOOGL Validation](src/static/images/googl_forecast_30day_validation.png)

## Installation and Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/NobleSingh/StockPulse-Prophet.git
   cd StockPulse-Prophet
   ```
2. Create a Python environment and install dependencies:
   ```bash
   pip install -r REQUIREMENTS.txt
   ```
3. Launch the web server:
   ```bash
   python runserver.py
   ```

## Author

**Noble Singh**
Computer Engineering Graduate, Guru Nanak Dev University, Amritsar
* GitHub: [NobleSingh](https://github.com/NobleSingh)
* LinkedIn: [Noble Singh](https://www.linkedin.com/in/noble-singh-6248aa295)
* Email: noblesingh2003@gmail.com

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
