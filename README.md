# NEPSE Analyzer

This project analyzes NEPSE stock data.

## Features
- Stock price analysis
- Graph visualization
Uploaded image
अब के गर्ने हो 

तिमीले GitHub मा project बनाइसक्यौ 👍 अब next stepहरू यी हुन्:

🔹 1. README थप (अति important)
तिम्रो screenshot मा “Add a README” देखिएको छ — यहीबाट सुरु गर।
async function loadLive(){
  try{
    let res = await fetch("https://nepse-data-api.vercel.app/api/todaysprice");
    let data = await res.json();

    stocks = data.slice(0,10).map(d=>{
      let prices = [d.open, d.min, d.max, d.close];

      return {
        name: d.symbol,
        price: d.close,
        prevPrice: d.open,
        ma: calculateMA(prices),
        volume: d.volume,
        avgVolume: d.volume*0.8,
        rsi: calculateRSI(prices),
        resistance: d.max,
        support: d.min
      };
    });

    runAI();

  }catch(e){
    alert("Live data failed ❌");
  }
}
README मा लेख:

Project के हो (NEPSE analyzer)

के काम गर्छ

कसरी चलाउने

Screenshot (भए राम्रो)

👉 उदाहरण:

# NEPSE Analyzer

This project analyzes NEPSE stock data.

## Features
- Stock price analysis
- Graph visualization

## How to use
Open NEPSE-Analyzer.html in browser
🔹 2. HTML file check गर
तिमीले NEPSE-Analyzer.html राखेको छौ:

Browser मा open गरेर check गर काम गर्छ कि गर्दैन

यदि JavaScript/CSS छुटेको छ भने add गर

🔹 3. Live बनाउ (GitHub Pages)
तिमी चाहन्छौ भने website जस्तो चलाउन सक्छौ:

Steps:

Settings → Pages

Branch = main

Save

👉 त्यसपछि link आउँछ:
https://username.github.io/repo-name

🔹 4. Project improve गर
अब upgrade गर्न सक्छौ:

📊 Chart (Chart.js प्रयोग गरेर)

📡 Live NEPSE data (API बाट)

🎨 UI राम्रो बनाउने

🔹 5. Share गर
साथीहरूसँग share गर

LinkedIn / Facebook मा राख

Feedback लिउ

यदि चाह्यो भने म तिम्रो README पूरा लेखिदिन्छु वा project upgrade (chart, API) पनि step-by-step गराइदिन्छु।


Uploaded image
आती उपयोगी बनाउन के के थप गर्ने

राम्रै progress गरिरहेको छौ 🔥 अब तिम्रो NEPSE Analyzer लाई useful + powerful बनाउन यी features add गर:

🚀 1. Real-time / Latest Data
अहिले static जस्तो देखिन्छ।
👉 अब:

NEPSE API बाट data fetch गर

Auto refresh (जस्तै: 10 sec मा update)

📊 2. Advanced Charts
Simple graph भन्दा:

Line chart (price trend)

Candlestick chart (pro level 📈)

Volume chart

👉 Library use गर:

Chart.js (easy)

वा TradingView (advanced)

🔍 3. Stock Search + Filter
User-friendly बनाउने:

Stock symbol search (e.g. NABIL, NICA)

Sector filter (Banking, Hydropower)

📈 4. Indicators (pro feature)
यो add गरेपछि project next level जान्छ:

Moving Average (MA)

RSI (Relative Strength Index)

MACD

🔔 5. Buy/Sell Signal (simple logic)
Example:

Price > MA → Buy signal

Price < MA → Sell signal

👉 यसले project practical बनाउँछ 💡

🧠 6. Prediction (optional but powerful)
Simple trend prediction (linear regression)

“Tomorrow price estimate”

🎨 7. UI Improve
Dark mode 🌙

Clean dashboard layout

Cards (price, change, volume)

📱 8. Mobile Friendly
Responsive बनाउ:

Mobile मा राम्रो देखिनुपर्छ

🌐 9. Deploy + Share
तिमीले already GitHub Pages deploy गरिसकेको छौ 👍
👉 अब:

Link share गर

Portfolio मा राख

⭐ Bonus (Pro Level)
Watchlist system

Save favorite stocks

Login system (later)

## 🌐 Live Demhttps://regminabaraj343.github.io/Nepse-analizer/NEPSE-Analyzer.html

## 📊 Tech Stack
- HTML
- CSS
- JavaScript
- Chart.js

## 🔮 Future Improvements
- Real-time NEPSE API
- Buy/Sell signals
- Watchlist system
- Prediction system

## How to use
Open NEPSE-Analyzer.html in browser
