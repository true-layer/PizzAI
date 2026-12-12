# PizzAI

### Autonomous AI Agent Payments

<p align="center">
  <strong>An AI agent that orders, purchases, and pays autonomously using authorized bank payments.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AI-Agentic%20Commerce-7057FF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Payments-Open%20Banking-00BFA6?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Architecture-Autonomous%20Payments-0078D4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Spending-Customer%20Controlled-111111?style=for-the-badge" />
</p>

---

## Overview

**PizzAI** is an autonomous AI payment agent designed to make real-world purchases directly from a customer's linked bank account.

Powered by AI agent technology and open banking payment infrastructure, PizzAI can discover products, build orders, calculate totals, and execute payments within customer-defined financial permissions.

Rather than requiring customers to manually enter credit card details at checkout, PizzAI uses authorized bank payment infrastructure to complete purchases on their behalf.

Customers remain in control through spending limits, merchant restrictions, payment permissions, and revocable authorization.

PizzAI represents a new generation of AI agents capable of moving beyond recommendations and actually completing transactions.

## Core Concept

Traditional online shopping requires a human to complete the payment process.

PizzAI introduces a different model:

**The customer gives the agent permission. The agent makes the purchase. The bank enforces the financial boundaries.**

This allows AI agents to become autonomous purchasing assistants while maintaining customer control over their money.

## Architecture

```text
             CUSTOMER
                 |
                 v
       PAYMENT PERMISSIONS
                 |
                 v
            PizzAI AGENT
                 |
       +---------+---------+
       |                   |
       v                   v
  PRODUCT DISCOVERY   ORDER MANAGEMENT
       |                   |
       +---------+---------+
                 |
                 v
         PAYMENT ENGINE
                 |
                 v
       OPEN BANKING API
                 |
                 v
            CUSTOMER BANK
                 |
                 v
          PAYMENT EXECUTED
                 |
                 v
        MERCHANT CONFIRMATION
```

## Core Components

### 1. Autonomous Purchasing Engine

PizzAI interacts with merchants and completes purchasing workflows.

Capabilities include:

- Product and service discovery.
- Merchant and product selection.
- Shopping cart construction.
- Order quantity and pricing validation.
- Checkout automation.
- Payment initiation.
- Transaction confirmation.

### 2. Open Banking Payment Layer

PizzAI connects authorized AI purchasing workflows to bank-account payment infrastructure.

The architecture is designed around open banking payment capabilities, including Variable Recurring Payments (VRPs) where supported by the relevant bank and payment provider.

Unlike conventional card-based checkout, payments can be initiated directly from the customer's linked bank account.

### 3. Spending Authorization Engine

Every PizzAI agent operates within customer-defined financial boundaries.

| Parameter | Function |
|---|---|
| Maximum transaction | Limits the amount of an individual purchase |
| Spending allowance | Defines an overall spending budget |
| Merchant restrictions | Limits purchases to approved merchants |
| Payment authorization | Defines the scope of permitted transactions |
| Authorization expiry | Determines when permissions expire |
| Revocation | Allows customers to withdraw payment permissions |

The payment engine validates every transaction against applicable authorization rules before initiating payment.

### 4. Agent Identity & Permissions

PizzAI separates purchasing decisions from financial authority.

The agent can identify products, prepare orders, and calculate totals, but it cannot exceed the payment permissions granted by the customer.

Payment permissions are associated with an authorized agent identity and the applicable payment mandate.

### 5. Transaction Monitoring

Every transaction can be recorded with structured information, including:

- Agent identity.
- Merchant identity.
- Transaction amount.
- Authorization reference.
- Payment status.
- Timestamp.
- Customer spending allowance.
- Transaction outcome.

This provides a transparent record of autonomous purchasing activity.

---

## Variable Recurring Payments (VRPs)

Variable Recurring Payments are an important component of agentic commerce.

VRPs allow authorized payment providers to initiate payments directly from a customer's bank account within an agreed mandate.

Unlike conventional recurring subscriptions with fixed amounts, VRPs can support payments of varying amounts within predefined permissions.

For AI agents, this creates an important capability: PizzAI can complete purchases without requiring the customer to manually authorize every individual payment, provided transactions remain within the applicable mandate.

PizzAI is designed to support this model through compatible open banking providers and banking APIs.

## Security Architecture

Autonomous payments require strict separation between AI decision-making and financial authorization.

PizzAI is designed around the following principles:

**Customer-controlled permissions**
- Customers define the financial authority granted to PizzAI.
- Spending boundaries are established independently of the AI model.
- Permissions can be revoked.

**Transaction-level validation**
- Transactions are checked against applicable limits.
- Unauthorized merchants and payment requests can be rejected.
- Requests exceeding available permissions are blocked.

**Payment isolation**
- PizzAI does not need direct access to bank credentials.
- Payment execution is handled through authorized payment infrastructure.
- Sensitive banking authentication remains within the bank or regulated provider's environment.

**Auditability**
- Transactions generate structured records.
- Payment decisions can be traced to the relevant authorization.
- Customers can review autonomous spending activity.

## Example: Autonomous Pizza Purchase

A customer instructs PizzAI:

> Order a large pizza for delivery. Keep the total below £30.

PizzAI executes the following workflow:

1. Identifies the requested merchant.
2. Builds the customer's order.
3. Calculates the final purchase amount.
4. Checks the £30 spending limit.
5. Initiates payment through the authorized open banking provider.
6. The customer's bank processes the payment.
7. The merchant receives payment confirmation.
8. PizzAI reports the completed purchase.

If the final order exceeds the authorized amount, the payment request is rejected or returned for customer approval.

The customer does not need to share their card number or manually complete the payment process.

## Technology Stack

| Layer | Technology |
|---|---|
| AI orchestration | Claude, GPT and compatible AI models |
| Payment infrastructure | Open Banking APIs |
| Bank connectivity | Authorized payment providers |
| Payment authorization | VRP-compatible mandates |
| Transaction validation | Spending policy engine |
| Merchant integration | Retailer APIs and checkout interfaces |
| Audit infrastructure | Transaction event records |
| Security | Permission-based authorization |

Specific integrations depend on provider availability, regulatory requirements, and supported banking infrastructure.

## Integration Model

PizzAI operates as an AI purchasing and payment orchestration layer between customers, merchants, payment providers, and banks.

```text
CUSTOMER
   |
   | Purchase Instruction
   v
PizzAI AGENT
   |
   | Order Construction
   v
PizzAI PAYMENT ENGINE
   |
   | Authorization Validation
   v
PAYMENT PROVIDER
   |
   | Open Banking / VRP
   v
CUSTOMER BANK
   |
   | Payment Execution
   v
MERCHANT
   |
   | Order Confirmation
   v
PizzAI AGENT
```

The AI model determines what the customer wants to purchase. PizzAI's payment architecture governs whether the purchase is financially authorized.

## Industry Applications

PizzAI's architecture demonstrates the broader potential of agentic commerce.

Potential applications include:

- **Food & Delivery:** AI agents ordering meals and groceries.
- **E-commerce:** Autonomous product discovery and checkout.
- **Travel:** Flight, hotel, and transportation bookings.
- **Subscriptions:** Managing authorized recurring payments.
- **Business Procurement:** Purchasing approved operational supplies.
- **Digital Services:** Automated purchasing of software and online services.
- **Personal Shopping:** Managing customer-defined shopping budgets.

## The Shift Toward Agentic Commerce

AI agents are evolving beyond information retrieval and task automation.

The next stage is economic participation.

An AI agent that can browse the internet, compare products, make purchasing decisions, and execute payments represents a fundamental change in how consumers interact with businesses.

Open banking provides a potential foundation for this transition by allowing customers to authorize payments without exposing card credentials to autonomous software.

PizzAI is built around this emerging model: **AI agents that can act economically, with financial authority controlled by the customer.**

## Compliance & Regulatory Considerations

Payment execution is subject to applicable banking, payment services, consumer protection, and data protection requirements.

PizzAI distinguishes between AI decision-making and regulated payment execution. Payment initiation and account connectivity must be provided by appropriately authorized entities, and the availability of VRP functionality depends on the relevant jurisdiction and provider.

The architecture does not assume that an AI agent can bypass banking authorization, payment-provider requirements, or applicable financial regulations.

## Disclaimer

PizzAI is an independent project and is not affiliated with, endorsed by, or operated by Anthropic, Claude, TrueLayer, Lloyds Banking Group, Papa Johns, or the Financial Conduct Authority.

The Papa Johns payment trial is an example of emerging agentic payment technology, not a PizzAI deployment. The architecture and capabilities described in this repository should not be interpreted as evidence of a live commercial integration unless separately demonstrated.

---

<p align="center">
  <strong>PizzAI</strong><br>
  Autonomous Intelligence. Authorized Payments.
</p>
