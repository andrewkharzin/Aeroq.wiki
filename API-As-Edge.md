# Air Cargo Management API Documentation

<img width="1536" height="1024" alt="ae9d9ca4-1079-4be2-9a0f-5aed2a671793" src="https://github.com/user-attachments/assets/e0d740ef-3443-4073-ae2e-c9a2977b0390" />


✈️ Air Cargo Management API
Version: 1.0
Base URL: https://your-project.supabase.co/functions/v1/api
Maintainer: Andrew_KHZz

🗂 Overview
This API provides complete air cargo management via Supabase Edge Functions:

📦 Booking management

📄 AWB (Air Waybill) handling

📍 Cargo tracking

👤 Participant management

🛠 User administration


## Base URL

```
https://your-project.supabase.co/functions/v1/api
```

## Authentication

All API endpoints require authentication. Include your Supabase JWT token in the Authorization header:

```
Authorization: Bearer <your-jwt-token>
```

## Rate Limiting

- **Rate Limit**: 300 requests per 60 seconds per API key
- **API Key Header**: `X-Api-Key: your-api-key`
- **Default**: Uses "public" if no API key provided

## Caching

GET requests support optional caching with the `cache=1` query parameter:

```
GET /v1/bookings?cache=1
```

## Idempotency

POST and PATCH requests support idempotency to prevent duplicate operations:

```
Idempotency-Key: unique-key-123
```

## Async Commands

For long-running operations, use the async command endpoints:

```
POST /v1/commands/bookings.create
```

Returns `202 Accepted` with a correlation ID for tracking.

---

## Core Resources

### Bookings

Manage air cargo bookings with full lifecycle support.

#### Endpoints

- `GET /v1/bookings` - List bookings
- `GET /v1/bookings/{id}` - Get booking details
- `POST /v1/bookings` - Create new booking
- `PATCH /v1/bookings/{id}` - Update booking
- `DELETE /v1/bookings/{id}` - Delete booking (admin only)

#### Booking Schema

```json
{
  "businessId": "bigint",
  "bookingType": "string",
  "consolidation": "boolean",
  "awb_ref": "string (format: ^\\d{3}-\\d{8}$)",
  "bookingStatus": "DRAFT | CONFIRMED | CANCELLED | COMPLETED",
  "airwaybillsIssuedOn": "date",
  "route": "bigint",
  "carrier": "integer",
  "specialHandling": "string",
  "agent": "integer",
  "shipper": "bigint",
  "consignee": "bigint",
  "origin": "string",
  "destination": "string",
  "package": "bigint",
  "shipmentMeasurements": "integer",
  "currency": "string",
  "shipperLoadedContainer": "boolean",
  "data_capture": "COMPLETE | INCOMPLETE",
  "commodity": "string (max 10 chars)",
  "reference": "string (max 50 chars)",
  "charge_code": "PREPAID | COLLECT",
  "nature_of_goods": "text",
  "remarks": "text",
  "delivery_remarks": "text",
  "delivery_call": "boolean",
  "over_size": "boolean",
  "must_fly": "boolean",
  "break_down": "boolean",
  "createdAt": "timestamp",
  "updated_at": "timestamp",
  "cargo_measurements_id": "bigint",
  "service_level": "PP | CC | CP | PC",
  "payment_method": "PP | CC | CP | PC",
  "declared_value_carriage": "numeric",
  "declared_value_customs": "numeric",
  "owner_id": "uuid",
  "created_by": "uuid",
  "bookingReferenceType": "AIR_WAYBILL | HOUSE_AIR_WAYBILL | MASTER_AIR_WAYBILL",
  "eawbDataId": "bigint",
  "isEAWB": "boolean",
  "eawbDocumentType": "EAW | EAP | ECC | ECP"
}
```

### Airlines

Manage airline information and configurations.

#### Endpoints

- `GET /v1/airlines` - List airlines
- `GET /v1/airlines/{id}` - Get airline details
- `POST /v1/airlines` - Create new airline
- `PATCH /v1/airlines/{id}` - Update airline
- `DELETE /v1/airlines/{id}` - Delete airline (admin only)

#### Airline Schema

```json
{
  "id": "integer",
  "iata_code": "string (2 chars)",
  "icao_code": "string (3 chars)",
  "name": "string (max 100 chars)",
  "is_active": "boolean",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "account_number": "string",
  "prefix": "string"
}
```

### Agents

Manage agent information and relationships.

#### Endpoints

- `GET /v1/agents` - List agents
- `GET /v1/agents/{id}` - Get agent details
- `POST /v1/agents` - Create new agent
- `PATCH /v1/agents/{id}` - Update agent
- `DELETE /v1/agents/{id}` - Delete agent (admin only)

#### Agent Schema

```json
{
  "id": "integer",
  "account_number": "string (max 30 chars)",
  "name": "string (max 100 chars)",
  "additional_name": "string (max 100 chars)",
  "short_name": "string (max 20 chars)",
  "type": "AGENT | SUB_AGENT | BRANCH | SALES_OFFICE",
  "hierarchy_type": "Local | Regional | Global",
  "branch_code": "string (3 chars)",
  "sales_area_code": "string (3 chars)",
  "status": "Active | Old Code | Black List | Out of Business | Inactive | No Invoice | Invoice | Cash | Debit Note | Shipper Inv | Tech Stores",
  "stockholder": "boolean",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

### Participants

Manage shippers, consignees, and other participants.

#### Endpoints

- `GET /v1/participant` - List participants
- `GET /v1/participant/{id}` - Get participant details
- `POST /v1/participant` - Create new participant
- `PATCH /v1/participant/{id}` - Update participant
- `DELETE /v1/participant/{id}` - Delete participant (admin only)

#### Participant Schema

```json
{
  "id": "bigint",
  "account_number": "string (max 30 chars)",
  "name": "text",
  "additional_name": "text",
  "short_name": "string (max 10 chars)",
  "status": "Active | Old Code | Black List | Out of Business | Inactive | No Invoice | Invoice | Cash | Debit Note | Shipper Inv | Tech Stores",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid",
  "type": "SHIPPER | CONSIGNEE | AGENT | CARRIER"
}
```

### Locations

Manage airport and location information.

#### Endpoints

- `GET /v1/location` - List locations
- `GET /v1/location/{id}` - Get location details
- `POST /v1/location` - Create new location
- `PATCH /v1/location/{id}` - Update location
- `DELETE /v1/location/{id}` - Delete location (admin only)

#### Location Schema

```json
{
  "id": "bigint",
  "iata_code": "string (format: ^[A-Z]{3}$)",
  "name": "text",
  "utc_offset": "string",
  "cntr_code": "string"
}
```

---

## AWB Management

### AWBs

Manage Air Waybill lifecycle and status.

#### Endpoints

- `GET /v1/awbs` - List AWBs
- `GET /v1/awbs/{id}` - Get AWB details
- `POST /v1/awbs` - Create new AWB
- `PATCH /v1/awbs/{id}` - Update AWB
- `DELETE /v1/awbs/{id}` - Delete AWB (admin only)

#### AWB Schema

```json
{
  "id": "integer",
  "awb_number": "string",
  "owner_agent_id": "integer",
  "stock_source": "HQ | Agent",
  "issued": "boolean",
  "issued_at": "timestamp",
  "used_for_booking_id": "integer",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "status": "available | issued | used | cancelled | voided",
  "awb_stock_id": "integer",
  "booking_id": "bigint"
}
```

### AWB Events

Track AWB lifecycle events.

#### Endpoints

- `GET /v1/awb_events` - List AWB events
- `GET /v1/awb_events/{id}` - Get event details
- `POST /v1/awb_events` - Create new event
- `PATCH /v1/awb_events/{id}` - Update event
- `DELETE /v1/awb_events/{id}` - Delete event (admin only)

#### AWB Event Schema

```json
{
  "id": "integer",
  "awb_id": "integer",
  "event_type": "assigned | issued | used | cancelled | voided | released",
  "actor_user_id": "uuid",
  "agent_id": "integer",
  "related_booking_id": "integer",
  "notes": "text",
  "created_at": "timestamp"
}
```

### AWB Stocks

Manage AWB stock allocations.

#### Endpoints

- `GET /v1/awb_stocks` - List AWB stocks
- `GET /v1/awb_stocks/{id}` - Get stock details
- `POST /v1/awb_stocks` - Create new stock
- `PATCH /v1/awb_stocks/{id}` - Update stock
- `DELETE /v1/awb_stocks/{id}` - Delete stock (admin only)

#### AWB Stock Schema

```json
{
  "id": "integer",
  "agent_id": "integer",
  "awb_prefix": "string",
  "range_start": "string",
  "range_end": "string",
  "stock_source": "HQ | Agent",
  "assigned_by": "uuid",
  "assigned_at": "timestamp",
  "notes": "text"
}
```

---

## Cargo Management

### Cargo Measurements

Manage cargo dimensions and weights.

#### Endpoints

- `GET /v1/cargo_measurements` - List cargo measurements
- `GET /v1/cargo_measurements/{id}` - Get measurement details
- `POST /v1/cargo_measurements` - Create new measurement
- `PATCH /v1/cargo_measurements/{id}` - Update measurement
- `DELETE /v1/cargo_measurements/{id}` - Delete measurement (admin only)

#### Cargo Measurement Schema

```json
{
  "id": "bigint",
  "booking_id": "bigint",
  "total_pieces": "integer",
  "total_weight_kg": "numeric",
  "total_volume_cbm": "numeric",
  "chargeable_weight_kg": "numeric",
  "volumetric_coefficient_id": "integer",
  "max_length_cm": "integer",
  "max_width_cm": "integer",
  "max_height_cm": "integer",
  "updated_at": "timestamp",
  "created_by": "uuid",
  "owner_id": "uuid",
  "status": "DRAFT | CONFIRMED | ARCHIVED",
  "notes": "text",
  "verified_at": "timestamp",
  "verified_by": "uuid"
}
```

### Cargo Pieces

Manage individual cargo pieces.

#### Endpoints

- `GET /v1/cargo_pieces` - List cargo pieces
- `GET /v1/cargo_pieces/{id}` - Get piece details
- `POST /v1/cargo_pieces` - Create new piece
- `PATCH /v1/cargo_pieces/{id}` - Update piece
- `DELETE /v1/cargo_pieces/{id}` - Delete piece (admin only)

#### Cargo Piece Schema

```json
{
  "id": "bigint",
  "booking_id": "bigint",
  "piece_number": "integer",
  "quantity": "integer",
  "weight_value": "numeric",
  "weight_unit": "KG | LB",
  "length_cm": "integer",
  "width_cm": "integer",
  "height_cm": "integer",
  "is_stackable": "boolean",
  "total_weight_kg": "numeric",
  "total_volume_cbm": "numeric",
  "created_by": "uuid",
  "nature_of_good": "string",
  "handling_instructions": "text"
}
```

### Cargo Types

Manage cargo type definitions.

#### Endpoints

- `GET /v1/cargo_types` - List cargo types
- `GET /v1/cargo_types/{id}` - Get type details
- `POST /v1/cargo_types` - Create new type
- `PATCH /v1/cargo_types/{id}` - Update type
- `DELETE /v1/cargo_types/{id}` - Delete type (admin only)

#### Cargo Type Schema

```json
{
  "id": "integer",
  "type_code": "string",
  "name": "string",
  "description": "text",
  "iata_code": "string",
  "required_documents": "string[]",
  "special_handling_required": "boolean",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "default_handling": "json"
}
```

---

## E-AWB Management

### Booking E-AWB Data

Manage electronic AWB data.

#### Endpoints

- `GET /v1/booking_eawb_data` - List E-AWB data
- `GET /v1/booking_eawb_data/{id}` - Get E-AWB details
- `POST /v1/booking_eawb_data` - Create new E-AWB data
- `PATCH /v1/booking_eawb_data/{id}` - Update E-AWB data
- `DELETE /v1/booking_eawb_data/{id}` - Delete E-AWB data (admin only)

#### E-AWB Data Schema

```json
{
  "id": "bigint",
  "bookingId": "bigint",
  "status": "CREATED | SENT | CONFIRMED | ERROR | CANCELLED",
  "reference": "string",
  "specialHandlingCode": "ECC | ECP | EAW | EAP",
  "dataSentAt": "timestamp",
  "confirmedAt": "timestamp",
  "lastError": "text",
  "ediMessageId": "bigint",
  "isConsolidation": "boolean",
  "hasDocuments": "boolean",
  "isSecuredCargo": "boolean",
  "fwbSentAt": "timestamp",
  "fmaReceivedAt": "timestamp",
  "fohReceivedAt": "timestamp",
  "rcsReceivedAt": "timestamp",
  "securityStatus": "PENDING | APPROVED | REJECTED",
  "securityDeclaration": "text",
  "awbNumber": "string",
  "updatedAt": "timestamp"
}
```

### Booking E-AWB Events

Track E-AWB lifecycle events.

#### Endpoints

- `GET /v1/booking_eawb_events` - List E-AWB events
- `GET /v1/booking_eawb_events/{id}` - Get event details
- `POST /v1/booking_eawb_events` - Create new event
- `PATCH /v1/booking_eawb_events/{id}` - Update event
- `DELETE /v1/booking_eawb_events/{id}` - Delete event (admin only)

#### E-AWB Event Schema

```json
{
  "id": "bigint",
  "bookingId": "bigint",
  "eventType": "CREATED | SENT | CONFIRMED | ERROR | CANCELLED | UPDATED",
  "eventTime": "timestamp",
  "messageId": "bigint",
  "userId": "uuid",
  "details": "json"
}
```

---

## Booking Segments

### Booking Segments

Manage booking segments and routing.

#### Endpoints

- `GET /v1/booking_segment` - List booking segments
- `GET /v1/booking_segment/{id}` - Get segment details
- `POST /v1/booking_segment` - Create new segment
- `PATCH /v1/booking_segment/{id}` - Update segment
- `DELETE /v1/booking_segment/{id}` - Delete segment (admin only)

#### Booking Segment Schema

```json
{
  "id": "bigint",
  "onload_location_code": "string",
  "offload_location_code": "string",
  "booking_closed_on": "timestamp",
  "allocation_code": "CA | HK | HL | HN | KK | LL | NA | NL | NN | SS | UN | UU | QU | KL | KC | LA | XX | OF | NS | CN",
  "active_allotment_business_id": "text",
  "pieces": "integer",
  "departure_offset_days": "integer",
  "arrival_offset_days": "integer",
  "transport_means_id": "bigint",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "booking_id": "bigint",
  "sequence": "integer",
  "status": "ACTIVE | CANCELLED | COMPLETED",
  "transport_type": "AIR | ROAD | RAIL | SEA",
  "transport_details": "json",
  "carrier_code": "string",
  "vehicle_number": "string"
}
```

### Booking Segment Flights

Manage flight information for segments.

#### Endpoints

- `GET /v1/booking_segment_flight` - List segment flights
- `GET /v1/booking_segment_flight/{id}` - Get flight details
- `POST /v1/booking_segment_flight` - Create new flight
- `PATCH /v1/booking_segment_flight/{id}` - Update flight
- `DELETE /v1/booking_segment_flight/{id}` - Delete flight (admin only)

#### Segment Flight Schema

```json
{
  "id": "bigint",
  "booking_segment_id": "bigint",
  "flight_number": "string",
  "aircraft_type": "string",
  "aircraft_registration": "string",
  "scheduled_departure": "timestamp",
  "scheduled_arrival": "timestamp",
  "actual_departure": "timestamp",
  "actual_arrival": "timestamp",
  "operating_carrier": "string",
  "marketing_carrier": "string",
  "api_provider": "string",
  "api_flight_id": "string",
  "api_last_sync": "timestamp",
  "api_raw_data": "json",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

---

## Special Handling

### Special Handling Codes

Manage special handling requirements.

#### Endpoints

- `GET /v1/special_handling_codes` - List handling codes
- `GET /v1/special_handling_codes/{code}` - Get code details
- `POST /v1/special_handling_codes` - Create new code
- `PATCH /v1/special_handling_codes/{code}` - Update code
- `DELETE /v1/special_handling_codes/{code}` - Delete code (admin only)

#### Special Handling Code Schema

```json
{
  "code": "string",
  "description": "string",
  "is_dangerous_goods": "boolean",
  "is_special_cargo": "boolean",
  "requires_ramp_attention": "boolean",
  "storage_days": "integer",
  "cargo_category": "string",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

### Special Handling Attributes

Manage special handling attributes.

#### Endpoints

- `GET /v1/special_handling_attributes` - List attributes
- `GET /v1/special_handling_attributes/{id}` - Get attribute details
- `POST /v1/special_handling_attributes` - Create new attribute
- `PATCH /v1/special_handling_attributes/{id}` - Update attribute
- `DELETE /v1/special_handling_attributes/{id}` - Delete attribute (admin only)

#### Special Handling Attribute Schema

```json
{
  "id": "integer",
  "code": "string",
  "name": "string",
  "description": "text",
  "created_at": "timestamp"
}
```

---

## User Management

### User Profiles

Manage user profile information.

#### Endpoints

- `GET /v1/user_profile` - List user profiles
- `GET /v1/user_profile/{id}` - Get profile details
- `POST /v1/user_profile` - Create new profile
- `PATCH /v1/user_profile/{id}` - Update profile
- `DELETE /v1/user_profile/{id}` - Delete profile (admin only)

#### User Profile Schema

```json
{
  "id": "uuid",
  "username": "text",
  "full_name": "text",
  "avatar_url": "text",
  "bio": "text",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "role_id": "uuid"
}
```

### Roles

Manage user roles and permissions.

#### Endpoints

- `GET /v1/roles` - List roles
- `GET /v1/roles/{id}` - Get role details
- `POST /v1/roles` - Create new role
- `PATCH /v1/roles/{id}` - Update role
- `DELETE /v1/roles/{id}` - Delete role (admin only)

#### Role Schema

```json
{
  "id": "uuid",
  "name": "text",
  "description": "text",
  "code": "string"
}
```

### Permissions

Manage system permissions.

#### Endpoints

- `GET /v1/permissions` - List permissions
- `GET /v1/permissions/{id}` - Get permission details
- `POST /v1/permissions` - Create new permission
- `PATCH /v1/permissions/{id}` - Update permission
- `DELETE /v1/permissions/{id}` - Delete permission (admin only)

#### Permission Schema

```json
{
  "id": "uuid",
  "name": "text",
  "description": "text"
}
```

---

## Reference Data

### Booking Types

Manage booking type definitions.

#### Endpoints

- `GET /v1/booking_types` - List booking types
- `GET /v1/booking_types/{code}` - Get type details
- `POST /v1/booking_types` - Create new type
- `PATCH /v1/booking_types/{code}` - Update type
- `DELETE /v1/booking_types/{code}` - Delete type (admin only)

#### Booking Type Schema

```json
{
  "code": "string",
  "name": "string",
  "description": "text",
  "is_active": "boolean",
  "requires_special_handling": "boolean",
  "priority_level": "integer (1-10)",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

### Currency

Manage currency information.

#### Endpoints

- `GET /v1/currency` - List currencies
- `GET /v1/currency/{id}` - Get currency details
- `POST /v1/currency` - Create new currency
- `PATCH /v1/currency/{id}` - Update currency
- `DELETE /v1/currency/{id}` - Delete currency (admin only)

#### Currency Schema

```json
{
  "id": "string",
  "code": "string (3 chars)",
  "name": "string (max 50 chars)",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

### Booking Density Indicators

Manage density indicators for cargo.

#### Endpoints

- `GET /v1/booking_density_indicators` - List density indicators
- `GET /v1/booking_density_indicators/{code}` - Get indicator details
- `POST /v1/booking_density_indicators` - Create new indicator
- `PATCH /v1/booking_density_indicators/{code}` - Update indicator
- `DELETE /v1/booking_density_indicators/{code}` - Delete indicator (admin only)

#### Density Indicator Schema

```json
{
  "code": "00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10",
  "description": "string",
  "weight_volume_ratio": "numeric",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

---

## Error Responses

### Standard Error Format

```json
{
  "error": "Error message",
  "status": 400,
  "requestId": "unique-request-id"
}
```

### Common HTTP Status Codes

- `200` - Success
- `201` - Created
- `202` - Accepted (async operations)
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `405` - Method Not Allowed
- `409` - Conflict (idempotency)
- `429` - Too Many Requests
- `500` - Internal Server Error

### Rate Limiting Response

```json
{
  "error": "Too Many Requests",
  "status": 429,
  "headers": {
    "Retry-After": "60"
  }
}
```

---

## Query Parameters

### Pagination

```
GET /v1/bookings?page=1&limit=20
```

### Filtering

```
GET /v1/bookings?status=CONFIRMED&carrier=123
```

### Sorting

```
GET /v1/bookings?sort=createdAt&order=desc
```

### Field Selection

```
GET /v1/bookings?fields=id,name,status
```

### Including Relations

```
GET /v1/bookings?include=airlines,participant
```

### Caching

```
GET /v1/bookings?cache=1
```

---

## Examples

### Create a New Booking

```bash
curl -X POST https://your-project.supabase.co/functions/v1/api/v1/bookings \
  -H "Authorization: Bearer your-jwt-token" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: booking-123" \
  -d '{
    "bookingType": "GENERAL",
    "consolidation": false,
    "bookingStatus": "DRAFT",
    "origin": "MOW",
    "destination": "NYC",
    "reference": "BK-2024-001",
    "shipper": 1,
    "consignee": 2,
    "agent": 1
  }'
```

### List Bookings with Caching

```bash
curl -X GET "https://your-project.supabase.co/functions/v1/api/v1/bookings?cache=1&limit=10&status=CONFIRMED" \
  -H "Authorization: Bearer your-jwt-token"
```

### Async Command for Complex Operations

```bash
curl -X POST https://your-project.supabase.co/functions/v1/api/v1/commands/bookings.create \
  -H "Authorization: Bearer your-jwt-token" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: async-booking-123" \
  -d '{
    "bookingData": {...},
    "cargoData": {...},
    "participantData": {...}
  }'
```

---

## Environment Variables

The following environment variables are required:

```bash
# Supabase
SUPABASE_URL=your-supabase-url
SUPABASE_ANON_KEY=your-supabase-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# Redis (Upstash)
UPSTASH_REDIS_REST_URL=your-redis-url
UPSTASH_REDIS_REST_TOKEN=your-redis-token

# QStash
QSTASH_TOKEN=your-qstash-token
COMMAND_HANDLER_URL=your-worker-endpoint
```

---

## Support

For API support and questions, please contact the development team or refer to the internal documentation.
