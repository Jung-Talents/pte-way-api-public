# Feature: E-Commerce & Payments

## Overview

Handles the purchasing flow for token packages, mock test access, deals/bundles, and subscriptions. Integrates with Stripe and PayPal for payment processing. Includes a shopping cart, promo code system, coupon system, and purchase history.

---

## Feature Requirements

### FR-3.1: Shopping Cart

- Users can add token packages and mock test packages to their cart.
- Users can view all items currently in their cart.
- Users can remove individual items from their cart.
- Cart item count is accessible from the user dashboard.
- Users can apply promo codes to their cart for discounts.

### FR-3.2: Token Packages (Shop)

- The shop displays available token packages with pricing.
- Token packages have different tiers: Trial, Standard, and VIP.
- Trial tokens have limited validity periods.
- VIP tokens provide unlimited access during their validity window.
- Each package specifies the number of credits and duration.
- Users can view detailed package information before purchasing.

### FR-3.3: Mock Test Packages

- Separate packages specifically for mock test access.
- Mock test packages grant access to a set number of mock tests.
- Packages can be purchased individually or as part of bundles.

### FR-3.4: Deals & Bundles

- Combo packages that combine tokens and test access at discounted prices.
- The deals page shows all available bundle offers.
- Each deal specifies included items and the saving versus individual purchase prices.

### FR-3.5: Promo Code System

- Users can enter promo codes for discounts on:
  - Practice token packages
  - Mock test packages
  - Cart checkout
- Promo codes have usage limits (per user and total).
- Promo codes can be time-limited with start and end dates.
- Invalid, expired, or fully-used codes return clear error messages.

### FR-3.6: Coupon System

- Student-specific coupons can be applied to purchases.
- Coupons track usage count per student.
- Coupons have maximum total usage limits.
- System validates coupon eligibility before applying a discount.

### FR-3.7: Stripe Payments

- Users can pay via credit/debit card through Stripe.
- Supports buy-now (single item) and cart checkout flows.
- Handles payment for tokens, mock tests, and deals.
- Payment confirmation triggers order fulfilment (tokens credited, tests unlocked).
- Payment failures return clear error messages without charging the user.
- **Implementation note:** Uses the `Stripe.net` NuGet package (`Stripe.ChargeService`, `Stripe.PaymentIntentService`). `StripeConfiguration.ApiKey` is set from `appsettings.json` (secret injected via environment variable in staging/production).

### FR-3.8: PayPal Payments

- Users can pay via PayPal as an alternative payment method.
- PayPal integration supports:
  - Practice token purchases
  - Mock test package purchases
  - Deal checkout
  - Cart checkout
- System generates PayPal access tokens for API calls.
- Order creation and confirmation flow with success and cancel redirect URLs.
- Order details can be retrieved by PayPal order ID.
- **Implementation note:** PayPal REST v2 API is called via a named `IHttpClientFactory` client (`"PayPal"`). Base URL is configured in `appsettings.json`:
  - Development/Staging: `https://api-m.sandbox.paypal.com`
  - Production: `https://api-m.paypal.com`
  - `PayPal:ClientId` and `PayPal:ClientSecret` are injected as environment variables.

### FR-3.9: Purchase History & Management

- Users can view their full purchase history.
- Purchase records include:
  - Purchased bundles and their contents
  - VIP token purchases with expiry dates
  - Active token packages with remaining credits
  - List of accessible mock tests
- Users can see which tests they have unlocked and unlock additional tests with credits.

### FR-3.10: Subscription Plans

- Subscription-based access plans for the platform.
- Plan details include pricing, duration, and included features.
- Plans can be purchased via PayPal or Stripe.

---

## User Stories

### Shopping Cart

> **US-3.1**: As a student, I want to add token packages to my cart so that I can purchase multiple items at once.
>
> **Acceptance Criteria:**
> - I can browse available packages and click "Add to Cart"
> - The cart icon shows the current number of items
> - I can view all items in my cart before checkout
> - I can remove items I no longer want

> **US-3.2**: As a student, I want to apply a promo code to my cart so that I can get a discount on my purchase.
>
> **Acceptance Criteria:**
> - I can enter a promo code at checkout
> - Valid codes show the discount amount applied
> - Invalid or expired codes show a clear error message
> - The discounted total is displayed before payment

### Purchasing

> **US-3.3**: As a student, I want to browse token packages so that I can choose the right plan for my study needs.
>
> **Acceptance Criteria:**
> - I can see all available packages with pricing
> - Each package shows credits, duration, and tier (Trial / Standard / VIP)
> - I can view detailed information for any package before purchasing

> **US-3.4**: As a student, I want to purchase a token package with my credit card (Stripe) so that I can immediately access practice tests.
>
> **Acceptance Criteria:**
> - I can enter my card details securely through Stripe
> - Payment is processed and confirmed
> - On success, tokens are credited to my account immediately
> - I receive a confirmation of my purchase
> - On failure, I see an error and my account is not charged

> **US-3.5**: As a student, I want to pay with PayPal so that I can use my preferred payment method.
>
> **Acceptance Criteria:**
> - I can select PayPal at checkout
> - I am redirected to PayPal to authorise the payment
> - On success, I return to the platform with tokens credited
> - On cancellation, I return to the platform without being charged

> **US-3.6**: As a student, I want to purchase a deal/bundle so that I can save money on combined packages.
>
> **Acceptance Criteria:**
> - I can see available deals with included items and pricing
> - I can see how much I save compared to individual purchases
> - I can purchase a deal via Stripe or PayPal
> - All included items are unlocked and credited upon successful payment

### Purchase History

> **US-3.7**: As a student, I want to view my purchase history so that I can track what I have bought and what is still active.
>
> **Acceptance Criteria:**
> - I can see a list of all my purchases
> - Each entry shows the package name, purchase date, and status
> - Active packages show remaining credits or expiry dates
> - VIP purchases show their validity period

> **US-3.8**: As a student, I want to see which mock tests I can access so that I know what is available to me.
>
> **Acceptance Criteria:**
> - I can see a list of all my unlocked mock tests
> - Locked tests show their unlock credit cost
> - I can unlock additional tests using my available credits

---

## API Endpoints

### Cart

| Method | Endpoint                  | Auth | Description                  |
| ------ | ------------------------- | ---- | ---------------------------- |
| POST   | `/cart/add`               | Yes  | Add item to cart             |
| POST   | `/cart/get`               | Yes  | List cart items              |
| DELETE | `/cart/remove`            | Yes  | Remove item from cart        |
| POST   | `/cart/check-promo`       | Yes  | Validate promo code for cart |
| GET    | `/users/:id/carts/count`  | Yes  | Get cart item count          |

### Shop

| Method | Endpoint                               | Auth | Description                      |
| ------ | -------------------------------------- | ---- | -------------------------------- |
| POST   | `/shop/shop-data`                      | Yes  | List available packages          |
| POST   | `/shop/token-packs-mock`               | Yes  | Mock test packages               |
| POST   | `/shop/shop-deals`                     | Yes  | Available deals                  |
| POST   | `/shop/token-details`                  | Yes  | Token package details            |
| POST   | `/shop/mock-token-details`             | Yes  | Mock token details               |
| POST   | `/shop/deals-page`                     | Yes  | Deals page data                  |
| POST   | `/shop/check-promoCode-token`          | Yes  | Check promo for practice tokens  |
| POST   | `/shop/check-promoCode-token-mock`     | Yes  | Check promo for mock tokens      |
| POST   | `/shop/check-promo-mock-test`          | Yes  | Check promo for mock test        |
| GET    | `/shop/token-package`                  | Yes  | Get all packages                 |
| GET    | `/shop/plan-details/:planId`           | Yes  | Get plan details                 |
| POST   | `/shop/deals`                          | Yes  | Get deals list                   |

### Stripe

| Method | Endpoint                               | Auth | Description                      |
| ------ | -------------------------------------- | ---- | -------------------------------- |
| POST   | `/shop/token-stripe-buy-now`           | Yes  | Stripe buy token package         |
| POST   | `/shop/token-stripe-buy-now-mock`      | Yes  | Stripe buy mock package          |
| POST   | `/shop/checkout-stripe-deal`           | Yes  | Stripe checkout deal             |
| POST   | `/shop/buy-now-stripe`                 | Yes  | Stripe buy now (single item)     |
| POST   | `/shop/checkout-stripe`                | Yes  | Stripe cart checkout             |

### PayPal

| Method | Endpoint                                | Auth | Description                      |
| ------ | --------------------------------------- | ---- | -------------------------------- |
| POST   | `/paypal/getAccessToken`                | Yes  | Get PayPal access token          |
| POST   | `/paypal/createOrder`                   | Yes  | Create PayPal order              |
| POST   | `/paypal/token-buy-now`                 | Yes  | Buy tokens via PayPal            |
| POST   | `/paypal/token-buy-now-mock`            | Yes  | Buy mock tokens via PayPal       |
| POST   | `/paypal/checkout-deal`                 | Yes  | Checkout deal via PayPal         |
| POST   | `/paypal/create-cart-order`             | Yes  | Create cart order via PayPal     |
| GET    | `/paypal/get-order-details/:orderId`    | Yes  | Get PayPal order details         |

### Purchases

| Method | Endpoint                                               | Auth | Description                   |
| ------ | ------------------------------------------------------ | ---- | ----------------------------- |
| POST   | `/purchase/get-purchase-bundle`                        | Yes  | Get purchased bundles         |
| POST   | `/purchase/account-details-for-my-purchase`            | Yes  | Purchase account details      |
| POST   | `/purchase/account-details-for-my-purchase-vip-token`  | Yes  | VIP purchase details          |
| POST   | `/purchase/my-test`                                    | Yes  | My test list                  |
| POST   | `/purchase/active-token`                               | Yes  | Active token details          |
| POST   | `/purchase/mock-test-list-to-unlock`                   | Yes  | Tests available to unlock     |
| POST   | `/purchase/unlock-mock-by-credits`                     | Yes  | Unlock test with credits      |
| POST   | `/purchase/buy-test`                                   | Yes  | Purchase a test               |
| POST   | `/purchase/buy-test-details`                           | Yes  | Test pricing details          |

---

## Data Models

### TokenPackage

| Field    | Type    | Description             |
| -------- | ------- | ----------------------- |
| id       | int     | Primary key             |
| name     | string  | Package name            |
| price    | decimal | Package price           |
| credits  | int     | Number of token credits |
| duration | int     | Validity period (days)  |
| type     | string  | Trial / Standard / VIP  |
| status   | int     | Active/inactive         |

### MockTokenPackage

| Field      | Type    | Description                   |
| ---------- | ------- | ----------------------------- |
| id         | int     | Primary key                   |
| name       | string  | Package name                  |
| price      | decimal | Package price                 |
| mock_count | int     | Number of mock tests included |
| duration   | int     | Validity period (days)        |
| status     | int     | Active/inactive               |

### Cart

| Field      | Type     | Description                |
| ---------- | -------- | -------------------------- |
| id         | int      | Primary key                |
| user_id    | int      | Foreign key to User        |
| item_id    | int      | Package ID                 |
| item_type  | string   | Package type               |
| created_at | datetime | Added timestamp            |

### Coupon

| Field      | Type     | Description                |
| ---------- | -------- | -------------------------- |
| id         | int      | Primary key                |
| code       | string   | Coupon code                |
| discount   | decimal  | Discount amount/percentage |
| max_usage  | int      | Maximum total uses         |
| valid_from | datetime | Start date                 |
| valid_to   | datetime | End date                   |
| status     | int      | Active/inactive            |

### Purchase

| Field      | Type     | Description                    |
| ---------- | -------- | ------------------------------ |
| id         | int      | Primary key                    |
| user_id    | int      | Foreign key to User            |
| item_id    | int      | Purchased item ID              |
| item_type  | string   | Type of item purchased         |
| amount     | decimal  | Amount paid                    |
| status     | int      | Active/expired/cancelled       |
| created_at | datetime | Purchase timestamp             |
