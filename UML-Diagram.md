```mermaid
classDiagram
direction LR

namespace Presentation {
  class ScrapesRunRoute {
    +POST runScrape()
    +DELETE deleteRun()
  }
  class ScrapesRunStreamRoute {
    +GET streamRunScrape()
  }
  class ScrapesSitesRoute {
    +GET listSites()
  }
  class TrackedProductsRoute {
    +GET listTracked()
    +POST track()
    +DELETE untrack()
  }
  class ProductDetailRoute {
    +GET getProductDetail()
  }
}

namespace BusinessLogic {
  class SaveScrapeRunService {
    +saveScrapeRun(input)
  }
  class GetScrapeRunService {
    +getScrapeRun(input)
  }
  class ListScrapeSitesService {
    +listScrapeSites(input)
  }
  class DeleteScrapeRunService {
    +deleteScrapeRun(input)
  }
  class TrackProductService {
    +trackProduct(input)
  }
  class UntrackProductService {
    +untrackProduct(input)
  }
  class GetTrackedProductsService {
    +listTrackedProducts(input)
    +getTrackedProduct(input)
  }
  class GetProductDetailService {
    +getProductDetail(input)
  }
  class ScheduledScrapingService {
    +initializeScheduledScraping()
    +runScheduledTrackingSweep()
  }
  class ScraperEngine {
    +execute(request)
  }
}

namespace Persistence {
  class UsersRepository
  class ScrapesRepository
  class TrackedProductsRepository
  class TrackingRunsRepository
  class ProductDetailsRepository
  class SqliteDatabase
}

ScrapesRunRoute --> SaveScrapeRunService : calls
ScrapesRunRoute --> DeleteScrapeRunService : calls
ScrapesRunStreamRoute --> SaveScrapeRunService : calls
ScrapesRunStreamRoute --> ScraperEngine : calls
ScrapesSitesRoute --> ListScrapeSitesService : calls
TrackedProductsRoute --> TrackProductService : calls
TrackedProductsRoute --> UntrackProductService : calls
TrackedProductsRoute --> GetTrackedProductsService : calls
ProductDetailRoute --> GetProductDetailService : calls

SaveScrapeRunService --> ScrapesRepository : uses
GetScrapeRunService --> ScrapesRepository : uses
ListScrapeSitesService --> ScrapesRepository : uses
DeleteScrapeRunService --> ScrapesRepository : uses
TrackProductService --> TrackedProductsRepository : uses
UntrackProductService --> TrackedProductsRepository : uses
GetTrackedProductsService --> TrackedProductsRepository : uses
GetProductDetailService --> ProductDetailsRepository : uses
ScheduledScrapingService --> TrackedProductsRepository : uses
ScheduledScrapingService --> TrackingRunsRepository : uses
ScheduledScrapingService --> SaveScrapeRunService : uses
ScheduledScrapingService --> ScraperEngine : uses

UsersRepository --> SqliteDatabase : SQL
ScrapesRepository --> SqliteDatabase : SQL
TrackedProductsRepository --> SqliteDatabase : SQL
TrackingRunsRepository --> SqliteDatabase : SQL
ProductDetailsRepository --> SqliteDatabase : SQL

```
```mermaid
classDiagram
direction LR

class User {
  +id
  +email
  +password
  +username
}
class Store {
  +id
  +domain
  +platform
}
class ScrapeRun {
  +id
  +started_at
  +finished_at
  +status
}
class UserScrapeRun {
  +user_id
  +scrape_run_id
  +store_id
}
class SourceProduct {
  +id
  +store_id
  +product_url
  +title
}
class SourceVariant {
  +id
  +source_product_id
  +variant_title
}
class ProductObservation {
  +id
  +scrape_run_id
  +source_variant_id
  +price
  +observed_at
}
class TrackedProduct {
  +id
  +user_id
  +source_product_id
}
class TrackingRun {
  +scrape_run_id
  +trigger_type
  +status
}

Store "1" *-- "*" SourceProduct : owns
SourceProduct "1" *-- "*" SourceVariant : owns
SourceVariant "1" *-- "*" ProductObservation : owns snapshots
User "1" *-- "*" TrackedProduct : tracks

ScrapeRun "1" o-- "*" ProductObservation : records
ScrapeRun "1" o-- "0..1" TrackingRun : evaluated by

User "1" --> "*" UserScrapeRun : access link
ScrapeRun "1" --> "*" UserScrapeRun : access link
Store "1" --> "*" UserScrapeRun : scoped link

```