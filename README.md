# Discovery Server (osm-eureka)

Netflix Eureka server for service registration and discovery.

## 🚀 Getting Started
```bash
./mvnw spring-boot:run
```

## ⚙️ Optimization Config
This server has been tuned for fast startup detection:
- `eviction-interval-timer-in-ms`: `5000` (Cleans up dead instances every 5s)
- `response-cache-update-interval-ms`: `5000` (Updates the registry cache every 5s)

## 📊 Dashboard
Once running, the dashboard is available at:
`http://localhost:8761`
