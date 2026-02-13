# Bhandar X Backend

Express.js + MongoDB backend for Bhandar X Inventory Management System.

## Quick Start

```bash
# Install dependencies
npm install

# Copy environment file
cp .env.example .env

# Edit .env with your settings

# Start development server
npm run dev

# Start production server
npm start
```

## Scripts

- `npm start` - Start production server
- `npm run dev` - Start development server with hot reload
- `npm test` - Run tests

## Project Structure

```
src/
├── controllers/     # Route handlers
├── models/          # MongoDB schemas
├── routes/          # API routes
├── middlewares/     # Auth, validation, error handling
├── services/        # Business logic (if needed)
├── utils/           # Helper functions
├── config/          # Configuration files
└── app.js           # Application entry point
```

## Database Models

### User
- Authentication and user management
- Role-based access control

### Organization
- Multi-tenant organization data
- Subscription and settings

### Product
- Product catalog with SKU, barcode
- Pricing and tax information

### Stock
- Real-time inventory tracking
- Multi-warehouse support

### Sale/Purchase
- Order management
- Payment tracking

## API Response Format

All API responses follow this format:

```json
{
  "success": true,
  "message": "Optional message",
  "data": { ... }
}
```

Error responses:

```json
{
  "success": false,
  "message": "Error description",
  "errors": [ ... ] // Validation errors
}
```

## Authentication

The API uses JWT tokens for authentication:

1. Login to get access and refresh tokens
2. Include access token in Authorization header: `Bearer <token>`
3. Use refresh token to get new access token when expired

## Error Codes

| Status Code | Description |
|-------------|-------------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Server Error |
