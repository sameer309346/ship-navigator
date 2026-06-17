# Ship Navigator Architecture

## Overview

Ship Navigator is a full-stack web application for tracking and navigating ships across the oceans. The architecture consists of three main layers: frontend, backend, and database.

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Frontend (React)                        │
│  - Dashboard                                                │
│  - Ships Management                                         │
│  - Voyages Tracking                                         │
│  - Interactive Map (Leaflet.js)                             │
│  - Real-time Updates (Socket.IO)                            │
└────────────────────────────────────────────────────────────┘
                            ↕
                        HTTP/WebSocket
                            ↕
┌─────────────────────────────────────────────────────────────┐
│               Backend (Node.js/Express)                     │
│  - Ship Routes (/api/ships)                                 │
│  - Voyage Routes (/api/voyages)                             │
│  - Navigation Routes (/api/navigation)                      │
│  - Real-time Events (Socket.IO)                             │
│  - Authentication & Authorization                           │
└────────────────────────────────────────────────────────────┘
                            ↕
                         MongoDB
                            ↕
┌─────────────────────────────────────────────────────────────┐
│              Database (MongoDB)                             │
│  - Ships Collection                                         │
│  - Voyages Collection                                       │
│  - Routes Collection                                        │
└─────────────────────────────────────────────────────────────┘
```

## Frontend Architecture

### Components
- **Navigation**: Main navigation bar with links to all pages
- **Dashboard**: Overview of fleet statistics
- **ShipsPage**: Display all ships in a table
- **VoyagesPage**: Display all voyages with detailed information
- **MapPage**: Interactive map showing ship positions

### State Management
- React Context API for Socket.IO connection
- Local component state for UI management
- Real-time updates through WebSocket events

### Styling
- CSS Modules for component-specific styles
- Responsive design with CSS Grid and Flexbox
- Consistent color scheme and typography

## Backend Architecture

### API Routes

#### Ships (`/api/ships`)
- `GET /` - Retrieve all ships
- `GET /:id` - Get specific ship details
- `POST /` - Create new ship
- `PUT /:id` - Update ship information
- `PUT /:id/position` - Update ship position and heading
- `DELETE /:id` - Delete ship

#### Voyages (`/api/voyages`)
- `GET /` - Retrieve all voyages
- `GET /:id` - Get specific voyage
- `GET /ship/:shipId` - Get voyages for a specific ship
- `POST /` - Create new voyage
- `PUT /:id` - Update voyage
- `DELETE /:id` - Delete voyage

#### Navigation (`/api/navigation`)
- `GET /` - Get all routes
- `GET /:id` - Get specific route
- `GET /ship/:shipId` - Get routes for a ship
- `POST /` - Create new route
- `POST /:id/waypoints` - Add waypoint to route
- `PUT /:id` - Update route
- `DELETE /:id` - Delete route

### Real-time Events
The backend emits the following Socket.IO events:
- `ship-created` - When a new ship is added
- `ship-updated` - When ship data is updated
- `ship-deleted` - When a ship is removed
- `ship-position-updated` - When ship position changes
- `voyage-created` - When a new voyage is created
- `voyage-updated` - When voyage data is updated
- `voyage-deleted` - When a voyage is deleted
- `route-created` - When a new route is created
- `route-updated` - When route is updated
- `waypoint-added` - When a waypoint is added to a route

## Database Schema

### Ships Collection
```javascript
{
  name: String,
  type: String,
  imo: String (unique),
  mmsi: String (unique),
  callSign: String,
  length: Number,
  width: Number,
  capacity: Number,
  registrationPort: String,
  flagState: String,
  owner: String,
  latitude: Number,
  longitude: Number,
  heading: Number,
  speed: Number,
  status: String (enum: anchored|underway|moored|docked|maintenance),
  lastUpdate: Date,
  createdAt: Date,
  updatedAt: Date
}
```

### Voyages Collection
```javascript
{
  shipId: ObjectId,
  origin: String,
  destination: String,
  departureTime: Date,
  estimatedArrivalTime: Date,
  actualArrivalTime: Date,
  cargo: String,
  cargoWeight: Number,
  distance: Number,
  status: String (enum: planned|in-progress|completed|cancelled),
  notes: String,
  createdAt: Date,
  updatedAt: Date
}
```

### Routes Collection
```javascript
{
  shipId: ObjectId,
  voyageId: ObjectId,
  waypoints: [
    {
      latitude: Number,
      longitude: Number,
      name: String,
      timestamp: Date
    }
  ],
  totalDistance: Number,
  estimatedDuration: Number,
  status: String (enum: active|completed|cancelled),
  createdAt: Date,
  updatedAt: Date
}
```

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend | React 18 | UI framework |
| Frontend | TypeScript | Type safety |
| Frontend | Leaflet.js | Interactive maps |
| Frontend | Socket.IO | Real-time updates |
| Backend | Node.js | Runtime |
| Backend | Express | API framework |
| Backend | TypeScript | Type safety |
| Backend | Socket.IO | Real-time communication |
| Backend | Mongoose | MongoDB ORM |
| Database | MongoDB | Document database |

## Deployment

### Docker Deployment
Use `docker-compose.yml` to deploy the entire stack:
```bash
docker-compose up -d
```

This will start:
- MongoDB on port 27017
- Backend on port 5000
- Frontend on port 3000

## Future Enhancements

1. **Authentication & Authorization**
   - JWT-based authentication
   - Role-based access control

2. **Advanced Features**
   - Weather integration
   - Route optimization
   - Predictive analytics
   - Maintenance scheduling

3. **Performance**
   - Caching layer (Redis)
   - Database indexing
   - API rate limiting

4. **Monitoring & Logging**
   - Application performance monitoring
   - Centralized logging
   - Error tracking

5. **Mobile App**
   - Native mobile application
   - Offline capability
