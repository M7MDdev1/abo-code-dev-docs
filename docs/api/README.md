# API Documentation

Welcome to the Abo Code API documentation. This section provides comprehensive information about all available APIs, endpoints, and integration guidelines.

## Quick Start

- **Base URL**: `https://api.abocode.com/v1`
- **Authentication**: Bearer Token
- **Content Type**: `application/json`
- **Rate Limits**: 1000 requests per hour per API key

## Authentication

All API requests require authentication using a Bearer token:

```bash
curl -H "Authorization: Bearer YOUR_API_TOKEN" \
     -H "Content-Type: application/json" \
     https://api.abocode.com/v1/endpoint
```

### Getting an API Token
1. Register for an account at [link]
2. Navigate to API Settings in your dashboard
3. Generate a new API token
4. Store the token securely

## API Endpoints

### User Management
- [Users API](./users.md) - User CRUD operations
- [Authentication API](./auth.md) - Login, logout, token management
- [Profiles API](./profiles.md) - User profile management

### Core Features
- [Projects API](./projects.md) - Project management
- [Tasks API](./tasks.md) - Task operations
- [Files API](./files.md) - File upload and management

### System APIs
- [Health Check API](./health.md) - System status and monitoring
- [Configuration API](./config.md) - Application configuration

## Response Format

All API responses follow a consistent format:

### Success Response
```json
{
  "success": true,
  "data": {
    // Response data here
  },
  "message": "Operation completed successfully",
  "timestamp": "2024-01-01T12:00:00Z"
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": "Additional error details"
  },
  "timestamp": "2024-01-01T12:00:00Z"
}
```

## HTTP Status Codes

| Code | Description |
|------|-------------|
| 200  | OK - Request successful |
| 201  | Created - Resource created successfully |
| 400  | Bad Request - Invalid request parameters |
| 401  | Unauthorized - Authentication required |
| 403  | Forbidden - Insufficient permissions |
| 404  | Not Found - Resource not found |
| 429  | Too Many Requests - Rate limit exceeded |
| 500  | Internal Server Error - Server error |

## Rate Limiting

API requests are rate limited to ensure fair usage:

- **Free Tier**: 100 requests per hour
- **Pro Tier**: 1,000 requests per hour
- **Enterprise Tier**: 10,000 requests per hour

Rate limit headers are included in all responses:
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1609459200
```

## Pagination

List endpoints support pagination using cursor-based pagination:

```bash
GET /api/users?limit=20&cursor=eyJpZCI6MTIzfQ==
```

Response includes pagination metadata:
```json
{
  "data": [...],
  "pagination": {
    "limit": 20,
    "has_more": true,
    "next_cursor": "eyJpZCI6MTQ0fQ=="
  }
}
```

## Filtering and Sorting

Many endpoints support filtering and sorting:

### Filtering
```bash
GET /api/users?status=active&role=admin
```

### Sorting
```bash
GET /api/users?sort=created_at&order=desc
```

## Webhooks

Subscribe to real-time events using webhooks:

### Supported Events
- `user.created`
- `user.updated`
- `project.created`
- `task.completed`

### Webhook Payload
```json
{
  "event": "user.created",
  "data": {
    // Event-specific data
  },
  "timestamp": "2024-01-01T12:00:00Z",
  "signature": "webhook_signature"
}
```

## SDKs and Libraries

Official SDKs are available for popular programming languages:

- [JavaScript/Node.js SDK](./sdks/javascript.md)
- [Python SDK](./sdks/python.md)
- [PHP SDK](./sdks/php.md)
- [Java SDK](./sdks/java.md)

## Code Examples

### JavaScript/Node.js
```javascript
const axios = require('axios');

const client = axios.create({
  baseURL: 'https://api.abocode.com/v1',
  headers: {
    'Authorization': 'Bearer YOUR_API_TOKEN',
    'Content-Type': 'application/json'
  }
});

// Get users
const users = await client.get('/users');
console.log(users.data);
```

### Python
```python
import requests

headers = {
    'Authorization': 'Bearer YOUR_API_TOKEN',
    'Content-Type': 'application/json'
}

# Get users
response = requests.get(
    'https://api.abocode.com/v1/users',
    headers=headers
)
users = response.json()
print(users)
```

### cURL
```bash
curl -X GET \
  'https://api.abocode.com/v1/users' \
  -H 'Authorization: Bearer YOUR_API_TOKEN' \
  -H 'Content-Type: application/json'
```

## Testing

### Postman Collection
Download our [Postman collection](./postman/abo-code-api.json) to quickly test API endpoints.

### Test Environment
Use our test environment for development:
- **Base URL**: `https://api-test.abocode.com/v1`
- **Test API Keys**: Available in developer dashboard

## Support

- **API Documentation Issues**: [GitHub Issues](link-to-issues)
- **Technical Support**: [Support Portal](link-to-support)
- **Community**: [Developer Forum](link-to-forum)

## Changelog

- **v1.2.0** (2024-01-15): Added webhook support
- **v1.1.0** (2024-01-01): Added pagination support
- **v1.0.0** (2023-12-01): Initial API release