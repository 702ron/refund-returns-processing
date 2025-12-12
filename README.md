# Refund Returns Processing System

![n8n](https://img.shields.io/badge/n8n-Automation-orange)
![Airtable](https://img.shields.io/badge/Airtable-Database-yellow)
![Stripe](https://img.shields.io/badge/Stripe-Payments-blue)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Message%20Queue-red)

[![Void on Bid Workflow](./screenshots/void-on-bid-workflow.png)](./screenshots/void-on-bid-workflow.png)

An automated refund and returns processing system that integrates Airtable inventory management with Stripe payment processing and external bid system void operations. The system uses RabbitMQ for reliable message queuing and handles multi-location inventory.

## What I Built

- **Airtable-Triggered Returns** - Returns initiated directly from Airtable interface trigger automated processing workflows
- **RabbitMQ Message Queue** - Reliable message queuing ensures no return requests are lost during high-volume processing
- **Automated Bid Void System** - Browserless automation to void items on external bid/auction platform
- **Stripe Refund Integration** - Automatic refund processing with charge lookup and partial refund support
- **Multi-Location Support** - Dynamic routing based on inventory location (multiple warehouses/stores)
- **Comprehensive Audit Logging** - All actions logged back to Airtable for full traceability

## Demo

### Main Workflow - Void on Bid Processing

Triggered by RabbitMQ messages, this workflow fetches the return record from Airtable, executes the void operation via browserless automation, and optionally triggers Stripe refunds:

[![Void on Bid Workflow](./screenshots/void-on-bid-workflow.png)](./screenshots/void-on-bid-workflow.png)

### Stripe Refund Sub-Workflow

Called by the main workflow when a refund is needed. Validates the charge hasn't already been refunded, looks up the Stripe charge ID, processes the refund, and updates all related records:

[![Stripe Refund Workflow](./screenshots/stripe-refund-workflow.png)](./screenshots/stripe-refund-workflow.png)

### RabbitMQ Queue Entry Point

Simple webhook-to-queue workflow that accepts return requests and publishes them to RabbitMQ for reliable processing:

[![RabbitMQ Queue Workflow](./screenshots/rabbitmq-queue-workflow.png)](./screenshots/rabbitmq-queue-workflow.png)

### Airtable Returns Interface

The returns management interface in Airtable where staff initiate and track return processing:

[![Airtable Returns View](./screenshots/airtable-returns-view.png)](./screenshots/airtable-returns-view.png)

## Architecture

```
                                    ┌─────────────────────────┐
                                    │     Stripe API          │
                                    │   (Process Refunds)     │
                                    └───────────┬─────────────┘
                                                │
┌──────────────┐    ┌──────────────┐    ┌───────┴───────┐    ┌─────────────────┐
│   Airtable   │───▶│   Webhook    │───▶│   RabbitMQ    │───▶│  Void on Bid    │
│  (Trigger)   │    │  (Receive)   │    │   (Queue)     │    │   Workflow      │
└──────────────┘    └──────────────┘    └───────────────┘    └────────┬────────┘
                                                                      │
                                                             ┌────────┴────────┐
                                                             │   Browserless   │
                                                             │  (Void on Bid)  │
                                                             └─────────────────┘
```

**Process Flow:**

1. **Airtable Script** triggers webhook when return is marked for processing
2. **Webhook** receives request with location, invoice number, lot number, and record ID
3. **RabbitMQ** queues the message for reliable processing
4. **Void on Bid Workflow** consumes from queue, fetches record details
5. **Browserless** automates the void operation on external bid platform
6. **Stripe Refund** (optional) processes payment refund if flagged
7. **Airtable Updates** log all results back to the returns record

## Return Types Supported

| Return Type | Description | Refund Processed |
|-------------|-------------|------------------|
| Return | Standard return with refund | Yes |
| Restock | Item returned, restocking fee applied | Partial |
| Missing Item | Item never received by customer | Yes |
| Return No Refund | Item returned, no refund issued | No |
| Over 14 Restock | Late return with restocking fee | Partial |
| Return Denied | Return request denied | No |

## Airtable Schema

The returns table tracks all return processing:

```
┌──────────────────────┬──────────────┬──────────────────────────────────────────┐
│ Column               │ Type         │ Description                              │
├──────────────────────┼──────────────┼──────────────────────────────────────────┤
│ Product              │ Text         │ Product name/description                 │
│ Lot Number           │ Number       │ Inventory lot identifier                 │
│ Invoice #            │ Text         │ Original sale invoice number             │
│ Full Name            │ Text         │ Customer name                            │
│ Date Sold            │ Date         │ Original sale date                       │
│ Current Status       │ Formula      │ Computed status from related records     │
│ Return Type          │ Select       │ Type of return being processed           │
│ Actual Condition     │ Select       │ Item condition (NEW/USED/PARTS ONLY)     │
│ Return Notes         │ Long Text    │ Staff notes about the return             │
│ Days Since Shipped   │ Number       │ Days between ship and return             │
│ Stripe Link          │ Link         │ Related Stripe transaction record        │
│ Stripe Charge ID     │ Formula      │ Stripe charge ID for refund processing   │
│ Refund ID            │ Text         │ Stripe refund ID after processing        │
│ Refund Amount        │ Currency     │ Amount to be refunded                    │
│ Date Refund Processed│ Date         │ When refund was completed                │
│ Voided On Bid        │ Text         │ Status of bid void operation             │
│ Process Refund       │ Checkbox     │ Flag to trigger refund processing        │
│ Cash Refund          │ Checkbox     │ Cash refund (no Stripe processing)       │
│ Log                  │ Long Text    │ Audit log of all processing steps        │
│ Error                │ Text         │ Error messages if processing failed      │
└──────────────────────┴──────────────┴──────────────────────────────────────────┘
```

## Repository Structure

```
refund-returns-processing/
├── README.md
├── screenshots/
│   ├── void-on-bid-workflow.png
│   ├── stripe-refund-workflow.png
│   ├── rabbitmq-queue-workflow.png
│   └── airtable-returns-view.png
└── workflows/
    ├── void-on-bid.json
    ├── stripe-refund.json
    └── rabbitmq-queue.json
```

## Tech Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| Orchestration | n8n | Workflow automation and API routing |
| Database | Airtable | Returns tracking and inventory management |
| Message Queue | RabbitMQ | Reliable async message processing |
| Payments | Stripe API | Refund processing and charge lookup |
| Automation | Browserless | Headless browser for bid system void |
| Multi-Location | Dynamic Routing | Location-based Airtable base selection |

## Key Features

### Idempotent Processing
- Checks for existing refund IDs before processing
- Prevents duplicate refunds
- Logs skipped operations with reason

### Error Handling
- Failed operations logged to Airtable Error field
- Comprehensive audit trail in Log field
- RabbitMQ ensures message persistence on failures

### Multi-Location Support
- Dynamic Airtable base/table selection based on location
- Supports multiple warehouse/store locations
- Consistent processing logic across locations

## Setup

1. **Import Workflows** - Import the JSON files from `/workflows` into your n8n instance
2. **Configure Credentials**:
   - Airtable API token
   - Stripe API key (secret key for refunds)
   - RabbitMQ connection
   - Browserless endpoint and auth
3. **Set Up Airtable**:
   - Create returns table with schema above
   - Create Stripe transactions table
   - Set up Airtable scripting/automation to trigger webhook
4. **Configure RabbitMQ**:
   - Create exchange `n8n_voidOnBid`
   - Set up durable queues for reliability
5. **Update Workflow Variables**:
   - Replace `YOUR_BASE_ID_*` placeholders with actual Airtable base IDs
   - Replace `YOUR_TABLE_ID_*` placeholders with actual table IDs
   - Update browserless endpoint URL

## Security Notes

- All API keys stored as n8n credentials (not in workflow JSON)
- Stripe secret key required for refund operations
- RabbitMQ should use TLS in production
- Webhook endpoints should be authenticated
- Airtable permissions scoped to necessary tables only

## License

MIT
