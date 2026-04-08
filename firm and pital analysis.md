```python
import pandas as pd 
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt 

```


```python
data_customer= pd.read_csv(r"C:\Users\Tauqeer Hasan\Downloads\FNP---Excel-Project-main\FNP---Excel-Project-main\fnp datasets\customers.csv")
data_order=pd.read_csv(r"C:\Users\Tauqeer Hasan\Downloads\FNP---Excel-Project-main\FNP---Excel-Project-main\fnp datasets\orders.csv")
data_product=pd.read_csv(r"C:\Users\Tauqeer Hasan\Downloads\FNP---Excel-Project-main\FNP---Excel-Project-main\fnp datasets\products.csv")
```


```python
data_customer.head(3)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Customer_ID</th>
      <th>Name</th>
      <th>City</th>
      <th>Contact_Number</th>
      <th>Email</th>
      <th>Gender</th>
      <th>Address</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>C001</td>
      <td>Tara Krishnan</td>
      <td>Panchkula</td>
      <td>917193971454</td>
      <td>mandrati@chad.org</td>
      <td>Female</td>
      <td>65/04\nDhawan Marg, Rajpur Sonarpur 590551</td>
    </tr>
    <tr>
      <th>1</th>
      <td>C002</td>
      <td>Myra Edwin</td>
      <td>Bulandshahr</td>
      <td>8915420519</td>
      <td>yshukla@hotmail.com</td>
      <td>Female</td>
      <td>H.No. 78\nSharaf Ganj\nIndore 928261</td>
    </tr>
    <tr>
      <th>2</th>
      <td>C003</td>
      <td>Jayesh Lanka</td>
      <td>Bilaspur</td>
      <td>7400208126</td>
      <td>kavyabarad@hotmail.com</td>
      <td>Male</td>
      <td>H.No. 53, Krishna Ganj, Dhule-346480</td>
    </tr>
  </tbody>
</table>
</div>




```python
print("Number of columns :", data_customer.shape[1])
print("Number of Rows :", data_customer.shape[0])

data_customer.info()

##  find null values in data

data_customer.isnull().sum()

##  find duplicates values 

data_customer[data_customer.duplicated()]

##  data types 

data_customer.dtypes

data_order.head(1)
```

    Number of columns : 7
    Number of Rows : 100
    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 100 entries, 0 to 99
    Data columns (total 7 columns):
     #   Column          Non-Null Count  Dtype 
    ---  ------          --------------  ----- 
     0   Customer_ID     100 non-null    object
     1   Name            100 non-null    object
     2   City            100 non-null    object
     3   Contact_Number  100 non-null    int64 
     4   Email           100 non-null    object
     5   Gender          100 non-null    object
     6   Address         100 non-null    object
    dtypes: int64(1), object(6)
    memory usage: 5.6+ KB
    




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Order_ID</th>
      <th>Customer_ID</th>
      <th>Product_ID</th>
      <th>Quantity</th>
      <th>Order_Date</th>
      <th>Order_Time</th>
      <th>Delivery_Date</th>
      <th>Delivery_Time</th>
      <th>Location</th>
      <th>Occasion</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>C037</td>
      <td>67</td>
      <td>5</td>
      <td>24-02-2023</td>
      <td>23:48:13</td>
      <td>05-03-2023</td>
      <td>07:27:10</td>
      <td>Bardhaman</td>
      <td>Anniversary</td>
    </tr>
  </tbody>
</table>
</div>




```python
print("Number of columns :", data_order.shape[1])
print("Number of Rows :", data_order.shape[0])

data_order.info()

## null values in data
data_order.isnull().sum()

## duplicates
data_order[data_order.duplicated()]
```

    Number of columns : 10
    Number of Rows : 1000
    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 1000 entries, 0 to 999
    Data columns (total 10 columns):
     #   Column         Non-Null Count  Dtype 
    ---  ------         --------------  ----- 
     0   Order_ID       1000 non-null   int64 
     1   Customer_ID    1000 non-null   object
     2   Product_ID     1000 non-null   int64 
     3   Quantity       1000 non-null   int64 
     4   Order_Date     1000 non-null   object
     5   Order_Time     1000 non-null   object
     6   Delivery_Date  1000 non-null   object
     7   Delivery_Time  1000 non-null   object
     8   Location       1000 non-null   object
     9   Occasion       1000 non-null   object
    dtypes: int64(3), object(7)
    memory usage: 78.2+ KB
    




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Order_ID</th>
      <th>Customer_ID</th>
      <th>Product_ID</th>
      <th>Quantity</th>
      <th>Order_Date</th>
      <th>Order_Time</th>
      <th>Delivery_Date</th>
      <th>Delivery_Time</th>
      <th>Location</th>
      <th>Occasion</th>
    </tr>
  </thead>
  <tbody>
  </tbody>
</table>
</div>




```python
data_order.head(4)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Order_ID</th>
      <th>Customer_ID</th>
      <th>Product_ID</th>
      <th>Quantity</th>
      <th>Order_Date</th>
      <th>Order_Time</th>
      <th>Delivery_Date</th>
      <th>Delivery_Time</th>
      <th>Location</th>
      <th>Occasion</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>C037</td>
      <td>67</td>
      <td>5</td>
      <td>24-02-2023</td>
      <td>23:48:13</td>
      <td>05-03-2023</td>
      <td>07:27:10</td>
      <td>Bardhaman</td>
      <td>Anniversary</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2</td>
      <td>C019</td>
      <td>41</td>
      <td>2</td>
      <td>07-11-2023</td>
      <td>23:30:18</td>
      <td>13-11-2023</td>
      <td>07:16:17</td>
      <td>Jaipur</td>
      <td>Diwali</td>
    </tr>
    <tr>
      <th>2</th>
      <td>3</td>
      <td>C029</td>
      <td>67</td>
      <td>5</td>
      <td>14-07-2023</td>
      <td>19:12:03</td>
      <td>19-07-2023</td>
      <td>17:39:00</td>
      <td>Bilaspur</td>
      <td>Anniversary</td>
    </tr>
    <tr>
      <th>3</th>
      <td>4</td>
      <td>C012</td>
      <td>14</td>
      <td>5</td>
      <td>10-07-2023</td>
      <td>04:44:29</td>
      <td>19-07-2023</td>
      <td>06:33:23</td>
      <td>Guwahati</td>
      <td>Birthday</td>
    </tr>
  </tbody>
</table>
</div>




```python
data_product.head(1)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Product_ID</th>
      <th>Product_Name</th>
      <th>Category</th>
      <th>Price (INR)</th>
      <th>Occasion</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>Magnam Set</td>
      <td>Soft Toys</td>
      <td>1935</td>
      <td>All Occasions</td>
      <td>Quam numquam iste sunt nemo.</td>
    </tr>
  </tbody>
</table>
</div>




```python
## shape of data
data_product.shape
data_product.info()
data_product.isnull().sum()
data_product.duplicated()
data_product.drop_duplicates()
```

    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 70 entries, 0 to 69
    Data columns (total 6 columns):
     #   Column        Non-Null Count  Dtype 
    ---  ------        --------------  ----- 
     0   Product_ID    70 non-null     int64 
     1   Product_Name  70 non-null     object
     2   Category      70 non-null     object
     3   Price (INR)   70 non-null     int64 
     4   Occasion      70 non-null     object
     5   Description   70 non-null     object
    dtypes: int64(2), object(4)
    memory usage: 3.4+ KB
    




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Product_ID</th>
      <th>Product_Name</th>
      <th>Category</th>
      <th>Price (INR)</th>
      <th>Occasion</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>Magnam Set</td>
      <td>Soft Toys</td>
      <td>1935</td>
      <td>All Occasions</td>
      <td>Quam numquam iste sunt nemo.</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2</td>
      <td>Voluptas Box</td>
      <td>Plants</td>
      <td>441</td>
      <td>Valentine's Day</td>
      <td>At quaerat animi nemo.</td>
    </tr>
    <tr>
      <th>2</th>
      <td>3</td>
      <td>Eius Gift</td>
      <td>Colors</td>
      <td>1534</td>
      <td>Valentine's Day</td>
      <td>Deserunt pariatur mollitia voluptatem.</td>
    </tr>
    <tr>
      <th>3</th>
      <td>4</td>
      <td>Accusantium Set</td>
      <td>Sweets</td>
      <td>1199</td>
      <td>Diwali</td>
      <td>Corporis odio consequatur perferendis repellen...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>5</td>
      <td>Natus Gift</td>
      <td>Colors</td>
      <td>1444</td>
      <td>All Occasions</td>
      <td>Quis occaecati reprehenderit facere tenetur il...</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>65</th>
      <td>66</td>
      <td>Quas Box</td>
      <td>Colors</td>
      <td>610</td>
      <td>Holi</td>
      <td>Architecto debitis repellendus error ducimus q...</td>
    </tr>
    <tr>
      <th>66</th>
      <td>67</td>
      <td>Maiores Box</td>
      <td>Raksha Bandhan</td>
      <td>1374</td>
      <td>Anniversary</td>
      <td>Earum quos enim minima.</td>
    </tr>
    <tr>
      <th>67</th>
      <td>68</td>
      <td>Quas Gift</td>
      <td>Soft Toys</td>
      <td>597</td>
      <td>Valentine's Day</td>
      <td>Enim non fugit reprehenderit minima.</td>
    </tr>
    <tr>
      <th>68</th>
      <td>69</td>
      <td>Id Box</td>
      <td>Cake</td>
      <td>998</td>
      <td>Holi</td>
      <td>Earum odio vitae mollitia autem.</td>
    </tr>
    <tr>
      <th>69</th>
      <td>70</td>
      <td>Error Gift</td>
      <td>Sweets</td>
      <td>866</td>
      <td>Birthday</td>
      <td>Debitis provident illo aliquam debitis.</td>
    </tr>
  </tbody>
</table>
<p>70 rows × 6 columns</p>
</div>



## 1. Total Revenue: Identify the overall revenue.


```python
## marge data_product table to data_order table
data_order_product=data_product.merge(data_order, how='inner', on ='Product_ID')
data_order_product['Revanue']=data_order_product['Price (INR)']* data_order_product['Quantity']

print(" Totla_Revanue :",  data_order_product['Revanue'].sum())
total_revenue_million = data_order_product['Revanue'].sum() / 1_000_000

print("Total Revenue:", round(total_revenue_million, 2), "Million")
```

     Totla_Revanue : 3520984
    Total Revenue: 3.52 Million
    

## 2. Average Order and Delivery Time: Evaluate the time taken for orders to be delivered.


```python
data_order['Delivery_Date'] = pd.to_datetime(data_order['Delivery_Date'], format='%d-%m-%Y')
data_order['Order_Date'] = pd.to_datetime(data_order['Order_Date'], format='%d-%m-%Y')
```


```python
data_order['data_diff']=data_order['Delivery_Date'].dt.day-data_order['Order_Date'].dt.day

```


```python
avg_delivery_time = data_order['data_diff'].mean()

print("Average Delivery Time:", round(avg_delivery_time, 2), "days")
print("0.18 * 24 = 4.32 hours")
```

    Average Delivery Time: 0.18 days
    0.18 * 24 = 4.32 hours
    

## 3. Monthly Sales Performance: Examine how sales fluctuate across the months of 2023.


```python
data_order_product['Order_Date'] = pd.to_datetime(data_order_product['Order_Date'])

data2023 = data_order_product[data_order_product['Order_Date'].dt.year == 2023]
```

    C:\Users\Tauqeer Hasan\AppData\Local\Temp\ipykernel_1908\703914522.py:1: UserWarning: Parsing dates in %d-%m-%Y format when dayfirst=False (the default) was specified. Pass `dayfirst=True` or specify a format to silence this warning.
      data_order_product['Order_Date'] = pd.to_datetime(data_order_product['Order_Date'])
    


```python
data2023['Month']=data2023['Order_Date'].dt.month
monthly_sales = data2023.groupby('Month')['Revanue'].sum().reset_index()
```


```python
monthly_sales
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Month</th>
      <th>Revanue</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>95468</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2</td>
      <td>704509</td>
    </tr>
    <tr>
      <th>2</th>
      <td>3</td>
      <td>511823</td>
    </tr>
    <tr>
      <th>3</th>
      <td>4</td>
      <td>140393</td>
    </tr>
    <tr>
      <th>4</th>
      <td>5</td>
      <td>150346</td>
    </tr>
    <tr>
      <th>5</th>
      <td>6</td>
      <td>157913</td>
    </tr>
    <tr>
      <th>6</th>
      <td>7</td>
      <td>135826</td>
    </tr>
    <tr>
      <th>7</th>
      <td>8</td>
      <td>737389</td>
    </tr>
    <tr>
      <th>8</th>
      <td>9</td>
      <td>136938</td>
    </tr>
    <tr>
      <th>9</th>
      <td>10</td>
      <td>151619</td>
    </tr>
    <tr>
      <th>10</th>
      <td>11</td>
      <td>449169</td>
    </tr>
    <tr>
      <th>11</th>
      <td>12</td>
      <td>149591</td>
    </tr>
  </tbody>
</table>
</div>




```python

import matplotlib.pyplot as plt

plt.plot(monthly_sales['Month'], monthly_sales['Revanue'])
plt.xlabel("Month")
plt.ylabel("Sales")
plt.title("Monthly Sales Performance - 2023")
plt.show()
```


    
![png](output_18_0.png)
    


## 4. Top Products by Revenue: Determine which products are the top revenue generators.


```python
data_order_product.groupby('Product_Name')['Revanue'].sum().sort_values(ascending=False).head(7)

```




    Product_Name
    Magnam Set      121905
    Quia Gift       114476
    Dolores Gift    106624
    Harum Pack      101556
    Deserunt Box     97665
    Nostrum Box      97656
    Error Gift       97012
    Name: Revanue, dtype: int64




```python
top_product = data_order_product.groupby('Product_Name')['Revanue'].sum()\
.sort_values(ascending=False).head(7)

ax = top_product.plot(kind='bar')

# 🔥 Values show करने के लिए loop
for i, v in enumerate(top_product):
    ax.text(i, v, str(round(v, 2)), ha='center', va='bottom')

plt.title("Top 7 Products by Revenue")
plt.xlabel("Product Name")
plt.ylabel("Revenue")
plt.xticks(rotation=45)
plt.show()
```


    
![png](output_21_0.png)
    


## 5. Customer Spending Analysis: Understand how much customers are spending on average.


```python
data_order_product_customer=data_order_product.merge(data_customer, how='inner', on ='Customer_ID')
data_order_product_customer.groupby('Name')['Revanue'].sum().mean()
```




    np.float64(35209.84)



## 6. Sales Performance by Top 5 Product: Track the sales performance of top 5 products.


```python
top_5_products = data_order_product.groupby('Product_Name')['Revanue'].sum()\
.sort_values(ascending=False).head(5).index
```


```python
top_products_data = data_order_product[
    data_order_product['Product_Name'].isin(top_5_products)
]
```


```python
top_products_data['Order_Date'] = pd.to_datetime(top_products_data['Order_Date'])

sales_trend = top_products_data.groupby(
    ['Product_Name', pd.Grouper(key='Order_Date', freq='M')]
)['Revanue'].sum().reset_index()
sales_trend
```

    C:\Users\Tauqeer Hasan\AppData\Local\Temp\ipykernel_1908\296240766.py:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      top_products_data['Order_Date'] = pd.to_datetime(top_products_data['Order_Date'])
    C:\Users\Tauqeer Hasan\AppData\Local\Temp\ipykernel_1908\296240766.py:4: FutureWarning: 'M' is deprecated and will be removed in a future version, please use 'ME' instead.
      ['Product_Name', pd.Grouper(key='Order_Date', freq='M')]
    




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Product_Name</th>
      <th>Order_Date</th>
      <th>Revanue</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Deserunt Box</td>
      <td>2023-01-31</td>
      <td>1915</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Deserunt Box</td>
      <td>2023-02-28</td>
      <td>9575</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Deserunt Box</td>
      <td>2023-04-30</td>
      <td>26810</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Deserunt Box</td>
      <td>2023-06-30</td>
      <td>7660</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Deserunt Box</td>
      <td>2023-07-31</td>
      <td>13405</td>
    </tr>
    <tr>
      <th>5</th>
      <td>Deserunt Box</td>
      <td>2023-09-30</td>
      <td>7660</td>
    </tr>
    <tr>
      <th>6</th>
      <td>Deserunt Box</td>
      <td>2023-10-31</td>
      <td>19150</td>
    </tr>
    <tr>
      <th>7</th>
      <td>Deserunt Box</td>
      <td>2023-11-30</td>
      <td>1915</td>
    </tr>
    <tr>
      <th>8</th>
      <td>Deserunt Box</td>
      <td>2023-12-31</td>
      <td>9575</td>
    </tr>
    <tr>
      <th>9</th>
      <td>Dolores Gift</td>
      <td>2023-08-31</td>
      <td>106624</td>
    </tr>
    <tr>
      <th>10</th>
      <td>Harum Pack</td>
      <td>2023-02-28</td>
      <td>40950</td>
    </tr>
    <tr>
      <th>11</th>
      <td>Harum Pack</td>
      <td>2023-03-31</td>
      <td>60606</td>
    </tr>
    <tr>
      <th>12</th>
      <td>Magnam Set</td>
      <td>2023-01-31</td>
      <td>1935</td>
    </tr>
    <tr>
      <th>13</th>
      <td>Magnam Set</td>
      <td>2023-02-28</td>
      <td>27090</td>
    </tr>
    <tr>
      <th>14</th>
      <td>Magnam Set</td>
      <td>2023-03-31</td>
      <td>15480</td>
    </tr>
    <tr>
      <th>15</th>
      <td>Magnam Set</td>
      <td>2023-04-30</td>
      <td>3870</td>
    </tr>
    <tr>
      <th>16</th>
      <td>Magnam Set</td>
      <td>2023-05-31</td>
      <td>9675</td>
    </tr>
    <tr>
      <th>17</th>
      <td>Magnam Set</td>
      <td>2023-06-30</td>
      <td>11610</td>
    </tr>
    <tr>
      <th>18</th>
      <td>Magnam Set</td>
      <td>2023-07-31</td>
      <td>17415</td>
    </tr>
    <tr>
      <th>19</th>
      <td>Magnam Set</td>
      <td>2023-09-30</td>
      <td>7740</td>
    </tr>
    <tr>
      <th>20</th>
      <td>Magnam Set</td>
      <td>2023-10-31</td>
      <td>7740</td>
    </tr>
    <tr>
      <th>21</th>
      <td>Magnam Set</td>
      <td>2023-11-30</td>
      <td>11610</td>
    </tr>
    <tr>
      <th>22</th>
      <td>Magnam Set</td>
      <td>2023-12-31</td>
      <td>7740</td>
    </tr>
    <tr>
      <th>23</th>
      <td>Quia Gift</td>
      <td>2023-02-28</td>
      <td>7632</td>
    </tr>
    <tr>
      <th>24</th>
      <td>Quia Gift</td>
      <td>2023-05-31</td>
      <td>6360</td>
    </tr>
    <tr>
      <th>25</th>
      <td>Quia Gift</td>
      <td>2023-06-30</td>
      <td>7632</td>
    </tr>
    <tr>
      <th>26</th>
      <td>Quia Gift</td>
      <td>2023-08-31</td>
      <td>68684</td>
    </tr>
    <tr>
      <th>27</th>
      <td>Quia Gift</td>
      <td>2023-09-30</td>
      <td>7632</td>
    </tr>
    <tr>
      <th>28</th>
      <td>Quia Gift</td>
      <td>2023-10-31</td>
      <td>2544</td>
    </tr>
    <tr>
      <th>29</th>
      <td>Quia Gift</td>
      <td>2023-11-30</td>
      <td>5088</td>
    </tr>
    <tr>
      <th>30</th>
      <td>Quia Gift</td>
      <td>2023-12-31</td>
      <td>8904</td>
    </tr>
  </tbody>
</table>
</div>




```python
import matplotlib.pyplot as plt

for product in sales_trend['Product_Name'].unique():
    product_data = sales_trend[sales_trend['Product_Name'] == product]
    plt.plot(product_data['Order_Date'], product_data['Revanue'], label=product)

plt.legend()
plt.title("Sales Performance of Top 5 Products")
plt.xlabel("Month")
plt.ylabel("Revenue")
plt.show()
```


    
![png](output_28_0.png)
    


 ## 7. Top 10 Cities by Number of Orders: Find out which cities are placing the highest number of orders.


```python
top_city10=data_order_product_customer.groupby('City')['Order_ID'].count()
top_city10.sort_values(ascending=False).head(10).plot(kind='bar')
```




    <Axes: xlabel='City'>




    
![png](output_30_1.png)
    


## 8. Order Quantity vs. Delivery Time: Analyze if higher order quantities impact delivery times.


```python
data_order_product['Delivery_Time_hours'] = pd.to_timedelta(
    data_order_product['Delivery_Time']
).dt.total_seconds() / 3600
```


```python
data_order_product['Delivery_Time_days'] = pd.to_timedelta(
    data_order_product['Delivery_Time']
).dt.total_seconds() / (24*3600)
```


```python
data_order_product['Delivery_Time'] = pd.to_timedelta(
    data_order_product['Delivery_Time']
)
data_order_product['Quantity'].corr(data_order_product['Delivery_Time'])
```




    np.float64(-0.010275488229388879)




```python

```
