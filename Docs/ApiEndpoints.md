# API Endpoints Documentation

## Base URL

`/api/v1`

## Authentication

All endpoints require JWT authentication via `Authorization` header unless noted.

## Data Format

- All requests must include `Content-Type: application/json` header
- All responses return JSON with appropriate HTTP status codes
- Successful responses include requested data
- Error responses include `error` message

## Endpoints

### Users

```http
GET    /users/me                     # Get authenticated user profile
PATCH  /users/me                     # Update user profile
GET    /users/me/favorite-locations  # Get user's favorite locations
POST   /users/me/favorite-locations  # Add favorite location
```

### Trips

```http
GET    /trips                # List trips (paginated)
POST   /trips               # Create trip
GET    /trips/:id           # Get trip details
PATCH  /trips/:id           # Update trip
DELETE /trips/:id           # Delete trip

# Trip Members
GET    /trips/:id/members   # List trip members
POST   /trips/:id/members   # Add member
DELETE /trips/:id/members/:userId  # Remove member
```

### Shopping Lists (Nested under Trips)

```http
GET    /trips/:id/shopping-lists        # List trip's shopping lists
POST   /trips/:id/shopping-lists        # Create shopping list
GET    /trips/:id/shopping-lists/:listId  # Get list details
PATCH  /trips/:id/shopping-lists/:listId  # Update list
DELETE /trips/:id/shopping-lists/:listId  # Delete list

# Shopping Items (Nested under Lists)
POST   /shopping-lists/:id/items          # Add items
PATCH  /shopping-lists/:id/items/:itemId  # Update item
DELETE /shopping-lists/:id/items/:itemId  # Delete item
```

### Locations

```http
GET    /locations            # List locations
POST   /locations           # Create location
GET    /locations/:id       # Get location details
PATCH  /locations/:id       # Update location
DELETE /locations/:id       # Delete location

# Location Inventory
GET    /locations/:id/inventory      # Get inventory history
POST   /locations/:id/inventory      # Update inventory
```

### Recipe Management

```http
GET    /recipes            # List recipes
POST   /recipes           # Create recipe
GET    /recipes/:id       # Get recipe details
PATCH  /recipes/:id       # Update recipe
DELETE /recipes/:id       # Delete recipe

# Recipe Translations
GET    /recipes/:id/translations         # List translations
POST   /recipes/:id/translations         # Add translation
PATCH  /recipes/:id/translations/:lang   # Update translation
```

## Query Parameters

### Pagination (All list endpoints)

```
page:     number  # Page number (default: 1)
limit:    number  # Items per page (default: 20, max: 100)
```

### Filtering & Sorting

```
sort:     string   # Field and direction (e.g. "created_at:desc")
q:        string   # Search query
filter:   object   # Field-specific filters
```

### Location-specific

```
near:     [lat,lng] # Find locations near coordinates
radius:   number    # Search radius in kilometers
type:     string    # Filter by location type
```

## Example Requests/Responses

### Create Trip

```http
POST /api/v1/trips

Request:
{
  "name": "Weekend at Jilotepec",
  "start_date": "2025-03-15",
  "end_date": "2025-03-16",
  "location_name": "Jilotepec",
  "location_coordinates": {
    "lat": 19.9526,
    "lng": -99.5346
  },
  "trip_type": "local",
  "climber_count": 4,
  "kitchen_type": "camping_stove",
  "expense_config": {
    "split_method": "equal",
    "currency": "MXN"
  }
}

Response: 201 Created
{
  "id": "uuid",
  "name": "Weekend at Jilotepec",
  "created_at": "2025-02-23T12:00:00Z",
  // ... other trip fields
}
```

### Error Response

```http
400 Bad Request
{
  "error": "Validation failed",
  "details": {
    "start_date": "must be after today"
  }
}
```

## Implementation References
| Feature | Implementation Details |
|---------|----------------------|
| Authentication | See [Security Documentation](Security#authentication--authorization) |
| Data Storage | See [Database Schema](DatabaseSchema) |
| Error Codes | See [Error Handling Strategy](ErrorHandlingStrategy#error-codes) |
