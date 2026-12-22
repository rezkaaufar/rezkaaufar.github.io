---
layout: post
title: Food delivery recommendation systems
description: Revisiting a food delivery recommendation system, from geo-constrained retrieval to choosing the granularity of the ranking model, and how it shapes the pointwise and pairwise objectives.
date: '2026-12-22'
tags: [recsys, machine learning]
---

# 1. Background

In this post, I am going to revisit my experience building a food recommendation system in the past and continue with ideas on how I could improve the recommendation system even further. The goal is to create a homepage of stores where a user could browse which store to order food from at a given time.

# 2. Retrieval in food system

In a food system, store homepage retrieval is mostly constrained by the logistical aspect:

- Store cannot be too far from the user's location (there is a max radius).
- Store has to be within the delivery polygon (if you have a special delivery fleet handling certain areas).
- Store has to be operational: not closed and available to handle orders.

Retrieval is the part of a recommendation system where we select a handful of relevant items from millions or billions of candidate items. In food delivery at a store level, retrieval has a built-in physical ceiling: within a 10km delivery radius, a user will have limited eligible open stores. This means that we do not have to sift through billions or millions of items.

The simplest thing we can do for the retrieval is to do a hard geo-filter and check the availability of the store. We can then use this as the final list to be handed to the ranking system.

> We can improve the retrieval by calculating a similarity score between users and stores by utilizing user embeddings and the list of all food items inside that store. We will not discuss this in this post.

In the following section, we will see how we can build the ranking system given the filtered store candidates from the retrieval system.

# 3. User-store level ranking system

In the past I have built a ranking recommendation system in which I modeled the problem to predict at the user-store level. This means that the features and the target variable were aggregated to be at the user-store level.

To illustrate on a food delivery system, we have this dataset where customers can buy food from a selection of stores.

| **event_id** | **user_id** | **timestamp** | **date** | **day_of_week** | **meal_period** | **store_id** | **store_category** | **interaction** |
|---|---|---|---|---|---|---|---|---|
| EVT-001 | customer_101_loc1 | 2020-01-05 12:15 | 2020-01-05 | Sun | Lunch | 501 | Italian | Bought |
| EVT-002 | customer_101_loc1 | 2020-01-05 19:30 | 2020-01-05 | Sun | Dinner | 502 | Sushi | Bought |
| EVT-003 | customer_101_loc1 | 2020-01-12 12:30 | 2020-01-12 | Sun | Lunch | 501 | Italian | Bought |
| EVT-004 | customer_101_loc1 | 2020-01-19 12:10 | 2020-01-19 | Sun | Lunch | 501 | Italian | Bought |
| EVT-005 | customer_101_loc1 | 2020-01-25 21:00 | 2020-01-25 | Sat | Late Night | 503 | Burgers | Bought |
| EVT-006 | customer_101_loc1 | 2020-01-28 13:00 | 2020-01-28 | Tue | Lunch | 504 | Salad | Bought |

The aggregation to make it at the user-store level would result in this dataset.

| **user_id** | **store_id** | **store_category** | **total_orders** | **normalized_frequency** | **sigmoid_interaction_score** | **aggregation_window** |
|---|---|---|---|---|---|---|
| customer_101_loc1 | 501 | Italian | 3 | 0.009 | 0.50 | 2020-01-01 to 2020-01-30 |

where I sum all the interactions between user and store and then apply a sigmoid function to the normalized frequency. This will be the target variable to predict and we can then further derive user and store features from here.

This approach works as the first solution that can be utilized for a ranking solution. However, this approach has many limitations:

- We lose recency information. Here we are treating all orders to be the same regardless of how recent they were.
- We lose temporal dynamics. No difference between weekdays and weekend, time-of-day, holiday, etc. All orders are treated the same.
- We lose a lot of training volume, as we are just training on user-store level.
- We are assuming that user preference and store quality stay constant over time.
- Sigmoid has non-linear saturation. 10 orders vs 100 orders have relatively the same target.

Given the limitations above, how do we improve this?

# 4. Going beyond the user-store level granularity

## 4.1. Choosing the best granularity

The first direct improvement we can make is to change the granularity of the solution to be more granular than the user-store level. But what granularity should we choose?

Should one do it at the user-store-date level? Why not user-store-date_hour level? Why not user-store-30_minutes? Why not user-store-session_id?

Deciding the granularity is important because this determines the technique to optionally aggregate the target label in a certain way which makes sense for some granularity but not for others (we will see more examples in the later section).

This decision depends on the problems at hand and what you are trying to solve.

- For food delivery systems, one could argue that user intent shifts sharply within a single day. For the same users, their preference at 10 am might be different than their preference at 4 pm. So if we are to model them on date level without any hour information, one could lose this important information. From the store side, we can also argue that restaurant availability shifts between hours in a day. So modelling this on date level might not work.
    - Then for food delivery systems, I'd argue that session_id might be the better granularity as we can capture more granular interaction that is confined in a single session. This also alleviates the issue when there are multiple sessions in a single hour.
- If your application is a single-meal-per-day app, then user_id-date could work, assuming that the majority of the users only interact during one meal period (e.g., corporate lunches).

Going back to our food delivery dataset example, we can then try to generate features that are at the user-store-session_id level. Here is the expanded dataset that contains unclicked impressions:

| **event_id** | **user_id** | **timestamp** | **store** | **hour_dow** | **interaction** | **days_since** | **order_value** | **decay_weight** |
|---|---|---|---|---|---|---|---|---|
| SIM-01 | customer_101_loc1 | 2020-01-05 12:05 | 501 (Italian) | Sun 12 | Impression | NULL | NULL | 0.00 |
| SIM-02 | customer_101_loc1 | 2020-01-05 12:05 | 503 (Burgers) | Sun 12 | Impression | NULL | NULL | 0.00 |
| SIM-03 | customer_101_loc1 | 2020-01-05 12:10 | 501 (Italian) | Sun 12 | Click | NULL | NULL | 0.00 |
| SIM-04 | customer_101_loc1 | 2020-01-05 12:12 | 501 (Italian) | Sun 12 | Add-to-Cart | NULL | NULL | 0.00 |
| EVT-001 | customer_101_loc1 | 2020-01-05 12:15 | 501 (Italian) | Sun 12 | Bought | NULL | $25.00 | 0.00 |
| SIM-05 | customer_101_loc1 | 2020-01-12 12:15 | 501 (Italian) | Sun 12 | Impression | 7 | NULL | 0.70 |
| SIM-06 | customer_101_loc1 | 2020-01-12 12:15 | 504 (Salad) | Sun 12 | Impression | 7 | NULL | 0.70 |
| SIM-10 | customer_101_loc1 | 2020-01-12 12:15 | 503 (Burgers) | Sun 12 | Impression | 7 | NULL | 0.70 |
| SIM-07 | customer_101_loc1 | 2020-01-12 12:18 | 504 (Salad) | Sun 12 | Click | 7 | NULL | 0.70 |
| SIM-08 | customer_101_loc1 | 2020-01-12 12:22 | 501 (Italian) | Sun 12 | Click | 7 | NULL | 0.70 |
| SIM-09 | customer_101_loc1 | 2020-01-12 12:25 | 501 (Italian) | Sun 12 | Add-to-Cart | 7 | NULL | 0.70 |
| EVT-003 | customer_101_loc1 | 2020-01-12 12:30 | 501 (Italian) | Sun 12 | Bought | 7 | $28.00 | 0.70 |

> Note that even though add-to-cart and bought are user-food_item level interactions, we can still use them to reason about the user-store level interaction.
>
> Technically, impression and click exist in both food_item and store. Here we are focusing on store level only.

Below is the dataset where I have added the aggregation features (in green text):

<table>
<thead>
<tr><th>session_id</th><th>user_id</th><th>raw_events</th><th>store</th><th>hour_dow</th><th class="hl">days_since</th><th class="hl">user_hist_aov</th><th class="hl">store_hist_aov</th><th class="hl">us_decayed</th><th class="hl">y_grade</th><th class="hl">y_array [click, add-to-cart, bought]</th><th class="hl">y_order_value</th></tr>
</thead>
<tbody>
<tr><td>SESS-01</td><td>customer_101_loc1</td><td>SIM-01,03,04 + EVT-001</td><td>501 (Italian)</td><td>Sun 12</td><td class="hl">NULL</td><td class="hl">NULL</td><td class="hl">$26.50</td><td class="hl">0.00</td><td class="hl">3</td><td class="hl">[1, 1, 1]</td><td class="hl">$25.00</td></tr>
<tr><td>SESS-01</td><td>customer_101_loc1</td><td>SIM-02</td><td>503 (Burgers)</td><td>Sun 12</td><td class="hl">NULL</td><td class="hl">NULL</td><td class="hl">$19.00</td><td class="hl">0.00</td><td class="hl">0</td><td class="hl">[0, 0, 0]</td><td class="hl">NULL</td></tr>
<tr><td>SESS-02</td><td>customer_101_loc1</td><td>SIM-05,08,09 + EVT-003</td><td>501 (Italian)</td><td>Sun 12</td><td class="hl">7</td><td class="hl">$25.00</td><td class="hl">$26.50</td><td class="hl">0.70</td><td class="hl">3</td><td class="hl">[1, 1, 1]</td><td class="hl">$28.00</td></tr>
<tr><td>SESS-02</td><td>customer_101_loc1</td><td>SIM-06,07</td><td>504 (Salad)</td><td>Sun 12</td><td class="hl">7</td><td class="hl">$25.00</td><td class="hl">$16.00</td><td class="hl">0.00</td><td class="hl">1</td><td class="hl">[1, 0, 0]</td><td class="hl">NULL</td></tr>
<tr><td>SESS-02</td><td>customer_101_loc1</td><td>SIM-10</td><td>503 (Burgers)</td><td>Sun 12</td><td class="hl">7</td><td class="hl">$25.00</td><td class="hl">$19.00</td><td class="hl">0.00</td><td class="hl">0</td><td class="hl">[0, 0, 0]</td><td class="hl">NULL</td></tr>
</tbody>
</table>

> Note: store_hist_aov is the store's average order value across all users, not only this user.

The aggregated features can then be used to train a model to predict the interaction label (y_grade or y_array, depending on the objective function).

Doing it this way alleviates the problems listed in the user-store level solution above:

- We can utilize recency information.
- We can utilize temporal dynamics: introducing day of week and time of day.
- We are getting more training data: 2 rows for customer_101_loc1-store_501 instead of only 1 row with the user-store level approach.
- If users' preferences change over time, the model would also reflect this. The model will learn that on Sunday, customer_101_loc1 does not order Italian anymore and has switched to Burgers, for instance.

## 4.2. What are we optimizing for?

After the granularity, we need to decide what our target variable would be and what we are optimizing. In the ranking system, we usually can design an objective function in three ways:

- Pointwise objective
- Pairwise objective
- Listwise objective

In this post, we will only look at the pointwise and pairwise objectives.

### 4.2.1. Pointwise objective

Pointwise objective usually works for the first version. We can use bought interactions and use them as a positive label and then do negative sampling to get the negative label:

- y=1 if bought, else y=0

Pros:

- Bought interaction reflects an actual conversion. Clicks or add-to-cart, on the other hand, might not be completely related to conversion. There might be window-shoppers or accidental click behaviour that might inflate the click number, but that does not necessarily mean conversion.

Cons:

- Data sparsity. Conversion happens way less than clicks and add-to-cart.
- Clicks and add-to-cart will be treated as negatives.
- Negative sampling might not reflect preference fully. We need to constrain the negative sample so that the stores were sampled from those that are active, open, and within users' radius.

Instead of using binary labels, one can change the loss function to be a weighted binary log loss, where we set:

- y=1 if click, add-to-cart, bought but with weights w=1 for click, w=3 for add-to-cart, and w=10 for bought

Here we can utilize click and add-to-cart data by still using pointwise objective function by introducing weighted binary loss in our model.

### 4.2.2. Pairwise objective

Pairwise objective can also be considered for this problem. Similar to using the weighted binary log loss above, the benefit of using pairwise objective is that we can utilize the whole interaction. We can train the model to rank interactions: a bought interaction is preferable to a click interaction.

For the same user:

- bought_store > click_store
- bought_store > add_to_cart_store
- add_to_cart_store > click_store

But how do we group the stores to be considered together as pairs? This is where the granularity comes into play. If we use session granularity, then only interactions coming from the same session can be considered as pairs.

Here's an example. Consider these as the raw data on session_id:

| **row_id** | **user_id** | **session_id** | **date** | **meal_period** | **store** | **days_since** | **user_hist_aov** | **us_decayed** | **y_grade** |
|---|---|---|---|---|---|---|---|---|---|
| R1 | customer_101_loc1 | SESS-01 | 2020-01-05 | Lunch | 501 (Italian) | NULL | NULL | 0.00 | 3 (Bought) |
| R2 | customer_101_loc1 | SESS-01 | 2020-01-05 | Lunch | 503 (Burgers) | NULL | NULL | 0.00 | 0 (Impression) |
| R3 | customer_101_loc1 | SESS-02 | 2020-01-12 | Lunch | 501 (Italian) | 7 | $25.00 | 0.70 | 3 (Bought) |
| R4 | customer_101_loc1 | SESS-02 | 2020-01-12 | Lunch | 504 (Salad) | 7 | $25.00 | 0.00 | 1 (Click) |
| R5 | customer_101_loc1 | SESS-02 | 2020-01-12 | Lunch | 503 (Burgers) | 7 | $25.00 | 0.00 | 0 (Impression) |

Here is how we can aggregate the interaction label on session_id to build pairwise objective training instances:

| **pair_id** | **user_id** | **session_id** | **winner (i)** | **loser (j)** | **y_i vs y_j** | **shared_context (cancels out)** | **pairwise_objective** |
|---|---|---|---|---|---|---|---|
| P1 | customer_101_loc1 | SESS-01 | R1: 501 (Italian) | R2: 503 (Burgers) | 3 vs 0 | days_since = NULL, user_hist_aov = NULL | Push s_{R1} > s_{R2} |
| P2 | customer_101_loc1 | SESS-02 | R3: 501 (Italian) | R4: 504 (Salad) | 3 vs 1 | days_since = 7, user_hist_aov = $25.00 | Push s_{R3} > s_{R4} |
| P3 | customer_101_loc1 | SESS-02 | R3: 501 (Italian) | R5: 503 (Burgers) | 3 vs 0 | days_since = 7, user_hist_aov = $25.00 | Push s_{R3} > s_{R5} |
| P4 | customer_101_loc1 | SESS-02 | R4: 504 (Salad) | R5: 503 (Burgers) | 1 vs 0 | days_since = 7, user_hist_aov = $25.00 | Push s_{R4} > s_{R5} |

We can create 1 pair from SESS-01 and 3 pairs from SESS-02. The model can then consume features from both stores and use the same user features to predict the pairwise objective.

## 4.3. At serving time

Let's say we train our model on user-store-session level and we use pairwise loss. At serving time, we do not utilize the session level anymore as the model is invoked on user-store-dow_meal_period level. For example, opening the app on Sun Lunch vs. Mon Dinner triggers two separate invocations of the exact same model:

| **serving_request** | **raw_request** | **retrieved_store_pool (N rows)** | **updated_dynamic_features** |
|---|---|---|---|
| Sun Lunch | customer_101_loc1, Sun Lunch, user location (lat long) | Stores open & deliverable at Sun 12:00 (e.g., 120 stores) | days_since = 7, us_decayed as of Sun 12:00 |
| Mon Dinner | customer_101_loc1, Mon Dinner, user location (lat long) | Stores open & deliverable at Mon 19:00 (e.g., 160 stores; lunch-only spots dropped, dinner spots added) | If they ordered Sun Lunch, days_since = 1 and us_decayed updates immediately |

# 5. Moving beyond the aggregated features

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
