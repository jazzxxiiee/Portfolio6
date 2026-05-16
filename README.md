# Portfolio6
#### ===============================================================
## Portfolio 6: Lists
### Jabez Dan Lloyd O. Llanera - BSChE 1A
### Title: National Economic Crisis Intelligence System
#### ===============================================================
```python
print("===== NATIONAL ECONOMIC CRISIS INTELLIGENCE SYSTEM =====\n")
```
#### LIST COLLECTIONS
```python
commodity_names = []

commodity_prices = []

economic_alerts = []
```
#### USER INPUT
```python
analyst_name = input("Enter economic analyst name: ").title()

country_code = input("Enter country monitoring code: ").upper()

total_commodities = int(input("Enter number of commodities to monitor: "))
```
#### BUILDING LISTS
```python
for item in range(total_commodities):

    print("\n========== COMMODITY", item + 1, "==========")

    commodity = input("Enter commodity name: ").title()

    price = float(input("Enter commodity price: "))
```
#### Append Data
```python
    commodity_names.append(commodity)

    commodity_prices.append(price)
```
#### ECONOMIC ANALYSIS
```python
    if price >= 1000:

        economic_alerts.append("CRITICAL INFLATION")

    elif price >= 500:

        economic_alerts.append("HIGH PRICE INSTABILITY")

    else:

        economic_alerts.append("STABLE MARKET")
```
#### LIST FUNCTIONS
```python
highest_price = max(commodity_prices)

lowest_price = min(commodity_prices)

average_price = sum(commodity_prices) / len(commodity_prices)
```
#### SORTING LIST
```python
sorted_prices = commodity_prices[:]

sorted_prices.sort()
```
#### LIST CONCATENATION
```python
economic_database = commodity_names + economic_alerts
```
#### INDEXING AND SLICING
```python
first_commodity = commodity_names[0]

last_commodity = commodity_names[-1]

priority_commodities = commodity_names[:3]
```
#### FINAL ECONOMIC REPORT
```python
print("\n=============== ECONOMIC REPORT ===============")

print("Economic Analyst           :", analyst_name)

print("Country Monitoring Code    :", country_code)

print("Commodity Database         :", commodity_names)

print("Commodity Prices           :", commodity_prices)

print("Economic Alert Database    :", economic_alerts)

print("Combined Economic Data     :", economic_database)

print("First Commodity Recorded   :", first_commodity)

print("Last Commodity Recorded    :", last_commodity)

print("Priority Commodities       :", priority_commodities)

print("Highest Commodity Price    :", highest_price)

print("Lowest Commodity Price     :", lowest_price)

print("Average Commodity Price    :", average_price)

print("Sorted Price Database      :", sorted_prices)
```
#### MEMBERSHIP OPERATOR
```python
if "CRITICAL INFLATION" in economic_alerts:

    print("National Status            : ECONOMIC CRISIS ALERT")

elif "HIGH PRICE INSTABILITY" in economic_alerts:

    print("National Status            : MARKET INSTABILITY")

else:

    print("National Status            : ECONOMY STABLE")

print("================================================")
```
