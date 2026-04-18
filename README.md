# 💰 FinPath – Goal-Based Finance Tracker

## 🚀 Overview
FinPath is a smart personal finance app that helps users understand how daily spending affects their long-term financial goals.

Instead of just tracking expenses, it shows:
👉 **How much each expense delays your goal**



## 🎯 Problem
Most people track expenses but don’t understand how their daily spending impacts future goals.


## 💡 Solution
FinPath helps users:
- Set a financial goal 🎯  
- Calculate required daily savings 💰  
- Track expenses 📉  
- See delay caused by spending ⏳  


## 🧠 Features

### 1️⃣ Goal Setup
- Enter goal amount
- Enter time (years)
- Get daily saving needed


### 2️⃣ Expense Tracking
- Add expenses
- Instantly see delay in days



### 3️⃣ Dashboard
- View goal details
- Daily saving
- Total expenses
- Total delay


## ⚙️ Tech Stack

- Android (Kotlin)
- Node.js
- Express.js
- REST APIs


## 🧪 API Endpoints

### POST /set-goal
```json
{
  "goalAmount": 100000,
  "years": 5
}
