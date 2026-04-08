## Task 1

Label Column:
repeat_purchase_flag  
यह label है क्योंकि यह वही target variable है जिसे हम predict करना चाहते हैं (कि customer 30 days के अंदर repeat purchase करेगा या नहीं)।

Column causing Data Leakage:
discount_used_on_repeat_order  
यह data leakage करता है क्योंकि यह जानकारी future event (repeat order के दौरान discount use हुआ या नहीं) से जुड़ी है, जो prediction के समय उपलब्ध नहीं होगी।

## Task 2

Step 1: Exploratory Data Analysis (EDA)  
Model training से पहले data को समझना जरूरी होता है, जैसे missing values, distribution और feature relationships को analyze करना। इससे हमें सही features चुनने और data issues पहचानने में मदद मिलती है।

Step 2: Data Preprocessing & Feature Engineering  
Data को clean करना (missing values handle करना, scaling करना) और useful features बनाना जरूरी है ताकि model सही तरीके से सीख सके और बेहतर performance दे सके।
