# 🚀 Crypto Tracker

A responsive, real-time cryptocurrency tracking dashboard built with **React.js** that fetches live market data and historical price charts using the **CoinGecko API**.

<img width="1435" height="795" alt="image" src="https://github.com/user-attachments/assets/06df56eb-f98a-40e1-88f0-0a73503b2d0b" />
<img width="917" height="832" alt="image" src="https://github.com/user-attachments/assets/ae13d2a8-81e5-45a9-83ee-f6ba9433f856" />




## ✨ Features

- **Live Market Data:** Tracks the top 100 cryptocurrencies by market cap, displaying current prices, 24-hour percentage changes, total market capitalization, and 24-hour trading volume.
- **Auto-Refreshing Prices:** Automatically updates market data every 30 seconds to keep prices current.
- **Search & Multi-Criteria Sorting:** Filter cryptocurrencies instantly by name/ticker or sort by **Rank**, **Name**, **Price (Low to High / High to Low)**, **24h Change**, and **Market Cap**.
- **Flexible Layouts:** Switch seamlessly between **Grid View** and **List View**.
- **Interactive Market Charts:** Click on any cryptocurrency to view detailed metrics and historical price trend charts.

## 🛠️ Tech Stack

- **Frontend:** React.js, JavaScript (ES6+), HTML5, CSS3
- **Build Tool:** Vite
- **Data Source:** [CoinGecko Public API](https://www.coingecko.com/en/api)

## 🚀 Getting Started

Follow these steps to run the project locally on your machine.

### Prerequisites

- **Node.js** (v16 or higher recommended)
- **npm** or **yarn**

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
   cd your-repo-name
   
2. Install dependencies:
  Bash : 
  -     npm install

3. Start the development server:
  Bash : 
  -     npm run dev
   
4. Open your browser and navigate to http://localhost:5173.

📡 API Reference
  This project uses the CoinGecko API to fetch:

    - Market listings (/coins/markets) for the top 100 coins

    - Individual coin metadata and historical market chart data (/coins/{id}/market_chart)
      Note: Because this app relies on CoinGecko's free public API tier, rapid page reloads or excessive requests may temporarily trigger API rate limits (429 Too Many Requests).

🤝 Contributing
  Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

📄 License
  This project is open source and available under the MIT License.
