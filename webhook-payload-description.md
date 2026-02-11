# Webhook Request Payload Description

## Overview
A webhook is an HTTP callback mechanism that allows applications to send real-time data to other applications when specific events occur. The webhook request payload contains the data and metadata about the event being transmitted.

## Common Webhook Payload Structure

### Basic Components

```json
{
  "event": "string",
  "timestamp": "ISO 8601 datetime",
  "id": "unique_identifier",
  "data": {
    // Event-specific data
  },
  "metadata": {
    // Additional context
  }
}
```

## Key Payload Elements

### 1. Event Type
- **Field**: `event`, `event_type`, or `type`
- **Purpose**: Identifies what action or event triggered the webhook
- **Examples**: 
  - `user.created`
  - `payment.succeeded`
  - `order.updated`
  - `repository.push`

### 2. Timestamp
- **Field**: `timestamp`, `created_at`, or `occurred_at`
- **Purpose**: When the event occurred
- **Format**: Usually ISO 8601 (e.g., `2026-02-11T13:40:00Z`)

### 3. Event ID
- **Field**: `id`, `event_id`, or `webhook_id`
- **Purpose**: Unique identifier for the event/webhook delivery
- **Use Case**: Deduplication and idempotency

### 4. Data Payload
- **Field**: `data`, `payload`, or `body`
- **Purpose**: Contains the actual event data
- **Structure**: Varies by event type and service

### 5. Metadata
- **Field**: `metadata`, `context`, or `headers`
- **Purpose**: Additional information about the request
- **Common Fields**:
  - API version
  - Source application
  - User agent
  - Request ID

## Common Webhook Patterns

### Pattern 1: GitHub-Style Webhook
```json
{
  "action": "opened",
  "repository": {
    "id": 123456,
    "name": "example-repo",
    "full_name": "user/example-repo"
  },
  "sender": {
    "login": "username",
    "id": 789
  },
  "pull_request": {
    "id": 1,
    "title": "Add new feature",
    "state": "open"
  }
}
```

### Pattern 2: Stripe-Style Webhook
```json
{
  "id": "evt_1234567890",
  "object": "event",
  "api_version": "2023-10-16",
  "created": 1676123456,
  "type": "payment_intent.succeeded",
  "data": {
    "object": {
      "id": "pi_1234567890",
      "amount": 2000,
      "currency": "usd",
      "status": "succeeded"
    }
  }
}
```

### Pattern 3: Simple Event Notification
```json
{
  "event": "user.signup",
  "timestamp": "2026-02-11T13:40:00Z",
  "user": {
    "id": "usr_abc123",
    "email": "user@example.com",
    "name": "John Doe"
  }
}
```

## Security Considerations

### 1. Signature Verification
Most webhook providers include a signature header to verify authenticity:
- **Header**: `X-Webhook-Signature`, `X-Hub-Signature-256`
- **Purpose**: Verify the request came from the legitimate source
- **Method**: HMAC-SHA256 of the payload with a shared secret

### 2. Timestamp Validation
- Verify the timestamp is recent to prevent replay attacks
- Typical tolerance: 5 minutes

### 3. Idempotency
- Use the event ID to prevent processing duplicate events
- Store processed event IDs in a database

## HTTP Headers

Common headers included with webhook requests:

```
Content-Type: application/json
User-Agent: WebhookService/1.0
X-Webhook-Signature: sha256=abc123...
X-Event-Type: user.created
X-Request-ID: req_xyz789
X-Delivery-ID: del_456def
```

## Handling Webhook Payloads

### Best Practices

1. **Validate the signature** before processing
2. **Return 200 OK quickly** (within 5-10 seconds)
3. **Process asynchronously** using a queue
4. **Implement retry logic** for failed processing
5. **Log all webhook events** for debugging
6. **Handle duplicate events** gracefully

### Example Processing Flow

```
1. Receive webhook request
2. Verify signature
3. Validate timestamp
4. Check for duplicate (event ID)
5. Return 200 OK immediately
6. Queue event for processing
7. Process event asynchronously
8. Update status/send notifications
```

## Common Payload Fields Reference

| Field | Type | Description |
|-------|------|-------------|
| `event` / `type` | string | Event type identifier |
| `id` | string | Unique event identifier |
| `timestamp` / `created_at` | datetime | When event occurred |
| `data` / `payload` | object | Event-specific data |
| `action` | string | Specific action taken |
| `resource` | object | The resource affected |
| `actor` / `sender` | object | Who triggered the event |
| `metadata` | object | Additional context |
| `version` / `api_version` | string | API version used |

## Error Handling

### Webhook Delivery Failures
Services typically retry failed webhook deliveries:
- **Retry Schedule**: Exponential backoff (e.g., 1m, 5m, 15m, 1h, 6h)
- **Max Retries**: Usually 3-10 attempts
- **Failure Notification**: Email or dashboard alert

### Response Codes
- **200-299**: Success (webhook processed)
- **400-499**: Client error (won't retry)
- **500-599**: Server error (will retry)

## Testing Webhooks

### Tools
- **RequestBin**: Capture and inspect webhook payloads
- **ngrok**: Expose local server for webhook testing
- **Postman**: Simulate webhook requests
- **Webhook.site**: Online webhook testing service

### Local Testing
```bash
# Using ngrok to expose local server
ngrok http 3000

# Your webhook URL becomes:
https://abc123.ngrok.io/webhooks
```

## Documentation Template

When documenting your webhook payload, include:

1. **Event Name**: Clear identifier
2. **Trigger Condition**: When this webhook fires
3. **Payload Structure**: Complete JSON schema
4. **Field Descriptions**: What each field contains
5. **Example Payload**: Real-world example
6. **Security**: How to verify authenticity
7. **Retry Policy**: How failures are handled

## Additional Resources

- Always refer to the specific service's webhook documentation
- Implement proper error handling and logging
- Use webhook management tools for monitoring
- Consider implementing webhook signature verification libraries
- Test thoroughly in staging before production

---

**Note**: This is a general guide to webhook payloads. Specific implementations may vary by service provider. Always consult the official documentation for the webhook service you're integrating with.
