# Week 8 — MCC Machine Learning Track Graduation Project

**One dataset, two models, and an evaluation someone else can trust.**

> [!IMPORTANT]
> **Use the club dataset only:** [`data/hotel_bookings_v2.csv`](data/hotel_bookings_v2.csv) (`117,576` rows × `27` columns).  
> This dataset is a **modified version** of the original Kaggle *Hotel Booking Demand* dataset — **do not** download the file from Kaggle for your project.

---

## 1. Project Overview

Each student works on the club dataset [`data/hotel_bookings_v2.csv`](data/hotel_bookings_v2.csv) and builds **two required models** covering both supervised tasks taught in the track:

1. **Classification (Target: `is_canceled`):** Predict whether a hotel booking will be canceled (`1`) or not (`0`).
2. **Regression (Target: `adr`):** Predict the Average Daily Rate (average price per night) for a booking.

The mark is **not** based on getting the highest score — it is based on whether another person can trust your methodology and results. For that reason, **Evaluation** carries the highest weight in the rubric.

### Optional Extras (No Penalty if Omitted)
- **Clustering:** Optional extra exploration (customer/booking segmentation). Small bonus only — not required.
- **Deployment artifact:** Optional bonus only (not taught in the track), worth **up to +5 marks** (final grade capped at `100`).
- **Python script files (`.py`):** Optional. Submitting clean scripts alongside your notebook counts slightly in your favor; not submitting them costs nothing.

---

## 2. Deliverables

- [ ] **One notebook** that runs cleanly from top to bottom starting from [`data/hotel_bookings_v2.csv`](data/hotel_bookings_v2.csv), with markdown explaining each decision.
- [ ] **A baseline and at least one improved model** for each target (`is_canceled` and `adr`), using algorithms covered in the track.
- [ ] **Chosen metrics** and the reason for each, along with **cross-validation** results.
- [ ] **A train vs. validation comparison or learning curve** for each final model.
- [ ] **Leakage, overfitting, and underfitting checks**, written clearly in the notebook.
- [ ] **A log of the problems you hit** and how you solved them.
- [ ] **One summary table** showing the final chosen model and its test score for each target.
- [ ] **A five-minute presentation** with slides.

---

## 3. Rules & Guidelines

- **Use the club dataset** located at [`data/hotel_bookings_v2.csv`](data/hotel_bookings_v2.csv) (or on the club site).
- **Do not touch the test set** until final evaluation.
- **Documentation and AI tools are allowed**, but you must be able to **explain every line and every number** in your notebook and presentation.
- **Ask your mentor when stuck.** Asking is not a deduction.
- **Revisions are allowed and normal:** if a mentor helps you improve your work, you may submit the revised version.

---

## 4. Dataset Reference

- **File:** [`data/hotel_bookings_v2.csv`](data/hotel_bookings_v2.csv)
- **Size:** `117,576` rows × `27` columns
- **Domain:** Hotel booking records from two hotels in Portugal (`City Hotel` and `Resort Hotel`).

| Column | Meaning |
|---|---|
| `hotel` | Type of hotel (`City Hotel` or `Resort Hotel`) |
| `is_canceled` | **Classification target:** booking canceled (`1`) or not (`0`) |
| `lead_time` | Days between booking date and arrival date |
| `arrival_date_month` | Month of arrival |
| `arrival_date_week_number` | Week number of the year for arrival |
| `stays_in_weekend_nights` | Number of weekend nights (Saturday/Sunday) booked |
| `stays_in_week_nights` | Number of weeknights (Monday–Friday) booked |
| `adults` | Number of adults |
| `children` | Number of children |
| `babies` | Number of babies |
| `meal` | Meal plan (`BB`: Bed & Breakfast, `HB`: Half Board, `FB`: Full Board, `SC`: Self Catering / no meal package) |
| `country` | Guest country of origin (3-letter ISO code) |
| `market_segment` | Market segment designation (e.g., `Online TA`, `Offline TA/TO`, `Groups`, `Direct`, `Corporate`) |
| `distribution_channel` | Booking distribution channel (e.g., `TA/TO`, `Direct`, `Corporate`, `GDS`) |
| `is_repeated_guest` | Whether the guest has booked before (`1` = yes, `0` = no) |
| `previous_cancellations` | Number of previous bookings canceled by the guest |
| `previous_bookings_not_canceled` | Number of previous bookings not canceled by the guest |
| `reserved_room_type` | Code for the room type originally reserved |
| `assigned_room_type` | Code for the room type actually assigned |
| `booking_changes` | Number of changes made to the booking prior to arrival |
| `deposit_type` | Deposit policy (`No Deposit`, `Non Refund`, `Refundable`) |
| `agent` | Travel agency ID associated with the booking |
| `days_in_waiting_list` | Days spent on the waiting list before confirmation |
| `customer_type` | Type of booking customer |
| `adr` | **Regression target:** Average Daily Rate (average lodging revenue per night) |
| `required_car_parking_spaces` | Number of car parking spaces requested |
| `total_of_special_requests` | Total number of special requests made by the guest |

> [!NOTE]
> **Original Dataset Reference (do not download from here):**  
> This modified club dataset is based on the Kaggle [Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) dataset, provided here solely for domain background. Always build and evaluate your project using [`data/hotel_bookings_v2.csv`](data/hotel_bookings_v2.csv).
