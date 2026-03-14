```mermaid
classDiagram
    class User {
        +String id
        +String email
        +String passwordHash
        +login()
        +updateProfile()
    }

    class Product {
        +String productId
        +String url
        +String name
        +String competitorName
        +Float targetMargin
        +scrape()
    }

    class PriceHistory {
        +String historyId
        +Float recordedPrice
        +Boolean inStock
        +DateTime timestamp
        +calculateTrend()
    }

    class AlertConfig {
        +String alertId
        +Float priceThreshold
        +String notificationEmail
        +checkThreshold(currentPrice)
    }

    class ScrapeEngine {
        +fetchHTML(url)
        +parseJSON(data)
        +normalizeData()
    }

    %% Relationships
    User "1" *-- "many" Product : tracks
    User "1" *-- "many" AlertConfig : configures
    Product "1" *-- "many" PriceHistory : has
    Product "1" -- "1" AlertConfig : triggers
    ScrapeEngine ..> Product : updates
```