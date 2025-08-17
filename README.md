
# Public Transport Delay Prediction

This project predicts delays in public transport based on historical data.

## Features
- Load and analyze transport data from CSV.
- Show average delays per route.
- Predict expected delay for a route based on day and weather.

## How to Run
1. Clone this repository.
2. Make sure `transport_delays.csv` is inside the `data/` folder.
3. Compile all Java files:
   javac src/*.java
4. Run the project:
   java src.Main

## Dataset
- Columns: Date, DayOfWeek, Route, ScheduledDeparture, ActualDeparture, Weather
