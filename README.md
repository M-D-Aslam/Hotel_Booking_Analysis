# 🏨 Hotel Booking Analytics: Cancellations, Channels and Profitability

> An end-to-end exploratory data analysis of **30,000 hotel bookings** from an online travel platform. It looks at why bookings get cancelled, which channels and room types perform best, and what the business can do to protect revenue.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-teal)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)

---
## 🔍 Project Overview

Online travel platforms earn money only when a booking turns into a stay. Every cancellation or failed payment is lost revenue, wasted marketing spend, and a room inventory slot that may go unsold.

This project analyses booking transactions across **3 booking channels**, **3 room types**, **4 star-rating tiers**, **10 US cities** and **4 payment methods** over **13 months (Apr 2024 – Apr 2025)**. It answers three business questions:

1. **What is happening?** Booking, revenue and cancellation patterns.
2. **Why is it happening?** Root causes behind cancellations and channel performance.
3. **What should the business do?** Practical recommendations on cancellations, profitability, pricing and channel strategy.

### Headline numbers

| Metric | Value |
|---|---|
| Total bookings | 30,000 |
| Gross booking revenue (selling price) | **~$885M** |
| Confirmed bookings | 72.2% |
| Cancelled bookings | **20.2%** |
| Failed bookings | 7.5% |
| Average profit margin | ~23.6% of selling price |
| Average length of stay | ~4 nights |

**More than 1 in 4 bookings (27.7%) never turn into a stay.** That gap is the core problem this project looks at.

---

## 💡 Why This Project?

- **Cancellations are one of the biggest revenue leaks in hospitality.** Industry cancellation rates commonly sit between 20% and 40%. A platform that cuts this even by a few points recovers millions.
- **The questions are the ones a real business analyst gets asked.** "Which channel should we invest in?", "Why did cancellations jump last summer?", "Are our discounts working?"
- **It covers the full analyst workflow.** Data cleaning, feature engineering, EDA, visualization, root-cause thinking and recommendations, not just charts.

---

## ⭐ What Makes It Different

Most hotel-booking projects on GitHub stop at "here are 10 charts." This one goes further:

- **Business-first framing.** Every chart is tied to a question, an observation, a root cause and a recommendation.
- **Engineered features, not just raw columns.** Lead time, length of stay, profit margin, booking-window buckets and cancellation flags are all built in a dedicated feature-creation notebook.
- **Cross-segment analysis.** Channel × room type cancellation rates reveal combinations that a single-dimension view hides (for example, Travel Agent + Standard rooms cancel at **31%**, Web + Deluxe at only **13%**).
- **Time-based root cause.** Cancellations are broken down by booking month to spot seasonal spikes in summer and the year-end holidays.
- **Honest about the data.** A dedicated section flags data quality issues and how they affect the conclusions, which is what a real analyst would do before presenting to stakeholders.
- **A 12-panel executive dashboard** that summarises the whole story in one image.

---

## 📂 Dataset

**File:** `Hotel_bookings_final.csv` · **Rows:** 30,000 · **Columns:** 24

| Column group | Columns |
|---|---|
| Customer and property | `customer_id`, `property_id`, `city`, `star_rating` |
| Dates | `booking_date`, `check_in_date`, `check_out_date`, `travel_date` |
| Booking details | `room_type`, `num_rooms_booked`, `stay_type`, `booking_channel`, `channel_of_booking` |
| Financials | `booking_value`, `costprice`, `markup`, `selling_price`, `cashback`, `coupon_redeem`, `Coupon USed?` |
| Payment and outcome | `payment_method`, `booking_status`, `refund_status`, `refund_amount` |

---

## 🛠 Tools and Tech Stack

| Tool | Purpose |
|---|---|
| **Python** | Core analysis language |
| **Pandas, NumPy** | Data cleaning, transformation, aggregation |
| **Matplotlib, Seaborn** | Visualizations and the 12-panel dashboard |
| **Jupyter Notebook** | Interactive analysis and documentation |

---

## 🧭 Approach / Methodology

```
Raw CSV ──► Data Cleaning ──► Feature Engineering ──► EDA ──► Root Cause Analysis ──► Recommendations
```

**1. Data cleaning**
- Parsed all date columns (DD-MM-YYYY format) to datetime.
- Checked for nulls. `check_in_date` / `check_out_date` are missing for most cancelled and failed bookings, which is expected since no stay took place.
- Standardised categorical labels and checked for duplicates.

**2. Feature engineering** (`Feature_Creation.ipynb`)
- `is_cancelled`: binary flag from `booking_status`
- `booking_lead_time`: days between booking and check-in
- `length_of_stay`: nights between check-in and check-out
- `profit_margin`: markup as a % of selling price
- `booking_window`: Last Minute (0–7d), Short (8–30d), Medium (31–60d), Long (60d+)
- Booking month / quarter for time-series analysis

**3. Exploratory data analysis** (`python_code.ipynb`)
- Revenue and cancellation by channel, room type, star rating, city, stay type and payment method
- Distribution analysis of lead time and length of stay
- Correlation matrix of key numeric metrics
- Cross-tab analysis (channel × room type) and monthly trend analysis

**4. Insight synthesis**
- Observations → root causes → business recommendations

---

## 📊 Dashboard

![Hotel Booking Analytics Dashboard](Graph%20visualizations.png)

The dashboard covers: revenue by channel · cancellation rate by channel · booking status split · revenue by room type · profit margin by star rating · cancellation by booking window · top cities by revenue · revenue by stay type · bookings by payment method · lead time distribution · length of stay distribution · correlation matrix.

---

## 🔑 Key Observations

### 1. Booking patterns across channels

| Channel | Bookings | Share | Revenue | Cancellation rate |
|---|---|---|---|---|
| **Web** | 15,001 | 50% | **$444.0M** | **17.6%** ✅ |
| Mobile App | 12,009 | 40% | $353.3M | 21.6% |
| Travel Agent | 2,990 | 10% | $87.8M | **27.9%** ⚠️ |

- **Web is the strongest channel**: half of all bookings, half of all revenue, and the lowest cancellation rate.
- **Travel Agents cancel 58% more often than Web** (27.9% vs 17.6%) and bring in only 10% of revenue.
- Average booking value is almost the same across channels (~$29.4K–$29.6K). The difference between channels comes from **volume and reliability, not ticket size**.

### 2. Booking patterns across room types

| Room type | Bookings | Share | Cancellation rate |
|---|---|---|---|
| **Standard** | 16,552 | 55% | **23.3%** ⚠️ |
| Deluxe | 10,478 | 35% | **16.0%** ✅ |
| Suite | 2,970 | 10% | 18.0% |

- **Standard rooms drive the most revenue** (~$490M) but also cancel the most.
- **Deluxe guests are the most committed**: lowest cancellation rate of any room type.

### 3. Booking patterns across star ratings

| Star rating | Bookings | Cancellation rate |
|---|---|---|
| 2★ | 2,995 | 19.8% |
| 3★ | 10,460 | 20.2% |
| 4★ | 12,034 | 20.0% |
| 5★ | 4,511 | **21.3%** |

- **3★ and 4★ properties make up 75% of demand.** The mid-market is the platform's core.
- Profit margin is essentially **flat (~23.6%) across all star ratings**. The line chart looks volatile only because the y-axis is zoomed in to the 5th decimal place.
- 5★ hotels have a slightly higher cancellation rate.

### 4. Cancellation behaviour

- **20.2% of bookings are cancelled and 7.5% fail.** Combined, 27.7% of bookings produce no stay.
- **Strong seasonal spikes by booking month:**

| Booking month | Cancellation rate |
|---|---|
| Apr – Jun 2024 | 16–17% |
| **Jul 2024** | **30.3%** 🔺 |
| **Aug 2024** | **28.8%** 🔺 |
| Sep – Nov 2024 | 16–18% |
| **Dec 2024** | **25.8%** 🔺 |
| **Jan 2025** | **23.7%** 🔺 |
| Feb – Apr 2025 | 16–18% |

  Bookings made during **summer (Jul–Aug)** and the **year-end holidays (Dec–Jan)** cancel at nearly **double** the normal rate.

- **The channel × room type combination matters most:**

| | Deluxe | Standard | Suite |
|---|---|---|---|
| Mobile App | 17.7% | 24.0% | 21.5% |
| Travel Agent | 24.7% | **31.1%** 🔺 | 22.3% |
| Web | **13.0%** ✅ | 21.2% | 14.2% |

  The worst segment (Travel Agent + Standard) cancels at **2.4× the rate** of the best (Web + Deluxe).

- **Factors that do *not* drive cancellations:** payment method (19.2%–20.8%, almost no spread), coupon usage (20.1% vs 20.8%), stay type (Business 20.1% vs Leisure 20.4%) and number of rooms booked (correlation ≈ 0).

### 5. Other patterns
- **Leisure stays bring 60% of revenue** ($534M vs $351M for Business).
- **City revenue is evenly spread.** The top 8 cities (Chicago, Los Angeles, San Francisco, Las Vegas, New York, Orlando, Boston, Miami) each bring in ~$87M–$91M. No single market dominates.
- **Length of stay is uniform** from 1 to 7 nights, with a mean of ~4 nights, and does not change by season.
- **Payment methods are used almost equally** (~7,300–7,600 bookings each).

---

## 🧠 Root Cause Analysis

### A. Why do cancellations happen in these patterns?

| # | Observed pattern | Likely root cause |
|---|---|---|
| 1 | **Summer (Jul–Aug) and holiday (Dec–Jan) booking spikes in cancellations** | Peak-season travellers practise **"speculative booking"**: they reserve several options early to lock in availability, then cancel the ones they don't need once plans or prices settle. Holiday plans also depend on family coordination, flights and school calendars, so they change more often. |
| 2 | **Travel Agent channel cancels the most (27.9%)** | Agents often place **tentative or block bookings** for clients who have not yet committed. The cancellation cost falls on the platform, not on the agent or the end customer. The platform also has less direct contact with the traveller, so it cannot send reminders or retention offers. |
| 3 | **Standard rooms cancel the most (23.3%)** | Standard rooms are the **most price-sensitive** segment. These guests keep comparing prices after booking and cancel when they find a cheaper deal elsewhere. A lower booking value also means less "psychological commitment". |
| 4 | **Deluxe and Suite rooms cancel less (16–18%)** | Guests who pay for upgraded rooms have usually **made a firmer decision** (special occasion, confirmed business trip). Higher spend tends to come with more planning and a lower chance of switching. |
| 5 | **Web cancels the least (17.6%)** | Web users usually **research more before booking**: they compare options and read reviews and policies on a larger screen, so the booking is a more considered decision. |
| 6 | **Mobile App sits in the middle (21.6%)** | Mobile encourages **impulse and convenience bookings**. A one-tap booking is just as easy to cancel with one tap. |
| 7 | **7.5% of bookings fail** | Failed bookings point to **payment-gateway or inventory-sync problems**, such as declined cards, timeouts or rooms that are no longer available at confirmation. This is a technical/operational leak, not a customer-intent one. |
| 8 | **Payment method and coupons don't change cancellation rates** | Cancellation is driven by **travel intent and flexibility**, not by how someone pays. Coupons as currently designed don't create commitment, probably because the discount is refunded or not lost when the guest cancels. |

### B. Why do some channels and property types perform better?

- **Web wins on volume and reliability.** It has the widest reach (SEO, direct traffic), the best browsing experience for comparing hotels, and attracts high-intent planners.
- **Mobile App has strong reach but weaker commitment.** It is good for acquisition and repeat users, but the friction-free UX makes cancelling easy too.
- **Travel Agents underperform.** They have small volume, the highest cancellations, and the platform likely pays agent commission on top. They are the most expensive channel per completed stay.
- **3★ and 4★ properties lead** because they match the **largest customer segment**: value-conscious travellers who want comfort without luxury pricing.
- **Standard rooms lead in revenue purely on volume.** They are the default choice for most bookers, but that volume comes with higher churn.

### C. Are there seasonal or temporal trends?

- **Cancellations: yes, strongly.** Clear spikes in bookings made in Jul–Aug and Dec–Jan (see above).
- **Booking value: no.** Average selling price stays within a narrow ~$29.2K–$30.1K band in every month. This suggests the platform is **not using seasonal or demand-based pricing**, which is a missed revenue opportunity.
- **Length of stay: no.** ~4 nights on average in every check-in month.
- **Profit margin: no.** Markup is a near-constant ~30.9% of cost price on every booking, which points to a fixed **cost-plus pricing** model.

---

## 🚀 Business Recommendations

### 1. Strategies to reduce cancellations

| Strategy | What to do | Expected impact |
|---|---|---|
| **Tiered cancellation policy** | Offer a cheaper **non-refundable rate** (e.g. 8–12% off) next to a flexible rate. Add partial cancellation fees close to check-in. | Moves price-sensitive Standard-room guests to commit upfront. |
| **Peak-season deposits** | Require a **partial prepayment** for bookings made in Jul–Aug and Dec–Jan. | Directly targets the months with ~30% cancellation rates. |
| **Travel Agent accountability** | Introduce **cancellation penalties or commission clawbacks** for agents. Tie commission to *completed stays*, not bookings. | Addresses the 27.9% channel cancellation rate. |
| **Pre-stay engagement** | Send automated reminders, itinerary emails and "add airport transfer / breakfast" upsells between booking and check-in. | Builds commitment and lowers "forgot / changed mind" cancellations. |
| **Predictive cancellation model** | Build a classification model (Logistic Regression / Random Forest / XGBoost) using channel, room type, booking month and lead time to flag high-risk bookings. | Enables **targeted retention offers** and smarter overbooking. |
| **Fix failed bookings** | Audit the payment gateway, add retry logic and alternative payment fallbacks, and improve real-time inventory sync. | Recovering even half of the 7.5% failed bookings is worth ~$30M+ in gross booking value. |

### 2. Improving profitability and repeat bookings

- **Launch a loyalty programme.** Points or tier benefits for confirmed stays only (not bookings), which rewards completion.
- **Make cashback conditional on check-out.** Release cashback only *after* the stay is completed. This turns an existing cost into a cancellation deterrent.
- **Upsell Standard → Deluxe.** Deluxe guests cancel 7 points less than Standard. A small upgrade offer at checkout can raise both revenue per booking *and* reliability.
- **Personalised re-engagement.** Use booking history (city, stay type, room preference) to send targeted offers to past guests.
- **Grow the Leisure segment.** It brings 60% of revenue. Bundle packages (hotel + experiences) for leisure destinations like Orlando, Las Vegas and Miami.
- **Corporate partnerships for Business stays.** Negotiated corporate rates create recurring, low-cancellation demand.

### 3. Pricing, promotions and channel strategy

**Pricing**
- **Move from fixed cost-plus to dynamic pricing.** Prices are flat across the year today. Raise prices in high-demand periods and use targeted discounts in low-demand months to lift occupancy.
- **Star-rating-based markup.** Margin is identical across 2★–5★. Premium properties can support a **higher markup**, since luxury travellers are less price-sensitive.

**Promotions**
- **Redesign coupons.** They currently have no effect on cancellation. Make coupon value **forfeitable on cancellation**, or limit coupons to non-refundable rates.
- **Early-bird + non-refundable bundles** for peak-season bookings.

**Channel strategy**
- **Invest more in Web.** Most reliable channel: more SEO/SEM budget, better comparison tools and "book direct" perks.
- **Improve the Mobile App.** Add a "cancellation confirmation" step with an alternative offer (change dates instead of cancelling), and app-exclusive non-refundable deals.
- **Restructure Travel Agent partnerships.** Performance-based commissions, stricter booking terms, or shift agent volume to the higher-commitment Deluxe/Suite inventory where agent cancellations are lower (22–25%).

---

## ⚠️ Data Quality Notes and Limitations

A good analysis is honest about its data. These issues were found during exploration:

1. **Missing check-in/check-out dates.** ~83% of cancelled and ~19% of failed bookings have no check-in date. This means **lead-time-based cancellation analysis is biased**: the "Cancellation by Booking Window" chart (3–5%) only covers the small group of cancelled bookings that still have dates, so it understates the real 20.2% rate.
2. **`travel_date` is often *before* `booking_date`.** This creates negative values in the lead-time histogram. That column was treated as unreliable, and lead time was recalculated from `check_in_date − booking_date` (range 1–60 days).
3. **`refund_status = Yes` on ~78% of bookings**, including confirmed ones. This needs clarification with the data owner (it may mean "refund-eligible" rather than "refunded").
4. **Markup is a constant ~30.9% of cost**, and selling price is perfectly correlated with cost price (r = 1.00). Margin analysis therefore has limited variation to explain.
5. **499 customers averaging ~60 bookings each.** This suggests the dataset is either synthetic or dominated by corporate/agent accounts, which limits true repeat-customer analysis.

These caveats don't change the main findings (channel, room type and seasonal cancellation patterns are clear and robust), but they would need to be resolved before using this data in a production model.

---

## 📁 Repository Structure

```
hotel-booking-analysis/
│
├── data/
│   └── Hotel_bookings_final.csv        # Raw dataset (30,000 bookings)
│
├── notebooks/
│   ├── Feature_Creation.ipynb          # Data cleaning + feature engineering
│   └── python_code.ipynb               # EDA, analysis and dashboard
│
├── visuals/
│   └── Graph_visualizations.png        # 12-panel analytics dashboard
│
├── report/
│   └── Summary_Report.pdf              # Findings, root causes, recommendations
│
└── README.md
```

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/hotel-booking-analysis.git
cd hotel-booking-analysis

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Launch Jupyter
jupyter notebook

# 4. Run in order:
#    notebooks/Feature_Creation.ipynb  →  notebooks/python_code.ipynb
```

---

## 🙋 About Me

**[Muhammad Aslam]** · Aspiring Data Analyst

🔗 [LinkedIn](https://www.linkedin.com/in/muhammad-aslam-69336928b/) · 💻 [GitHub](https://github.com/M-D-Aslam) · 📧 your.aslam.nitj@gmail.com

⭐ If you found this project useful, consider giving it a star!
