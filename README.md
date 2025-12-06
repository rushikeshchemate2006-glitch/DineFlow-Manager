# DineFlow Manager 🍽️

> Real-time Restaurant Inventory & Order Management System

A comprehensive, production-ready solution for managing restaurant inventory, orders, and kitchen operations in real-time. Built with modern tech stack for scalability and performance.

## ✨ Key Features

### 📊 Dashboard & Analytics
- Real-time sales analytics and daily reports
- Order status tracking and performance metrics
- Interactive charts and data visualization
- Export reports to PDF/CSV

### 📦 Inventory Management
- Live stock level tracking with visual indicators
- Low stock alerts (< 20% threshold)
- Add/Edit/Delete inventory items
- Unit tracking (kg, pieces, liters, etc.)
- Inventory history and usage analytics

### 🍔 Menu Management
- Dynamic menu item creation and editing
- Category-based organization
- Price management and updates
- Real-time menu synchronization

### 📋 Order Management
- Create and process orders efficiently
- Status tracking: New → Preparing → Ready → Delivered
- Delivery time estimation
- Order history and archival
- Order search and filtering

### 🍳 Kitchen Display System (KDS)
- Live order queue with preparation status
- Real-time order updates via WebSockets
- Time tracking for each order
- Priority ordering system
- Visual status indicators

### 🤝 Supplier Management
- Track supplier information
- Manage supplier relationships
- Order tracking and coordination

### 🔒 Security & Multi-Tenancy
- Restaurant-level data isolation
- Role-based access control (Admin, Kitchen Staff, Manager)
- Secure WebSocket filtering
- Input validation and sanitization

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI framework
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **React Query** - Data fetching & caching
- **Socket.io Client** - Real-time communication
- **Shadcn UI** - Component library

### Backend
- **Node.js & Express** - Server framework
- **TypeScript** - Type safety
- **Prisma** - ORM & database management
- **Socket.io** - WebSocket integration
- **Zod** - Schema validation
- **PostgreSQL** - Database

### Deployment
- **Replit** - Cloud hosting
- **Vercel Ready** - Frontend deployment
- **Railway/Render Ready** - Backend deployment

## 🚀 Quick Start

### Prerequisites
- Node.js 16+
- npm or yarn
- PostgreSQL (or use Replit's built-in DB)

### Installation

```bash
# Clone the repository
git clone https://github.com/rushikeshchemate2006-glitch/DineFlow-Manager.git
cd DineFlow-Manager

# Install dependencies
npm install

# Setup environment variables
cp .env.example .env.local

# Run database migrations
npm run db:push

# Start development server
npm run dev
```

## 📱 Usage

### Admin Dashboard
1. Login with admin credentials
2. Create restaurant and add staff
3. Manage menu items and inventory
4. View analytics and reports

### Kitchen Staff
1. Login to Kitchen Display System
2. View incoming orders in real-time
3. Update order status as items are prepared
4. Receive notifications for new orders

### Manager
1. Monitor restaurant operations
2. Review inventory levels
3. Generate reports
4. Manage suppliers

## 📊 Project Structure

```
.
├── client/                 # React frontend
│   ├── src/
│   │   ├── pages/         # Page components
│   │   ├── components/    # Reusable components
│   │   ├── contexts/      # React contexts
│   │   ├── hooks/         # Custom hooks
│   │   └── lib/           # Utilities
│
├── server/                # Node.js backend
│   ├── routes.ts          # API endpoints
│   ├── storage.ts         # Database operations
│   ├── db.ts              # Database connection
│   └── replitAuth.ts      # Authentication

└── shared/                # Shared types & schemas
    └── schema.ts          # Database schema
```

## 🔌 API Endpoints

### Restaurants
- `GET /api/restaurants` - List all restaurants
- `POST /api/restaurants` - Create new restaurant
- `PATCH /api/restaurants/:id` - Update restaurant

### Orders
- `GET /api/orders` - Fetch orders
- `POST /api/orders` - Create order
- `PATCH /api/orders/:id` - Update order status

### Inventory
- `GET /api/inventory` - List inventory items
- `POST /api/inventory` - Add item
- `PATCH /api/inventory/:id` - Update stock level
- `DELETE /api/inventory/:id` - Remove item

## 🔄 Real-time Features

DineFlow Manager uses WebSockets for real-time updates:

- **Order Updates** - Instant status changes across all connected clients
- **Inventory Changes** - Real-time stock level updates
- **Notifications** - Push alerts for low inventory and new orders
- **User Activity** - Live collaboration for kitchen staff

## 🌐 Live Demo

[Deploy on Replit](https://dine-flow-manager--.replit.app)

## 📈 Future Roadmap

- [ ] Mobile app (React Native)
- [ ] Payment gateway integration (Stripe, Razorpay)
- [ ] SMS/Email notifications
- [ ] Advanced analytics with ML predictions
- [ ] Employee management system
- [ ] Customer loyalty program
- [ ] Multi-language support
- [ ] Dark mode optimization

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

MIT License - feel free to use this project for personal or commercial purposes.

## 👨‍💻 Author

**Rushikesh Chemate**
- GitHub: [@rushikeshchemate2006-glitch](https://github.com/rushikeshchemate2006-glitch)
- Portfolio: [dine-flow-manager--.replit.app](https://dine-flow-manager--.replit.app)

## 🙏 Acknowledgments

- Built with Replit AI Agent
- Inspired by modern restaurant management systems
- Thanks to the open-source community

---

**Made with ❤️ for restaurant operations**
