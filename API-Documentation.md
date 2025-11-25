# 🔌 API Documentation

<div align="center">

**Complete API reference for AppClust integration and development**

[![API Docs](https://img.shields.io/badge/API-Documentation-blue)](https://sites.appclust.com/)
[![Dashboard](https://img.shields.io/badge/Dashboard-Access-green)](https://dashboard.appclust.com)
[![Support](https://img.shields.io/badge/Support-Discussions-orange)](https://github.com/Erratums/ims-support/discussions)

</div>

---

## 📋 Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
- [Authentication](#authentication)
- [API Endpoints](#api-endpoints)
- [Request & Response Format](#request--response-format)
- [Error Handling](#error-handling)
- [Webhooks](#webhooks)
- [SDKs & Libraries](#sdks--libraries)
- [Rate Limits](#rate-limits)
- [Best Practices](#best-practices)
- [Examples](#examples)
- [Resources](#resources)

---

## Overview

AppClust provides a comprehensive RESTful API that allows you to integrate your applications, websites, and services with the AppClust platform. The API follows REST principles and returns JSON responses.

### Key Features

- ✅ **RESTful API** - Standard HTTP methods and status codes
- ✅ **JSON Format** - Easy to parse and integrate
- ✅ **Authentication** - Secure API key-based authentication
- ✅ **Webhooks** - Real-time event notifications
- ✅ **Comprehensive Documentation** - Detailed API reference
- ✅ **SDKs Available** - Pre-built libraries for popular languages
- ✅ **Rate Limiting** - Fair usage policies

### API Base URL

```
https://api.appclust.com/v1
```

### Official Documentation

For the most up-to-date API documentation, visit:
**https://sites.appclust.com/**

---

## Getting Started

### Step 1: Get Your API Key

1. Log in to your [AppClust Dashboard](https://dashboard.appclust.com)
2. Navigate to **Settings** → **API Access**
3. Generate a new API key
4. Copy and securely store your API key

> ⚠️ **Important:** Keep your API key secure and never expose it in client-side code

### Step 2: Test Your Connection

Test your API key with a simple request:

```bash
curl -X GET "https://api.appclust.com/v1/health" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

### Step 3: Explore the API

- Review the [official API documentation](https://sites.appclust.com/)
- Check available endpoints
- Review request/response examples
- Test endpoints using the API explorer

---

## Authentication

### API Key Authentication

All API requests require authentication using an API key in the Authorization header.

**Header Format:**
```
Authorization: Bearer YOUR_API_KEY
```

**Example:**
```bash
curl -X GET "https://api.appclust.com/v1/items" \
  -H "Authorization: Bearer sk_live_xxxxxxxxxxxxx" \
  -H "Content-Type: application/json"
```

### Security Best Practices

1. **Never expose API keys** in client-side code or public repositories
2. **Use environment variables** to store API keys
3. **Rotate API keys** regularly
4. **Use different keys** for development and production
5. **Monitor API usage** for suspicious activity

---

## API Endpoints

### Base Endpoints

#### Health Check
```
GET /health
```
Check API status and connectivity.

#### Version Information
```
GET /version
```
Get current API version information.

### Items/Products

#### List Items
```
GET /items
```
Retrieve a list of items/products.

**Query Parameters:**
- `page` - Page number (default: 1)
- `limit` - Items per page (default: 20, max: 100)
- `category` - Filter by category
- `brand` - Filter by brand
- `search` - Search term

**Example:**
```bash
curl -X GET "https://api.appclust.com/v1/items?page=1&limit=20" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

#### Get Item
```
GET /items/{item_id}
```
Retrieve a specific item by ID.

#### Create Item
```
POST /items
```
Create a new item/product.

**Request Body:**
```json
{
  "name": "Product Name",
  "description": "Product description",
  "category_id": "cat_123",
  "brand_id": "brand_456",
  "price": 99.99,
  "stock_quantity": 100,
  "code": "PROD-001"
}
```

#### Update Item
```
PUT /items/{item_id}
```
Update an existing item.

#### Delete Item
```
DELETE /items/{item_id}
```
Delete an item (soft delete).

### Invoices

#### List Invoices
```
GET /invoices
```
Retrieve a list of invoices.

#### Get Invoice
```
GET /invoices/{invoice_id}
```
Retrieve a specific invoice.

#### Create Invoice
```
POST /invoices
```
Create a new invoice.

**Request Body:**
```json
{
  "customer_id": "cust_123",
  "invoice_date": "2025-01-27",
  "due_date": "2025-02-27",
  "items": [
    {
      "item_id": "item_123",
      "quantity": 2,
      "price": 99.99
    }
  ],
  "notes": "Invoice notes"
}
```

#### Update Invoice
```
PUT /invoices/{invoice_id}
```
Update an existing invoice.

### Customers

#### List Customers
```
GET /customers
```
Retrieve a list of customers.

#### Get Customer
```
GET /customers/{customer_id}
```
Retrieve a specific customer.

#### Create Customer
```
POST /customers
```
Create a new customer.

#### Update Customer
```
PUT /customers/{customer_id}
```
Update an existing customer.

### Categories

#### List Categories
```
GET /categories
```
Retrieve all categories.

#### Create Category
```
POST /categories
```
Create a new category.

### Reports

#### Generate Report
```
POST /reports
```
Generate a custom report.

**Request Body:**
```json
{
  "report_type": "sales",
  "start_date": "2025-01-01",
  "end_date": "2025-01-31",
  "filters": {
    "category": "cat_123"
  }
}
```

> 📖 **Learn More:** [Customize Report Request Guide](https://help.appclust.com/article/customize_report_request)

---

## Request & Response Format

### Request Format

**Headers:**
```
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
Accept: application/json
```

**Body (for POST/PUT requests):**
```json
{
  "field1": "value1",
  "field2": "value2"
}
```

### Response Format

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "id": "item_123",
    "name": "Product Name",
    "created_at": "2025-01-27T10:00:00Z"
  },
  "message": "Item retrieved successfully"
}
```

**Error Response (400 Bad Request):**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": {
      "field": "name",
      "reason": "Name is required"
    }
  }
}
```

### Common HTTP Status Codes

- `200 OK` - Request successful
- `201 Created` - Resource created successfully
- `400 Bad Request` - Invalid request data
- `401 Unauthorized` - Authentication required
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Resource not found
- `429 Too Many Requests` - Rate limit exceeded
- `500 Internal Server Error` - Server error

---

## Error Handling

### Error Response Structure

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {}
  }
}
```

### Common Error Codes

- `AUTHENTICATION_ERROR` - Invalid or missing API key
- `VALIDATION_ERROR` - Invalid input data
- `NOT_FOUND` - Resource not found
- `RATE_LIMIT_EXCEEDED` - Too many requests
- `PERMISSION_DENIED` - Insufficient permissions
- `SERVER_ERROR` - Internal server error

### Error Handling Best Practices

1. **Always check response status** before processing data
2. **Handle errors gracefully** with user-friendly messages
3. **Log errors** for debugging
4. **Implement retry logic** for transient errors
5. **Respect rate limits** and implement backoff

---

## Webhooks

### Overview

Webhooks allow you to receive real-time notifications when events occur in your AppClust account.

### Supported Events

- `item.created` - New item created
- `item.updated` - Item updated
- `item.deleted` - Item deleted
- `invoice.created` - New invoice created
- `invoice.updated` - Invoice updated
- `invoice.paid` - Invoice marked as paid
- `customer.created` - New customer created
- `customer.updated` - Customer updated

### Setting Up Webhooks

1. Log in to your [AppClust Dashboard](https://dashboard.appclust.com)
2. Navigate to **Settings** → **Webhooks**
3. Add a new webhook endpoint
4. Select events to subscribe to
5. Configure webhook URL and secret

### Webhook Payload

```json
{
  "event": "item.created",
  "timestamp": "2025-01-27T10:00:00Z",
  "data": {
    "id": "item_123",
    "name": "Product Name",
    "created_at": "2025-01-27T10:00:00Z"
  }
}
```

### Webhook Security

- **Verify webhook signatures** to ensure authenticity
- **Use HTTPS** for webhook endpoints
- **Validate event data** before processing
- **Implement idempotency** to handle duplicate events

---

## SDKs & Libraries

### Official SDKs

AppClust provides official SDKs for popular programming languages:

**JavaScript/TypeScript:**
```bash
npm install @appclust/sdk
```

**Python:**
```bash
pip install appclust-sdk
```

**PHP:**
```bash
composer require appclust/sdk
```

### SDK Usage Example (JavaScript)

```javascript
const AppClust = require('@appclust/sdk');

const client = new AppClust({
  apiKey: 'YOUR_API_KEY'
});

// List items
const items = await client.items.list({
  page: 1,
  limit: 20
});

// Create item
const newItem = await client.items.create({
  name: 'New Product',
  price: 99.99,
  stock_quantity: 100
});
```

### Community Libraries

Check the [official documentation](https://sites.appclust.com/) for community-maintained libraries and integrations.

---

## Rate Limits

### Default Limits

- **Standard Plan:** 1,000 requests per hour
- **Professional Plan:** 5,000 requests per hour
- **Enterprise Plan:** 50,000 requests per hour

### Rate Limit Headers

Response headers include rate limit information:

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 950
X-RateLimit-Reset: 1643299200
```

### Handling Rate Limits

1. **Monitor rate limit headers** in responses
2. **Implement exponential backoff** when rate limited
3. **Cache responses** when possible
4. **Batch requests** to reduce API calls
5. **Upgrade plan** if limits are consistently exceeded

---

## Best Practices

### Performance

1. **Use pagination** for large datasets
2. **Cache responses** when appropriate
3. **Batch operations** when possible
4. **Use webhooks** instead of polling
5. **Optimize request frequency**

### Security

1. **Store API keys securely** (environment variables)
2. **Use HTTPS** for all requests
3. **Validate webhook signatures**
4. **Implement proper error handling**
5. **Monitor API usage** for anomalies

### Development

1. **Use separate API keys** for development and production
2. **Test with sandbox/test data** first
3. **Implement proper logging**
4. **Handle errors gracefully**
5. **Follow RESTful conventions**

### Integration

1. **Start with read operations** (GET requests)
2. **Test write operations** carefully
3. **Implement idempotency** for critical operations
4. **Use webhooks** for real-time updates
5. **Monitor API health** and status

---

## Examples

### Complete Integration Example (JavaScript)

```javascript
const AppClust = require('@appclust/sdk');

// Initialize client
const client = new AppClust({
  apiKey: process.env.APPCLUST_API_KEY
});

// Create a new product
async function createProduct() {
  try {
    const product = await client.items.create({
      name: 'New Product',
      description: 'Product description',
      price: 99.99,
      stock_quantity: 100,
      category_id: 'cat_123'
    });
    
    console.log('Product created:', product.id);
    return product;
  } catch (error) {
    console.error('Error creating product:', error.message);
    throw error;
  }
}

// Create an invoice
async function createInvoice(customerId, items) {
  try {
    const invoice = await client.invoices.create({
      customer_id: customerId,
      invoice_date: new Date().toISOString().split('T')[0],
      items: items.map(item => ({
        item_id: item.id,
        quantity: item.quantity,
        price: item.price
      }))
    });
    
    console.log('Invoice created:', invoice.id);
    return invoice;
  } catch (error) {
    console.error('Error creating invoice:', error.message);
    throw error;
  }
}
```

### Webhook Handler Example (Node.js)

```javascript
const express = require('express');
const crypto = require('crypto');

const app = express();
app.use(express.json());

app.post('/webhooks/appclust', (req, res) => {
  // Verify webhook signature
  const signature = req.headers['x-appclust-signature'];
  const payload = JSON.stringify(req.body);
  const secret = process.env.WEBHOOK_SECRET;
  
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(payload)
    .digest('hex');
  
  if (signature !== expectedSignature) {
    return res.status(401).send('Invalid signature');
  }
  
  // Process webhook event
  const { event, data } = req.body;
  
  switch (event) {
    case 'item.created':
      console.log('New item created:', data.id);
      // Handle item creation
      break;
    case 'invoice.paid':
      console.log('Invoice paid:', data.id);
      // Handle invoice payment
      break;
  }
  
  res.status(200).send('OK');
});
```

---

## Resources

### Official Documentation

- 🔗 **API Reference:** [sites.appclust.com](https://sites.appclust.com/)
- 📚 **Help Center:** [help.appclust.com](https://help.appclust.com)
- 🌐 **Website:** [appclust.com](https://www.appclust.com)

### Related Documentation

- 📖 **[Getting Started](Getting-Started)** - Begin your journey
- ⚙️ **[Features & Modules](Features-&-Modules)** - Feature overview
- 🔧 **[Troubleshooting](Troubleshooting)** - Solve API issues
- ❓ **[FAQ](FAQ)** - Common API questions

### Support

- 💬 **GitHub Discussions:** [Ask API Questions](https://github.com/Erratums/ims-support/discussions)
- 📧 **Email:** info@appclust.com
- 📞 **Phone:** +971 55 768 6294

### Code Examples

- Check the [official API documentation](https://sites.appclust.com/) for code examples
- Review SDK documentation for language-specific examples
- Explore GitHub Discussions for community examples

---

<div align="center">

**Ready to Integrate?** [Get Your API Key](https://dashboard.appclust.com) | [View Full API Docs](https://sites.appclust.com/)

**Need Help?** [Contact Support](https://github.com/Erratums/ims-support/discussions)

</div>

---

*Last Updated: January 2025*

