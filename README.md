# Smiley | Hyperlocal Product Discovery Platform

**Discover Local. Connect Directly. Shop Smarter.**

Smiley is a hyperlocal product discovery platform that connects local retailers with nearby customers. It enables shopkeepers to showcase their products digitally while helping customers discover products available in nearby physical stores.

## Core Features

- **Location-Based Discovery:** Find nearby shops using geographical coordinates.
- **Business Profiles:** Dedicated profiles for shopkeepers.
- **Product Management:** Create and manage product listings.
- **Interactive Product Feed:** Explore products from local businesses.
- **Authentication:** JWT-based authentication and role-based functionality.
- **Real-Time Communication:** WebSocket-based bidirectional communication between connected clients and backend.
- **Geospatial Search:** MongoDB GeoJSON and 2dsphere indexing.
- **Cloud Media Storage:** Product image management using Cloudinary.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Real-Time Communication | WebSocket |
| In-Memory Data Store | Redis |
| Authentication | JWT |
| Media Storage | Cloudinary |
| Containerization | Docker |
| Tools | Git, GitHub, Postman |

## System Architecture

Smiley follows a client-server architecture:

1. **Frontend:** React.js handles the user interface and communicates with backend services.
2. **Backend:** Node.js and Express.js manage business logic, authentication, and RESTful APIs.
3. **Database:** MongoDB stores users, shops, products, and geographical coordinates.
4. **WebSocket:** Enables persistent, full-duplex communication for real-time events.
5. **Redis:** Supports in-memory backend operations.
6. **Cloudinary:** Handles product image storage and delivery.

## Future Enhancements

- Real-time product availability synchronization.
- Advanced product recommendations.
- WhatsApp-based product publishing.
- Online ordering and payment integration.

---

## Author

**Tabrez Khan**

Full-Stack Developer | Software Engineering
