# ✈️ Exploratory Data Analysis

This exploratory data analysis (EDA) is performed on a dataset obtained from Kaggle: [Airline Delay and Cancellation Data 2009–2018](https://www.kaggle.com/datasets/yuanyuwendymu/airline-delay-and-cancellation-data-2009-2018?resource=download). The dataset includes information about flights departing from 380 U.S. airports and contains features such as:

- 🛫 Airline of the flight  
- 🛬 Departure and arrival airports  
- ⏰ Scheduled and actual departure/arrival times  
- 🕓 Flight delays  
- ❌ Flight cancellations and reasons for cancellation  

The dataset is large, with **61,556,964 entries** and **28 features**. Therefore, Apache Spark was used for efficient data analysis.

## 📊 Analysis Performed

- ✅ **Percentage of cancelled vs. non-cancelled flights**
- 📉 **Percentage of cancelled flights by reason for cancellation**
- 🌅 **Scheduled departure time categories (Morning, Afternoon, Evening, Night)**  
  → Percentage of **delayed departures** in each time slot

- 🌇 **Scheduled arrival time categories (Morning, Afternoon, Evening, Night)**  
  → Percentage of **delayed arrivals** in each time slot

- 🌃 **Scheduled departure time categories (Morning, Afternoon, Evening, Night)**  
  → Percentage of **cancelled flights** in each time slot

- 🗺️ **Distribution of departed flight counts across the U.S. map**  
  - 📍 Airport locations for 370 airports were obtained from this dataset: [U.S. Airports](https://www.kaggle.com/datasets/nancyalaswad90/us-airports)  
  - ✏️ Remaining 10 airport locations were updated manually  
  - 📌 Map visualization created using **Plotly**
