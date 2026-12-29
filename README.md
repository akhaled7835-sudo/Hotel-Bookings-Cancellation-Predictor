# Hotel Bookings Analysis & Cancellation Predictor (End-to-End) 🏨🤖

An end-to-end data science and analytics solution that cleans raw hotel booking data, visualizes performance in **Power BI**, stores structured records in a **Database**, and deploys a self-improving **Machine Learning Web App** to predict booking cancellations in real time.

🔗 **Live Demo:** [Try the Hotel Booking Cancellation Predictor](https://hotel-booking-cancellation-app7835.streamlit.app)

![Hotel Bookings Dashboard](final%20Dashboard.png)

## 🎯 Business Problem
With **87K recorded bookings**, an average daily rate (**ADR**) of **$106.46**, and an average lead time of **80 days**, hotel management faced a **27.5% cancellation rate**, causing major revenue losses. On top of that, the raw dataset suffered from heavy duplicates and missing values, making it difficult for decision-makers to identify cancellation patterns or intervene before a guest cancels.

## 🛠️ Tech Stack & End-to-End Workflow
1. **Excel & Python (`Hotel_Booking_Data_Cleaning.ipynb`):** Cleaned the raw dataset (`hotel_bookings.csv`) by removing duplicates, handling missing values, and exporting the cleaned data (`hotel_bookings_cleaned.csv`).
2. **Power BI:** Built an interactive executive dashboard tracking **Total Bookings (87K)**, **Cancellation Rate (27.5%)**, **ADR ($106.46)**, and **Avg Lead Time (80.0 Days)** with dynamic slicers.
3. **Database (SQL):** Stored the cleaned dataset in a structured relational database for seamless integration.
4. **Machine Learning (`HOTELSML_.ipynb`):** Trained a predictive classification model to estimate the cancellation probability of incoming bookings.
5. **Interactive Web App (Streamlit):** Deployed a bilingual (**Arabic / English**) web application where staff can input booking details, receive instant cancellation risk predictions, and continuously improve the model as new data is added.

## 💡 Business Impact
With this end-to-end system, hotel managers can now:
* **Predict high-risk cancellations in advance** and take proactive actions (such as confirmation calls or deposit requests) to reduce the **27.5%** cancellation rate.
* **Identify peak seasons, top booking channels, and high-cancellation segments in seconds** instead of manually reviewing thousands of spreadsheet rows.
* **Optimize pricing (ADR) and marketing budgets** based on real booking behavior across markets and hotel types.
* **Rely on a self-improving system** whose prediction accuracy gets stronger automatically as new data flows in.

## 🖼️ Web App Preview
![Hotel Booking Cancellation Predictor Web App](wepsite.png)

## 📂 Project Files
* `final Dashboard.png`: Power BI executive dashboard screenshot.
* `wepsite.png`: Live Streamlit web application screenshot.
* `Hotel_Booking_Data_Cleaning.ipynb`: Python notebook for data cleaning and preprocessing.
* `HOTELSML_.ipynb`: Python notebook for Machine Learning model training and evaluation.
* `hotel_bookings.csv`: Raw dataset file.
* `hotel_bookings_cleaned.csv`: Cleaned dataset ready for analysis and modeling.
