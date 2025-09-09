# ERPNext to Raven Chat Integration with Custom LLM

## 1. Introduction
This document outlines a technical approach to establish a one-way data synchronization and communication system between an ERPNext instance and a custom LLM (Large Language Model) integrated with Raven Chat. The primary mechanism for this integration will be ERPNext Webhooks, which allow for real-time data pushes to an external API endpoint.

The architecture ensures that a user action in ERPNext (e.g., a new Sales Order is created) automatically triggers a message in a designated Raven Chat channel, where your LLM can process the information and provide a response.

## 2. System Architecture & Flow Diagram
The integration relies on a robust, event-driven flow. Here is the visual representation of the process:

```mermaid
graph TD
    A[ERPNext Instance] -->|1. Event/Action Triggered| B(ERPNext Hook/Server Script)
    B -->|2. Authenticate via OAuth/API Key| C[Raven API Server]
    C -->|3. Send Data/Event| D[Raven Chat - Channel or AI Agent]
    D -->|4. Forward Context| E[LLM/AI Agent]
    E -->|5. Generate Response / Function Call| F[Response/Action]
    F -->|6. Optional Write-back| A[ERPNext Instance]
```

### Flow Description:
1. **User Action in ERPNext**: An event occurs on a specific DocType (e.g., Sales Order).
2. **ERPNext Webhook Trigger**: The configured Webhook automatically detects the on_submit event for the Sales Order.
3. **Webhook HTTP POST Request**: The ERPNext server sends a secure HTTP POST request to the Raven Chat API Gateway. The request payload contains the relevant data in a JSON format.
4. **API Gateway Authentication**: The Raven Chat API Gateway authenticates the request using a pre-shared secret or API key.
5. **Data Processing & LLM Integration**: The API Gateway receives the data and passes it to your custom LLM. The LLM processes the information (e.g., generates a summary or a recommended action) based on its training and the provided context.
6. **LLM Response Generation**: The LLM generates a response or a formatted message.
7. **Raven Chat Message Delivery**: The API Gateway uses the Raven Chat API to post the LLM-generated message to the specified channel (e.g., a #sales-updates channel).
8. **Message Visibility**: The message appears in the Raven Chat channel, accessible to the relevant team members.

### 2.1. ERPNext Integration with Custom LLM
This integration is driven by events within ERPNext, leveraging server scripts and webhooks to connect with your custom LLM and Raven Chat. The core authentication process for this one-way data flow is handled by the API Key and Secret, ensuring that data is only sent to trusted endpoints.

- **Event Triggering**: An event in the ERPNext instance (e.g., the creation of a new document like a Sales Order) serves as the initial trigger. This event can be captured by a Webhook or a custom Server Script within ERPNext.
- **Authentication**: The ERPNext system authenticates its request to the Raven API Server. This is achieved by using the API Key and Secret generated in ERPNext. These credentials act as an access token, verifying the origin of the request and ensuring it's from a legitimate ERPNext instance.
- **Data Transmission**: Once authenticated, the ERPNext system securely sends the relevant document data to the Raven API Server. This data is the context that your LLM will need to perform its task.
- **Context Forwarding**: The Raven API Server then forwards this context to your custom LLM or AI agent. The LLM processes the information and, based on its programming, decides on the appropriate response or action.
- **Response Generation**: The LLM generates a response (e.g., a summary, a query response, or a recommendation) or triggers a function call to perform an action.
- **Optional Write-back**: The response can optionally trigger a write-back action to the ERPNext instance. This could be anything from updating a field in the original document to creating a new linked document, thus completing the automation loop. This step would also require API key authentication, but this time, the Raven Chat system would be the client.

## 3. Authentication Options

### ✔️ Option A: OAuth2 (Best for multi-user)
- Each ERPNext user connects their account to Raven
- OAuth tokens allow Raven to **act with the user's permissions**
- **Example**: If user A cannot view `Purchase Orders`, the AI agent won't either
- **Use Case**: Interactive AI agents that respond to user queries with proper permission scoping
- **Benefits**: 
  - Fine-grained permission control
  - User-specific context and access
  - Audit trail per user
- **Implementation**: Requires OAuth2 flow setup in both ERPNext and Raven

### ✔️ Option B: API Key (Simpler, system-level bot)
- Good for **background automations** (e.g., when any `Sales Invoice` is submitted)
- System-wide permissions based on the API key owner
- **Use Case**: Automated notifications, document processing, system-wide monitoring
- **Benefits**:
  - Simpler to implement and maintain
  - Consistent system-level permissions
  - No user interaction required
- **Considerations**: Requires careful permission management for the API key owner

## 4. Data Flow Methods

### 📡 Data Flow: ERPNext → Raven

### 🛠️ Method 1: Document Alerts
- **Pros**: No-code setup, built-in ERPNext feature
- **Cons**: Limited customization, basic templating only
- **Example**: When a `Sales Invoice` is submitted, Raven sends a templated message into a channel
- **Setup**:
  1. Navigate to Setup → Email → Document Alert
  2. Configure trigger conditions
  3. Set Raven webhook URL as email recipient
  4. Use basic field placeholders in message template

### 🛠️ Method 2: Custom Server Script (Recommended)
- Full control over payloads, custom events, and AI triggers
- Advanced data processing and conditional logic
- Custom formatting and multiple destination support

**Example ERPNext Server Script Hook**:

```python
def on_submit(doc, method):
    import requests
    import json
    
    # Custom logic for different document types
    if doc.doctype == "Sales Order":
        payload = {
            "event_type": "sales_order_submitted",
            "document": {
                "name": doc.name,
                "customer": doc.customer_name,
                "total": doc.grand_total,
                "items_count": len(doc.items),
                "priority": "high" if doc.grand_total > 10000 else "normal"
            },
            "user": doc.owner,
            "timestamp": doc.creation
        }
        
        # Send to Raven Chat API
        headers = {
            "Authorization": "Bearer YOUR_API_TOKEN",
            "Content-Type": "application/json"
        }
        
        try:
            response = requests.post(
                "https://your-raven-instance.com/api/webhooks/erpnext",
                json=payload,
                headers=headers
            )
            
            if response.status_code == 200:
                frappe.logger().info(f"Successfully sent {doc.doctype} {doc.name} to Raven")
            else:
                frappe.logger().error(f"Failed to send to Raven: {response.text}")
                
        except Exception as e:
            frappe.logger().error(f"Error sending to Raven: {str(e)}")
```

### 🛠️ Method 3: Webhooks (Original Approach)
- Event-driven HTTP POST requests
- Built-in signature verification
- JSON payload customization with Jinja templates

## 5. Implementation Steps

### Step 5.1: Choose Authentication Method

#### For OAuth2 Implementation:
1. **ERPNext OAuth App Setup**:
   - Navigate to Settings → OAuth Client
   - Create new OAuth application
   - Configure redirect URIs for Raven
   - Note Client ID and Client Secret

2. **Raven OAuth Integration**:
   - Implement OAuth2 authorization code flow
   - Store and refresh tokens securely
   - Map ERPNext users to Raven users

#### For API Key Implementation:
1. **Generate API Credentials**:
   - Navigate to User Settings → API Access
   - Generate API Key and Secret for a system user
   - Assign appropriate roles and permissions

### Step 5.2: Configure Data Flow Method

#### Method 1: Document Alerts Setup
1. Navigate to Setup → Email → Document Alert → New
2. Configure:
   - **Document Type**: Select target DocType (e.g., Sales Order)
   - **Event**: Choose trigger event (Submit, Save, Cancel)
   - **Condition**: Add custom conditions if needed
   - **Recipients**: Add Raven webhook URL as email
   - **Message**: Use field placeholders like `{{ doc.name }}`

#### Method 2: Custom Server Script Setup
1. Navigate to Setup → Customizations → Server Script → New
2. Configure:
   - **Script Type**: DocType Event
   - **Document Type**: Select target DocType
   - **Event**: Choose trigger (Before Save, After Submit, etc.)
   - **Script**: Add custom Python code (see example above)

#### Method 3: Webhook Setup (Detailed)
1. **Create New Webhook**:
   - Navigate to Integrations → Webhook → New Webhook
   - **DocType**: Select the DocType to monitor
   - **Doc Event**: Choose trigger event (on_submit, on_update, etc.)
   - **Request URL**: Your Raven Chat API Gateway endpoint
   - **Request Method**: POST
   - **Request Structure**: JSON

2. **Webhook Configuration**:
   ```json
   {
     "event_type": "{{ event }}",
     "doctype": "{{ doc.doctype }}",
     "document": {
       "name": "{{ doc.name }}",
       "owner": "{{ doc.owner }}",
       "creation": "{{ doc.creation }}",
       "modified": "{{ doc.modified }}"
     },
     "custom_data": {
       {% if doc.doctype == "Sales Order" %}
       "customer_name": "{{ doc.customer_name }}",
       "grand_total": "{{ doc.grand_total }}",
       "items": {{ doc.items | tojson }}
       {% elif doc.doctype == "Purchase Order" %}
       "supplier": "{{ doc.supplier }}",
       "total": "{{ doc.total }}"
       {% endif %}
     }
   }
   ```

### Step 5.3: Raven Chat API Gateway & LLM Integration
1. **Set up API Endpoint**: Create web service to receive webhooks
2. **Implement Authentication**: Verify webhook signatures or OAuth tokens
3. **LLM Integration**: Process data and generate AI responses
4. **Raven Chat API**: Send formatted messages to appropriate channels

## 6. Security Best Practices

### ✅ Authentication Security
- **Use OAuth** for multi-user flows with proper scope limitations
- **Restrict API keys** to trusted IP addresses
- **Rotate credentials** regularly
- **Use service accounts** with minimal required permissions

### ✅ Communication Security
- **Always use HTTPS** for all API communications
- **Implement webhook signature verification**
- **Validate all incoming payloads**
- **Use rate limiting** to prevent abuse

### ✅ AI Agent Security
- **Limit AI agent scope** (don't expose unnecessary ERPNext APIs)
- **Implement permission checks** before data access
- **Log all AI interactions** for audit purposes
- **Sanitize user inputs** to prevent injection attacks

### ✅ Data Protection
- **Encrypt sensitive data** at rest and in transit
- **Implement data retention policies**
- **Use secure credential storage** (environment variables, key vaults)
- **Regular security audits** of integration points

## 7. Advanced Features

### Multi-Channel Routing
Configure different DocTypes to route to specific Raven channels:
- Sales Orders → #sales-team
- Purchase Orders → #procurement
- Support Tickets → #customer-support

### Conditional AI Processing
Implement business logic for when to trigger AI responses:
- High-value transactions (> $10,000)
- Priority customers
- Specific product categories
- Time-sensitive events

### Bidirectional Communication
Enable Raven to write back to ERPNext:
- Update document status
- Create follow-up tasks
- Generate reports
- Trigger workflows

## 8. Monitoring and Maintenance

### Logging Strategy
- **ERPNext Side**: Log all outgoing webhook attempts
- **API Gateway**: Log all incoming requests and AI interactions
- **Raven Side**: Log all message deliveries and user interactions

### Error Handling
- **Retry Logic**: Implement exponential backoff for failed requests
- **Fallback Mechanisms**: Alternative notification channels
- **Alert Systems**: Monitor integration health and performance

### Performance Optimization
- **Async Processing**: Use background jobs for heavy AI operations
- **Caching**: Cache frequently accessed ERPNext data
- **Rate Limiting**: Prevent system overload during high-activity periods



### Github Repo link
- **Raven**: https://github.com/The-Commit-Company/raven
- **Raven official Page** : https://www.ravenchat.ai/
- 
