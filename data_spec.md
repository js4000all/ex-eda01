# csv/air_quality_delhi.csv

## Format
CSV (tabular); also suitable for Parquet for large-scale processing

## Columns / schema (example and types):
- timestamp: string / datetime (e.g., 01-01-2019 00:00)
- location_name: string (Delhi, Faridabad, Ghaziabad, Gurgaon, Noida)
- location_lat: float (latitude)
- location_lon: float (longitude)
- co: float (CO concentration; units not shown: likely ppm or mg/m³)
- no2: float (NO₂ concentration; µg/m³ or ppb)
- o3: float (O₃ concentration)
- pm10: float (PM10 concentration, µg/m³)
- pm25: float (PM2.5 concentration, µg/m³)
- so2: float (SO₂ concentration)
- aqi: float (Air Quality Index numeric)
- aqi_category: string (categorical: Poor, Moderate, Satisfactory, etc.)
- hour: int (0–23)
- day: int (1–31)
- month: int (1–12)
- year: int (e.g., 2019)
- day_of_week: int (1–7 or 0–6 depending on encoding)
- is_weekend: binary/int (0/1)

# csv/food_orders.csv

## Format
CSV (tabular)

## Columns / schema:
- Order ID
- Customer ID
- Restaurant ID
- Order Date and Time
- Delivery Date and Time
- Order Value
- Delivery Fee
- Payment Method
- Discounts and Offers
- Commission Fee
- Payment Processing Fee
- Refunds/Chargebacks
