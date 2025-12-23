# 🏨 Hotel Booking Data Analysis (EDA)

## 📌 Project Overview
This project performs an **Exploratory Data Analysis (EDA)** on hotel booking data to identify key factors influencing **reservation cancellations** and **Average Daily Rate (ADR)**.  
The goal is to generate **actionable business insights** that help hotels reduce cancellations, optimize pricing, and improve revenue forecasting.

The dataset includes booking records for **Resort Hotels** and **City Hotels**, covering customer demographics, booking behavior, pricing, market segments, and geographic origin.

---

## 🎯 Business Problem
Hotel booking cancellations negatively affect:
- Revenue realization  
- Demand forecasting  
- Operational efficiency  

### Core challenges:
- High overall cancellation rate (~37%)
- Higher cancellations in **City Hotels**
- Price-sensitive customer behavior
- Seasonal and market-driven cancellation patterns

---

## 🔍 Research Questions
1. Which factors contribute most to booking cancellations?
2. How does booking behavior vary across market segments and distribution channels?
3. How does cancellation behavior differ by country?
4. What is the relationship between **Average Daily Rate (ADR)** and cancellations?

---

## 📊 Key Analyses Performed
- Reservation status by hotel type
- Monthly booking vs cancellation trends
- ADR comparison for canceled vs non-canceled bookings
- Country-wise cancellation analysis
- Market segment and distribution channel analysis

---

## 📈 Key Findings

### 1️⃣ Cancellation Overview
- **Overall cancellation rate:** ~37%
- **Confirmed bookings:** ~63%
- A significant portion of bookings fail to convert into revenue

### 2️⃣ Hotel Type Comparison
- **City Hotels:** Higher cancellation rates
- **Resort Hotels:** ~28% cancellation rate
- Indicates distinct customer intent and booking behavior

### 3️⃣ Pricing (ADR) Insights
- Higher ADR is strongly associated with higher cancellations
- Price sensitivity is a major driver of booking drop-offs

### 4️⃣ Market Segment Insights
- **Online Travel Agents (OTA):** Highest booking volume
- **Offline Travel Agents:** Strong contributors
- **Direct bookings:** Lower cancellation tendency

### 5️⃣ Temporal & Seasonal Patterns
- **August:** Highest confirmed reservations
- **January:** Highest cancellations
- Seasonal demand heavily influences booking reliability

### 6️⃣ Geographic Insights
- **Portugal** has the highest number of canceled reservations
- Regional behavior impacts revenue predictability

---

## 💡 Business Recommendations

### 🔹 Reduce Cancellations
- Introduce non-refundable rates for early bookings
- Apply flexible cancellation policies selectively
- Use predictive indicators to flag high-risk bookings

### 🔹 Optimize Pricing Strategy
- Implement dynamic pricing during high-cancellation periods
- Offer early-bird discounts for direct bookings

### 🔹 Improve Distribution Strategy
- Strengthen offline travel agent partnerships
- Optimize OTA pricing and cancellation rules
- Promote direct booking incentives

### 🔹 Target High-Value Markets
- Focus marketing on low-cancellation regions
- Personalize offers by country and market segment

### 🔹 Seasonal Optimization
- Align inventory and staffing with seasonal cancellation trends
- Run targeted promotions during high-cancellation months

---

## 🛠️ Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📂 Repository Structure
```
├── data/
│   └── hotel_bookings.csv
├── notebooks/
│   └── Hotel_Booking_EDA.ipynb
├── reports/
│   └── EDA_Hotel_Booking_Report.docx
├── images/
│   └── visualizations.png
└── README.md
```

---

## 🚀 How to Run the Project
1. Clone the repository
   ```bash
   git clone https://github.com/your-username/hotel-booking-eda.git
   ```
2. Install dependencies
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Launch Jupyter Notebook
   ```bash
   jupyter notebook
   ```
4. Open and run `Hotel_Booking_EDA.ipynb`

---

## 📌 Conclusion
Hotel booking cancellations pose a major revenue risk. This analysis demonstrates that **pricing, hotel type, seasonality, and booking channels** significantly influence cancellations.  
Applying targeted pricing, channel optimization, and seasonal strategies can lead to **measurable revenue improvements**.

---

## 📬 Contact
**Abhinav Bhatnagar**  
LinkedIn | GitHub
