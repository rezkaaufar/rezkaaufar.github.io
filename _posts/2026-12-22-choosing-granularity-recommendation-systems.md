---
layout: post
title: Choosing the granularity in recommendation systems
description: Moving a recommendation system beyond user-item level aggregation, how to choose the granularity, and how it shapes the pointwise and pairwise objectives.
date: '2026-12-22'
tags: [recsys, machine learning]
---

# 1. User-item level recommendation systems

A long time ago, I built a recommendation system in which I modeled the problem to predict at the user-item level. This means that the features and the target variable were aggregated to be at the user-item level.

To illustrate, let's say we work on a food delivery system, and we have this dataset where customers can buy food from a selection of vendors.

| **Event ID** | **User ID** | **Timestamp** | **Date** | **Day of Week** | **Meal Period / Time of Day** | **Vendor ID** | **Vendor Category** | **Interaction** |
|---|---|---|---|---|---|---|---|---|
| EVT-001 | customer_101_loc1 | 2020-01-05 12:15 | 2020-01-05 | Sun | Lunch | Vendor 501 | Italian | Bought |
| EVT-002 | customer_101_loc1 | 2020-01-05 19:30 | 2020-01-05 | Sun | Dinner | Vendor 502 | Sushi | Bought |
| EVT-003 | customer_101_loc1 | 2020-01-12 12:30 | 2020-01-12 | Sun | Lunch | Vendor 501 | Italian | Bought |
| EVT-004 | customer_101_loc1 | 2020-01-19 12:10 | 2020-01-19 | Sun | Lunch | Vendor 501 | Italian | Bought |
| EVT-005 | customer_101_loc1 | 2020-01-25 21:00 | 2020-01-25 | Sat | Late Night | Vendor 503 | Burgers | Bought |
| EVT-006 | customer_101_loc1 | 2020-01-28 13:00 | 2020-01-28 | Tue | Lunch | Vendor 504 | Salad | Bought |

The aggregation to make it at the user-item level would result in this dataset.

| **User ID** | **Vendor ID** | **Vendor Category** | **Total Orders** | **Normalized Frequency** | **Sigmoid Interaction Score** | **Aggregation Window** |
|---|---|---|---|---|---|---|
| customer_101_loc1 | Vendor 501 | Italian | 3 | 0.009 | 0.50 | 2020-01-01 to 2020-01-30 |

where I sum all the interactions between user and item and then apply a sigmoid function to the normalized frequency. This will be the target variable to predict and we can then further derive user and item features from here.

This approach works as the first solution that can be utilized for either a retrieval or a ranking solution. However, this approach has many limitations:

- We lose recency information. Here we are treating all orders to be the same regardless of how recent they were.
- We lose temporal dynamics. No difference between weekdays and weekend, time-of-day, holiday, etc. All orders are treated the same.
- We lose a lot of training volume, as we are just training on user-item level.
- We are assuming that user preference and vendor quality stay constant over time.
- Sigmoid has non-linear saturation. 10 orders vs 100 orders have relatively the same target.

In hindsight, I think the above approach can work as a complementary system for the retrieval system but I do not think this will work for a ranking system.

For now, having not worked on recommendation systems for a while, I am exploring more approaches to improve how we can model this problem better and build a better recommendation system.

# 2. Going beyond the user-item level granularity

## 2.1. Choosing the best granularity

The first direct improvement we can make is to change the granularity of the solution to be more granular than the user-item level. But what granularity should we choose?

Should one do it at the user-item-date level? Why not user-item-date_hour level? Why not user-item-30_minutes? Why not user-item-session_id?

Deciding the granularity is important because this determines the technique to optionally aggregate the target label in a certain way which makes sense for some granularity but not for others (we will see more examples in the later section).

This decision depends on the problems at hand and what you are trying to solve.

- For food delivery systems, one could argue that user intent shifts sharply within a single day. For the same users, their preference at 10 am might be different than their preference at 4 pm. So if we are to model them on date level without any hour information, one could lose this important information. From the merchant side, we can also argue that restaurant availability shifts between hours in a day. So modelling this on date level might not work.
    - Then for food delivery systems, I'd argue that session_id might be the better granularity as we can capture more granular interaction that is confined in a single session. This also alleviates the issue when there are multiple sessions in a single hour.
- If your application is a single-meal-per-day app, then user_id-date could work, assuming that the majority of the users only interact during one meal period (e.g., corporate lunches).

Going back to our food delivery dataset example, we can then try to generate features that are at the user-item-session_id level. Here is the expanded dataset that contains unclicked impressions:

| **Event ID** | **Timestamp** | **Vendor** | **Hour DOW** | **Interaction** | **Days Since Last** | **Order Value** | **Decay Weight** |
|---|---|---|---|---|---|---|---|
| SIM-01 | 2020-01-05 12:05 | 501 (Italian) | Sunday 12 | Impression | 0 | NULL | 1.00 |
| SIM-02 | 2020-01-05 12:05 | 503 (Burgers) | Sunday 12 | Impression | 0 | NULL | 1.00 |
| SIM-03 | 2020-01-05 12:10 | 501 (Italian) | Sunday 12 | Click | 0 | NULL | 1.00 |
| SIM-04 | 2020-01-05 12:12 | 501 (Italian) | Sunday 12 | Add-to-Cart | 0 | NULL | 1.00 |
| EVT-001 | 2020-01-05 12:15 | 501 (Italian) | Sunday 12 | Bought | 0 | $25.00 | 1.00 |
| SIM-05 | 2020-01-12 12:15 | 501 (Italian) | Sunday 12 | Impression | 7 | NULL | 0.70 |
| SIM-06 | 2020-01-12 12:15 | 504 (Salad) | Sunday 12 | Impression | 7 | NULL | 0.70 |
| SIM-07 | 2020-01-12 12:18 | 504 (Salad) | Sunday 12 | Click | 7 | NULL | 0.70 |
| SIM-08 | 2020-01-12 12:22 | 501 (Italian) | Sunday 12 | Click | 7 | NULL | 0.70 |
| SIM-09 | 2020-01-12 12:25 | 501 (Italian) | Sunday 12 | Add-to-Cart | 7 | NULL | 0.70 |
| EVT-003 | 2020-01-12 12:30 | 501 (Italian) | Sunday 12 | Bought | 7 | $28.00 | 0.70 |

Below is the dataset where I have added the aggregation features (in green text):

<table>
<thead>
<tr><th>session_id</th><th>raw_events</th><th>vendor</th><th>hour_dow</th><th class="hl">days_since</th><th class="hl">user_hist_aov</th><th class="hl">vendor_hist_aov</th><th class="hl">uv_decayed</th><th class="hl">y_grade</th><th class="hl">y_array [click,cart,buy]</th><th class="hl">y_order_val</th></tr>
</thead>
<tbody>
<tr><td>SESS-01</td><td>SIM-01,03,04 + EVT-001</td><td>501 (Italian)</td><td>Sunday 12</td><td class="hl">NULL</td><td class="hl">NULL</td><td class="hl">$26.50</td><td class="hl">0.00</td><td class="hl">3</td><td class="hl">[1, 1, 1]</td><td class="hl">$25.00</td></tr>
<tr><td>SESS-01</td><td>SIM-02</td><td>503 (Burgers)</td><td>Sunday 12</td><td class="hl">NULL</td><td class="hl">NULL</td><td class="hl">$19.00</td><td class="hl">0.00</td><td class="hl">0</td><td class="hl">[0, 0, 0]</td><td class="hl">NULL</td></tr>
<tr><td>SESS-02</td><td>SIM-05,08,09 + EVT-003</td><td>501 (Italian)</td><td>Sunday 12</td><td class="hl">7</td><td class="hl">$25.00</td><td class="hl">$26.50</td><td class="hl">0.70</td><td class="hl">3</td><td class="hl">[1, 1, 1]</td><td class="hl">$28.00</td></tr>
<tr><td>SESS-02</td><td>SIM-06,07</td><td>504 (Salad)</td><td>Sunday 12</td><td class="hl">7</td><td class="hl">$25.00</td><td class="hl">$16.00</td><td class="hl">0.00</td><td class="hl">1</td><td class="hl">[1, 0, 0]</td><td class="hl">NULL</td></tr>
</tbody>
</table>

The aggregated features can then be used to train a model to predict the interaction label (y_grade or y_array, depending on the objective function).

Doing it this way alleviates the problems listed in the user-item level solution above:

- We can utilize recency information.
- We can utilize temporal dynamics: introducing day of week and time of day.
- We are getting more training data: 2 rows for customer_101_loc1-vendor_501 instead of only 1 row with the user-item level approach.
- If users' preferences change over time, the model would also reflect this. The model will learn that on Sunday, customer_101_loc1 does not order Italian anymore and has switched to Burgers, for instance.

## 2.2. What are we optimizing for?

After the granularity, we need to decide what our target variable would be and what we are optimizing. In recommendation systems, both retrieval and ranking, we usually can design an objective function in three ways:

- Pointwise objective
- Pairwise objective
- Listwise objective

Pointwise objective usually works for the first version. We can use bought interactions and use them as a positive label and then do negative sampling to get the negative label:

- y=1 if bought, else y=0

Pros:

- Bought interaction reflects an actual conversion. Clicks or add-to-cart, on the other hand, might not be completely related to conversion. There might be window-shoppers or accidental click behaviour that might inflate the click number, but that does not necessarily mean conversion.

Cons:

- Data sparsity. Conversion happens way less than clicks and add-to-cart.
- Clicks and add-to-cart will be treated as negatives.
- Negative sampling might not reflect preference fully. We need to constrain the negative sample so that the items were sampled from vendors that are active, open, and within users' radius.

Instead of using binary labels, one can change the loss function to be a weighted binary log loss, where we set:

- y=1 if click, add-to-cart, bought but with weights w=1 for click, w=3 for add-to-cart, and w=10 for bought

Here we can utilize click and add-to-cart data by still using pointwise objective function by introducing weighted binary loss in our model.

Pairwise objective can also be considered for this problem. Similar to using the weighted binary log loss above, the benefit of using pairwise objective is that we can utilize the whole interaction. We can train the model to rank interactions: a bought interaction is preferable to a click interaction.

For the same user:

- bought_item > click_item
- bought_item > add_to_cart_item
- add_to_cart_item > click_item

But how do we group the items to be considered together as pairs? This is where the granularity comes into play. If we use session granularity, then only interactions coming from the same session can be considered as pairs.

Here's an example. Consider these as the raw data on session_id:

| **row_id** | **session_id** | **date (meal)** | **vendor** | **days_since** | **user_hist_aov** | **uv_decayed** | **y_grade** |
|---|---|---|---|---|---|---|---|
| R1 | SESS-01 | Jan 05 (Sun Lunch) | 501 (Italian) | NULL | NULL | 0.00 | 3 (Bought) |
| R2 | SESS-01 | Jan 05 (Sun Lunch) | 503 (Burgers) | NULL | NULL | 0.00 | 0 (Impr.) |
| R3 | SESS-02 | Jan 12 (Sun Lunch) | 501 (Italian) | 7 | $25.00 | 0.70 | 3 (Bought) |
| R4 | SESS-02 | Jan 12 (Sun Lunch) | 504 (Salad) | 7 | $25.00 | 0.00 | 1 (Click) |
| R5 | SESS-02 | Jan 12 (Sun Lunch) | 503 (Burgers) | 7 | $25.00 | 0.00 | 0 (Impr.) |

Here is how we can aggregate the interaction label on session_id to build pairwise objective training instances:

| **pair_id** | **session_id** | **winner (i)** | **loser (j)** | **grades (y_i, y_j)** | **shared context (cancels out)** | **pairwise objective** |
|---|---|---|---|---|---|---|
| P1 | SESS-01 | R1: 501 (Italian) | R2: 503 (Burgers) | 3 vs 0 | days_since = NULL, aov = NULL | Push s_{R1} > s_{R2} |
| P2 | SESS-02 | R3: 501 (Italian) | R4: 504 (Salad) | 3 vs 1 | days_since = 7, aov = $25 | Push s_{R3} > s_{R4} |
| P3 | SESS-02 | R3: 501 (Italian) | R5: 503 (Burgers) | 3 vs 0 | days_since = 7, aov = $25 | Push s_{R3} > s_{R5} |
| P4 | SESS-02 | R4: 504 (Salad) | R5: 503 (Burgers) | 1 vs 0 | days_since = 7, aov = $25 | Push s_{R4} > s_{R5} |

We can create 1 pair from SESS-01 and 3 pairs from SESS-02. The model can then consume features from both vendors/items and use the same user features to predict the pairwise objective.

# 3. Moving beyond the aggregated features

The dataset examples in the previous section give us an understanding of how we can model consumer histories as aggregate features, for example: counts, recency buckets, or pooled embeddings.

These aggregated features capture general preferences but lose the order and the timing of the individual interactions. Let's say we have two users, user A and user B. In the last 7 days, these are both users' interactions:

- User A has burger→coffee→coffee interaction.
- User B has coffee→coffee→burger interaction.

If we approach this problem with aggregated features, it comes with some challenges:

- Aggregated features are going to collapse the timestamp to a single value, e.g., `burger_click_last_7d=1` and `coffee_click_last_7d=2`. Both users practically have the same representation even though user A and user B might have a different inclination to what they want to order at the moment. It could be that user A only orders coffee in weekday morning and user B orders coffee in weekend night. If today is weekday night, they will get the same representation.
- To alleviate the problem above, we can opt to engineer finer buckets. For example, we can engineer new features of `sum_burger_click_morning_last_7d` and `sum_burger_click_evening_last_7d`. Doing this, however, will result in feature explosion. Multiply hundreds of cuisines (or stores) and meal period and weekend/weekday and so on, we will have lots of features that are required to be manually crafted.
- For sparse and low-frequency users, fixed time windows are not going to work well. Imagine a user who opens the app once every 6 weeks. When the homepage loads, the user does not have any live-session clicks yet. If we are using the short-term aggregates (7 days, 30 days) the feature is not going to be informative.

One way to improve the challenges above is to utilize the historical sequence by using an architecture that is suitable to model sequential data. One of them is transformers.

In the next post, we will go through how sequential interaction modelling with transformers can help improve the performance of the model.
