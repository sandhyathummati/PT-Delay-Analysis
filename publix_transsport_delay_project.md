
---

### **Project Structure**
```
PublicTransportDelayPrediction/
│
├── data/
│   └── transport_delays.csv
│
├── src/
│   ├── Main.java
│   ├── DataLoader.java
│   ├── DelayAnalyzer.java
│   └── Predictor.java
│
├── README.md
└── .gitignore
```

---

### **1. transport_delays.csv (sample)**
```csv
Date,DayOfWeek,Route,ScheduledDeparture,ActualDeparture,Weather
2025-08-01,Monday,RouteA,08:00,08:05,Sunny
2025-08-01,Monday,RouteB,09:00,09:02,Rainy
2025-08-02,Tuesday,RouteA,08:00,08:10,Cloudy
2025-08-02,Tuesday,RouteB,09:00,09:00,Sunny
```

---

### **2. Main.java**
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        String filePath = "data/transport_delays.csv";

        DataLoader loader = new DataLoader();
        List<Map<String, String>> records = loader.loadCSV(filePath);

        DelayAnalyzer analyzer = new DelayAnalyzer(records);
        analyzer.printSummary();

        Predictor predictor = new Predictor(records);
        Scanner sc = new Scanner(System.in);

        System.out.println("Enter Route:");
        String route = sc.nextLine();
        System.out.println("Enter Day of Week:");
        String day = sc.nextLine();
        System.out.println("Enter Weather:");
        String weather = sc.nextLine();

        double predictedDelay = predictor.predictDelay(route, day, weather);
        System.out.println("Predicted delay for " + route + ": " + predictedDelay + " minutes");
    }
}
```

---

### **3. DataLoader.java**
```java
import java.io.*;
import java.util.*;

public class DataLoader {

    public List<Map<String, String>> loadCSV(String filePath) {
        List<Map<String, String>> records = new ArrayList<>();
        try (BufferedReader br = new BufferedReader(new FileReader(filePath))) {
            String line = br.readLine(); // Skip header
            String[] headers = line.split(",");

            while ((line = br.readLine()) != null) {
                String[] values = line.split(",");
                Map<String, String> record = new HashMap<>();
                for (int i = 0; i < headers.length; i++) {
                    record.put(headers[i], values[i]);
                }
                records.add(record);
            }

        } catch (IOException e) {
            e.printStackTrace();
        }
        return records;
    }
}
```

---

### **4. DelayAnalyzer.java**
```java
import java.util.*;

public class DelayAnalyzer {
    private List<Map<String, String>> data;

    public DelayAnalyzer(List<Map<String, String>> data) {
        this.data = data;
    }

    public void printSummary() {
        System.out.println("Summary of delays:");
        Map<String, List<Integer>> routeDelays = new HashMap<>();

        for (Map<String, String> record : data) {
            String route = record.get("Route");
            int scheduled = Integer.parseInt(record.get("ScheduledDeparture").replace(":", ""));
            int actual = Integer.parseInt(record.get("ActualDeparture").replace(":", ""));
            int delay = actual - scheduled;

            routeDelays.putIfAbsent(route, new ArrayList<>());
            routeDelays.get(route).add(delay);
        }

        for (String route : routeDelays.keySet()) {
            List<Integer> delays = routeDelays.get(route);
            double avgDelay = delays.stream().mapToInt(Integer::intValue).average().orElse(0);
            System.out.println(route + " - Average Delay: " + avgDelay + " minutes");
        }
    }
}
```

---

### **5. Predictor.java**
```java
import java.util.*;

public class Predictor {
    private List<Map<String, String>> data;

    public Predictor(List<Map<String, String>> data) {
        this.data = data;
    }

    public double predictDelay(String route, String day, String weather) {
        List<Integer> matchingDelays = new ArrayList<>();

        for (Map<String, String> record : data) {
            if (record.get("Route").equalsIgnoreCase(route)
                    && record.get("DayOfWeek").equalsIgnoreCase(day)
                    && record.get("Weather").equalsIgnoreCase(weather)) {

                int scheduled = Integer.parseInt(record.get("ScheduledDeparture").replace(":", ""));
                int actual = Integer.parseInt(record.get("ActualDeparture").replace(":", ""));
                matchingDelays.add(actual - scheduled);
            }
        }

        return matchingDelays.stream().mapToInt(Integer::intValue).average().orElse(0);
    }
}
```

---

### **6. README.md**
```markdown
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
   ```
   javac src/*.java
   ```
4. Run the project:  
   ```
   java src.Main
   ```

## Dataset
- Columns: Date, DayOfWeek, Route, ScheduledDeparture, ActualDeparture, Weather
```

---

### **7. .gitignore**
```gitignore
*.class
```

---

