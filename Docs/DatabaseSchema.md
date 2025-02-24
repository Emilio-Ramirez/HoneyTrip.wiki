# HoneyTrip Database Documentation

## Overview

The database is structured to support a climbing trip meal planner with offline-first capabilities.
The schema handles user data, trip planning, recipes, and location-based services.

Core requirements addressed:

- Offline operation support
- Multi-language content
- Group collaboration
- Location tracking
- Shopping management

```mermaid
erDiagram
    %% Core Entities and Primary Relationships
    users ||--o{ trips : creates
    users ||--o{ recipes : creates
    users ||--o{ locations : manages

    trips ||--o{ trip_members : includes
    trips ||--o{ shopping_lists : has
    trips ||--|| locations : "located at"

    recipes ||--o{ recipe_translations : "translated to"
    recipes ||--o{ recipe_tag_links : "tagged with"
    recipe_tags ||--o{ recipe_tag_links : "used in"

    shopping_lists ||--o{ shopping_items : contains
    shopping_items ||--o{ purchase_history : "tracked in"

    locations ||--o{ store_inventory_history : tracks
    locations ||--o{ purchase_history : "recorded at"
    locations ||--o{ user_favorite_locations : "favorited by"

    users ||--o{ user_favorite_locations : has
    users ||--o{ sync_queue : "generates"
```

## Complete Diagram

```mermaid
erDiagram
    %% User Management
    users {
        uuid id PK
        string email
        string name
        string profile_photo_url
        string bio
        string default_language
        timestamp created_at
        timestamp updated_at
        timestamp last_sync_at
        jsonb preferences
        jsonb metadata
    }

    user_favorite_locations {
        uuid user_id PK,FK
        uuid location_id PK,FK
        string notes
        timestamp created_at
    }

    %% Trip Management
    trips {
        uuid id PK
        string name
        uuid creator_id FK
        date start_date
        date end_date
        string location_name
        point location_coordinates
        enum trip_type
        int climber_count
        string kitchen_type
        text notes
        jsonb expense_config
        timestamp created_at
        timestamp updated_at
        int sync_version
    }

    trip_members {
        uuid trip_id PK,FK
        uuid user_id PK,FK
        string role
        timestamp joined_at
    }

    %% Recipe Management
    recipes {
        uuid id PK
        string name
        uuid creator_id FK
        text description
        int servings
        int prep_time_minutes
        int cook_time_minutes
        enum[] kitchen_requirements
        string[] equipment_needed
        boolean is_public
        string default_language
        jsonb[] instructions
        timestamp created_at
        timestamp updated_at
    }

    recipe_translations {
        uuid recipe_id PK,FK
        string language PK
        string name
        text description
    }

    recipe_tags {
        uuid id PK
        string name
        string type
        timestamp created_at
    }

    recipe_tag_links {
        uuid recipe_id PK,FK
        uuid tag_id PK,FK
    }

    %% Shopping Management
    shopping_lists {
        uuid id PK
        uuid trip_id FK
        string name
        timestamp created_at
        timestamp updated_at
    }

    shopping_items {
        uuid id PK
        uuid list_id FK
        string item_name
        decimal quantity
        string unit
        boolean purchased
        uuid purchased_by FK
        timestamp purchased_at
        decimal estimated_cost
        decimal actual_cost
        text notes
        timestamp created_at
        timestamp updated_at
    }

    %% Location Management
    locations {
        uuid id PK
        string name
        string location_type
        point coordinates
        text address
        text notes
        uuid created_by FK
        timestamp created_at
        timestamp updated_at
    }

    store_inventory_history {
        uuid location_id PK,FK
        string ingredient_name PK
        decimal availability_score
        numrange typical_price_range
        timestamp last_seen_at
        timestamp updated_at
    }

    purchase_history {
        uuid id PK
        uuid shopping_item_id FK
        uuid location_id FK
        string item_name
        decimal price
        timestamp purchased_at
        boolean found_easily
        text notes
    }

    %% Sync Management
    sync_queue {
        uuid id PK
        uuid user_id FK
        string entity_type
        uuid entity_id
        string action
        jsonb data
        timestamp created_at
        timestamp processed_at
        string status
        int retry_count
    }

    %% Relationships
    users ||--o{ user_favorite_locations : "favorites"
    users ||--o{ trips : "creates"
    users ||--o{ trip_members : "joins"
    users ||--o{ recipes : "creates"
    users ||--o{ sync_queue : "has"
    users ||--o{ shopping_items : "purchases"
    users ||--o{ locations : "creates"

    trips ||--o{ trip_members : "includes"
    trips ||--o{ shopping_lists : "has"
    trips ||--|| locations : "located_at"

    recipes ||--o{ recipe_translations : "translated_to"
    recipes ||--o{ recipe_tag_links : "tagged_with"
    recipe_tags ||--o{ recipe_tag_links : "used_in"

    shopping_lists ||--o{ shopping_items : "contains"
    shopping_items ||--o{ purchase_history : "tracked_in"

    locations ||--o{ store_inventory_history : "tracks"
    locations ||--o{ purchase_history : "recorded_at"
    locations ||--o{ user_favorite_locations : "favorited_by"
```

## Related Documents
- For API endpoints using this schema, see [API Endpoints](ApiEndpoints)
- For data security implementation, see [Security Documentation](Security#data-security)
- For offline data handling, see [System Overview](SystemOverview#offline-functionality)
