---
title: Cubby External API

search: true
code_clipboard: true
---

# Introduction
This is a JSON HTTP API.  It is not a RESTful API.

In contrast to REST, which is focused on the _transfer of state_ between server and client,
this API is oriented around _actions_ that can be performed on system entities. Errors are
reported via standard HTTP status codes with a structured JSON body — see [Errors](#errors).

Responses can get new fields at any time, without a new API version. The [Changelog](#changelog) lists each addition.
Clients must ignore the fields that they do not recognize.

### IDs
> Example Entity IDs

```
cust_FiUtBj8JkF
lease_jOi8joH3Hu
org_Ji9JKfKkhuR
quote_IJf03jNjKuf
```

Entity IDs in Cubby are generally in the form of `<prefix>_<alpha>` where the
type of the object referred to is defined by the prefix.


### Money
We represent money as an integer, representing the number of cents.  There are problems both in the use of integers and in the use of floats to represent money.  We believe use of integers results in more predictable and obvious behavior for users of our API, and forces anyone that sends us money to confront a possible loss of precision before sending us numbers.


### Billing Cycles
> Converting a facility-cycle amount

```
amount × cyclesPerYear(from) / cyclesPerYear(to)

monthlyRentalAmount 27692 at a DAYS_28 facility, lease on MONTHLY:
  27692 × 13 / 12 = 30000        ($300.00 per month)

standardRate 33700 at a DAYS_28 facility, shown as a weekly rate:
  33700 × 13 / 52 = 8425         ($84.25 per week)
```

Every facility bills on a cycle, `MONTHLY` or `DAYS_28` (every 28 days), returned as `billingCycle` on
[Facilities Search](#facilities-search). The recurring amounts set up at a facility are expressed per one facility
cycle: pricing group rates, coverage level premiums, and a lease's rent and scheduled rent change. At a `DAYS_28`
facility a `standardRate` of `33700` is $337.00 per 28 days.

Each lease also has a `billingCycle` on [Leases Search](#leases-search): `WEEKLY`, `BI_WEEKLY`, `DAYS_28`, `MONTHLY`,
`QUARTERLY`, `BI_ANNUAL` or `ANNUAL`. It is the cycle the customer is charged on. Most leases are on their
facility's cycle. A lease can be on another one when it was imported from a previous system, or when the customer chose
a different cycle at move-in at a facility whose `billingOption` is `FLEXIBLE`. `QUARTERLY`, `BI_ANNUAL` and `ANNUAL`
are lease cycles only: no facility bills on them, a lease can be put on one only at a facility where Cubby has turned
them on and where its pricing group allows it, and discounts don't apply to them.

To express a facility-cycle amount in another cycle, multiply by the cycles per year of the cycle it is in, divide by
those of the cycle you want, and round half up to the cent:

| Cycle | Cycles per year |
|---|---|
| `ANNUAL` | 1 |
| `BI_ANNUAL` | 2 |
| `QUARTERLY` | 4 |
| `MONTHLY` | 12 |
| `DAYS_28` | 13 |
| `BI_WEEKLY` | 26 |
| `WEEKLY` | 52 |

Cubby applies the same conversion when it charges a lease, so converting a lease's `monthlyRentalAmount` to its
`billingCycle` gives the rent the customer is charged per period, before discounts, proration and tax.


### Date and Time
We represent dates and times as ISO-8601 strings.  Date-only fields (for example `moveInDate`, `accruesOn`, `dueDate`) use the form `yyyy-MM-dd` and carry no time component. Date-time fields fall into one of two categories:

* If the value ends in `Z`, the timestamp is in UTC.  For example, `2024-03-01T12:00:00.000000Z` is March 1, 2024 at 12:00:00 UTC.
* If the value has no time zone suffix, the timestamp is in the time zone of the facility the value belongs to.  For example, `2024-03-01T12:00:00` on a record for a facility in `America/New_York` represents 12:00:00 local time at that facility (which is `2024-03-01T17:00:00Z` in UTC during EST).

Where search endpoints accept date or time range filters, the parameter name signals the bound semantics:

* `*OnOrAfter` / `*OnOrBefore` — **inclusive** bounds. Used for date-only filters that describe business state on a calendar day (e.g. `activeOnOrAfter` on Leases Search asks for leases active on or after a given date).
* `*After` / `*Before` — **strict** (exclusive) bounds. Used for UTC timestamp filters intended as incremental-sync cursors (e.g. `updatedAfter` returns records whose `updatedAt` is strictly later than the supplied timestamp, so passing the timestamp of your previous response excludes the boundary record on the next poll).


### API Response Structure

Successful responses return an HTTP `200`. The body is always wrapped in a small envelope:

```json-doc
{
  "status": 200,
  "data": {
    /* Endpoint-specific payload. See each endpoint's documentation. */
  }
}
```

* `status` — always `200` on success. Mirrors the HTTP status.
* `data` — the endpoint-specific response payload. Omitted for endpoints that have no payload to return (the body is then just `{ "status": 200 }`).

> Example: `POST /v1/facilities/search`

```json-doc
{
  "status": 200,
  "data": {
    "facilities": [
      /* ... facility objects ... */
    ],
    "organizations": [
      /* ... organization objects ... */
    ]
  }
}
```

### Errors

Failed requests return a standard non-`2xx` HTTP status code (`400`, `401`, `403`, `404`, `500`, etc.) with the following body:

> Error Response

```json-doc
{
  "code": 404,
  "errors": [
    "Facility not found"
  ]
}
```

* `code` — mirrors the HTTP status code.
* `errors` — one or more plain-english strings describing what went wrong.

### Expansions

APIs strive to return comprehensive information in the target entity. Entities in the Cubby system tend to be connected
to other entities (for example a `lease` and a `customer`), and it may be desirable to retrieve both a subject entity as
well as related entities in a single HTTP request.

To accommodate this, some endpoints offer `expansions`, which are effectively instruction on which related entities should
be retrieved _in addition to_ the base entity returned by the endpoint.

Expansions are not expanded in-line, but are provided as auxiliary arrays which can easily be combined by using the 
embedded entity IDs.

## Authentication

API credentials conceptually attach to the *Organization* concept. The [roles](#roles) granted to an API key decide
which endpoints it can use, and whether it can use them for the whole Organization or for specific facilities only.

Authentication is done via an API key, which is passed in the `Authorization` header.
Example via curl:

```commandline
curl -X ‘POST’ https://api.cubbystorage.com/v1/organizations/search -H ‘accept: */*’ -H ‘Authorization: Bearer b73c7e4d-81f2-49e3-bbca-9a6fbd321d56’ -H "Content-Type: application/json" -d ‘{"where": {}}’
```

In order to obtain an API key, please contact support@cubbystorage.com.

Treat your API key like a password - because that’s what it is!

## Roles

The roles granted to an API key determine which endpoints and operations it can use, and whether responses include
personal information.

* **A key can hold several roles.** It can then do everything that any of them allows.
* **A role is granted for the whole organization or for specific facilities.**
* **Personal information needs its own role.** Of the roles below, only [Personal Information](#personal-information)
  and [All](#all) return customer names, contact details and other personal information. A key that needs them holds
  Personal Information in addition to a role such as [Manager](#manager) or [Search](#search).

To change the roles of an API key, please contact support@cubbystorage.com.

The following roles are available:

### Manager

Intended for integrations that need full operational control. Grants read and write access to nearly all resources, including managing leases, customers, leads, payments, units, coverage, auctions, delinquency exemptions, notes, tasks, pricing groups, and reports. Also provides read access to access codes, discounts, facilities, facility groups, ledgers, managers, organizations, payment methods, and products.

It does not include customers' personal information, locks, sending messages, the storefront endpoints, or waiving
charges, issuing credits, writing off balances and issuing refunds. Each of these has its own role below.

**Endpoints:**

| Resource | Endpoints |
|----------|-----------|
| Access Codes | `search`, `check` |
| Access Logs | `create` |
| Auctions | `search`, `create`, `start-lien`, `cancel-lien`, `settle`, `complete` |
| Coverage | `search`, `enroll`, `unenroll`, `cancel-coverage-change`, `add-private-policy`, `remove-private-policy`, `download-private-policy`, `approve-private-policy`, `reject-private-policy` |
| Coverage Levels | `search` |
| Customers | `search`, `update` |
| Delinquency Exemptions | `search`, `create`, `update`, `cancel` |
| Discount Strategies | `search` |
| Discounts | `search` |
| Facilities | `search` |
| Facility Groups | `search` |
| Leads | `search`, `create`, `update`, `get-checkout-link` |
| Leases | `search`, `create`, `checkout`, `cancel-lease`, `schedule-move-out`, `update-scheduled-move-out`, `preview-charges`, `get-move-in-charges`, `get-upsells`, `make-payment`, `add-charge`, `add-upsell`, `remove-upsell`, `get-payment-link`, `enable-auto-pay`, `disable-auto-pay`, `update-alternative-contacts`, `get-rent-change-schedules`, `change-rents`, `update-rent-changes`, `cancel-rent-changes`, `get-compliances`, `get-documents`, `get-documents-link` |
| Ledgers | `search` |
| Managers | `search` |
| Notes | `search`, `create` |
| Organizations | `search` |
| Payment Methods | `search`, `create`, `delete` |
| Payments | `search` |
| Pricing Groups | `search`, `change-rates`, `set-tier-prices`, `clear-tier-prices`, `update-discount-strategies`, `find-unit-for-tier` |
| Products | `search` |
| Reports | `general-ledger/cash`, `general-ledger/accrual`, `aged-receivables`, `rent-roll`, `merchant-services-disbursements` |
| Tasks | `search`, `create`, `update` |
| Units | `search`, `set-rentability` |
| Value Pricing Strategies | `search` |

### Search

A read-only role for integrations that need to query data without making changes. Provides access to search endpoints across most resources.

**Endpoints:**

| Resource | Endpoints |
|----------|-----------|
| Auctions | `search` |
| Coverage | `search`, `download-private-policy` |
| Coverage Levels | `search` |
| Customers | `search` |
| Delinquency Exemptions | `search` |
| Discount Strategies | `search` |
| Discounts | `search` |
| Facilities | `search` |
| Facility Groups | `search` |
| Leads | `search` |
| Leases | `search`, `preview-charges`, `get-compliances`, `get-documents` |
| Ledgers | `search` |
| Managers | `search` |
| Notes | `search` |
| Organizations | `search` |
| Payment Methods | `search` |
| Payments | `search` |
| Pricing Groups | `search`, `find-unit-for-tier` |
| Products | `search` |
| Tasks | `search` |
| Units | `search` |
| Value Pricing Strategies | `search` |

### Storefront

A narrow role for storefront and website integrations. Provides access to storefront-specific facility and pricing group data, along with organization info.

**Endpoints:**

| Resource | Endpoints |
|----------|-----------|
| Organizations | `search` |
| Storefront Facilities | `search` |
| Storefront Pricing Groups | `search` |

### Report

Intended for reporting and analytics integrations. Provides access to financial reports and facility data.

**Endpoints:**

| Resource | Endpoints |
|----------|-----------|
| Facilities | `search` |
| Facility Groups | `search` |
| Organizations | `search` |
| Reports | `general-ledger/cash`, `general-ledger/accrual`, `aged-receivables`, `rent-roll`, `merchant-services-disbursements` |

### Coverages

Designed for insurance and coverage provider integrations. Grants full coverage management along with read access to the related resources needed to look up customers, leases, and units.

**Endpoints:**

| Resource | Endpoints |
|----------|-----------|
| Coverage | `search`, `enroll`, `unenroll`, `cancel-coverage-change`, `add-private-policy`, `remove-private-policy`, `download-private-policy`, `approve-private-policy`, `reject-private-policy` |
| Coverage Levels | `search` |
| Customers | `search` |
| Facilities | `search` |
| Facility Groups | `search` |
| Leases | `search`, `preview-charges`, `get-compliances`, `get-documents` |
| Ledgers | `search` |
| Organizations | `search` |
| Pricing Groups | `search`, `find-unit-for-tier` |
| Units | `search` |
| Value Pricing Strategies | `search` |

### Access Codes

A minimal role for gate access integrations. Provides the ability to look up and verify access codes.

**Endpoints:**

| Resource | Endpoints |
|----------|-----------|
| Access Codes | `search`, `check` |

### Communication

Allows sending SMS and email messages on behalf of the organization.

**Endpoints:**

| Resource | Endpoints |
|----------|-----------|
| Messages | `sms/send`, `email/send` |

### Locks

For smart lock integrations. Grants the ability to manage locks — register, attach, disable, return, and transfer.

**Endpoints:**

| Resource | Endpoints |
|----------|-----------|
| Locks | `search`, `register`, `disable`, `attach`, `return`, `transfer` |

### Credits and Waives

Allows waiving charges, issuing credits, writing off balances and issuing refunds, for operators that approve these
in their own systems first. Waives and credits are applied without an approval step in Cubby. Write-offs and refunds
are applied at once or sent to Cubby's approval queue, as each request's `bypassApproval` chooses. None of the roles
above includes it, so it must be granted to an API key on purpose; only a key holding the [All](#all) role has it
already. Combine it with a role that can search ledgers, leases and payments, such as Manager or Search, to read the
amounts these endpoints check.

**Endpoints:**

| Resource | Endpoints |
|----------|-----------|
| Leases | `waive-charge`, `issue-credit`, `write-off-balance`, `refund-balance` |
| Payments | `refund` |

### Personal Information

Adds customers' personally identifiable information (PII) to the responses of endpoints that the key can already use.
It grants no endpoints of its own, so combine it with a role that does, such as [Manager](#manager), [Search](#search)
or [Report](#report), and have it granted for the same organization or facilities.

Without this role or [All](#all), requests still succeed, but the PII is left out of the response. If customers come
back without a name or contact details, the API key most likely lacks this role.

**Information that requires this role:**

* Customer names, including in reports
* Customer company names
* Customer addresses
* Customer phone numbers
* Customer email addresses
* Customer date of birth
* Customer ID types and numbers
* Customer communication preferences
* Alternative contacts, with their names, phone numbers and email addresses
* Vehicle license numbers
* Vehicle states
* Links to download lease documents (`downloadUrl` is `null`)

### All

Grants everything that the other roles in this section grant, including [Personal Information](#personal-information)
and [Credits and Waives](#credits-and-waives). A key with this role can read all customer PII, charge customers, waive
charges and issue refunds, so prefer a combination of narrower roles when the integration does not need all of it.

**Endpoints:** every endpoint listed for the other roles.

---

# Upcoming Changes

Notable changes that are planned but not yet released. When a change ships, it moves to the [Changelog](#changelog).

* **Customer addresses: country and state codes will be validated** — The API will expect `country` as a two-letter
  ISO 3166-1 code, such as `US` or `CA`, and `state` as the code for a state or province of that country, such as
  `TX` or `NSW`. Common variants such as `USA` or `United States` will be converted to the code for you. This change
  takes effect on January 4, 2027. From then on, a `country` or `state` that is not a recognized code, and can't be
  converted to one, will be rejected with a `400`.

# Changelog

## December 2026

* **Access logs: upload gate access logs** — New endpoint `POST /v1/access-logs/create` stores entries from your own gate system, up to 500 per request, for a facility whose gate system is set up in Cubby as Custom Solution. Entries are matched to customers and vendors by access code and show in Cubby like those of any connected gate. It is available to the [Manager](#manager) role. See [Access Logs Create](#access-logs-create).
* **Payment and documents links: ended leases are rejected** — `POST /v1/leases/get-documents-link` and
  `POST /v1/leases/get-payment-link` now reject a lease that has ended with a `400`. A payment link is rejected when
  any lease in `leaseIds` has ended, and the error lists those leases. An ended lease has a `moveOutDate` on
  `POST /v1/leases/search`. See [Get Payment Link](#get-payment-link) and [Get Documents Link](#get-documents-link).
* **Make Payment: online payment restrictions** — `POST /v1/leases/make-payment` now enforces the two restrictions the tenant portal already enforces. A payment is rejected with a `400`, and nothing is charged, when staff have blocked the customer from paying online with the `methodType` of the saved payment method or of `payment` (error `Online payments with this payment method are blocked for this customer. Staff can still take the payment.`), or when the lease is in an active lien or auction and its lease configuration restricts tenant payments from the lien or auction stage (error `Online payments are unavailable due to an active lien or auction process. Please contact the facility for assistance.`). Payments that neither restriction covers are unchanged. See [Make Payment](#make-payment).
* **Payments: pay with a card not stored in Cubby, and delete saved payment methods** — `POST /v1/leases/make-payment` accepts a `payment` object in place of `paymentMethodId`: a card or bank account tokenized for this payment only, with the same fields as `payment` on [Checkout](#checkout) apart from `amount`. Cubby charges it once, does not store it as a payment method, and charges no credit-card processing fee on it. New endpoint `POST /v1/payment-methods/delete` removes a customer's saved payment method from Cubby, including their only one. See [Make Payment](#make-payment) and [Delete Payment Method](#delete-payment-method).
* **Products Search: fractional `quantity`** — Products can now be stocked in fractions, such as 2.75 gallons. For such a product, `quantity` on `POST /v1/products/search` has up to two decimals, such as `2.75`. Whole stock is still returned as a whole number, such as `3`. Merchandise sold through the API is still bought in whole units. See [Products Search](#products-search).
* **Create Payment Method: `facilityId` attributes setup fees** — Cubby now also uses the optional `facilityId` of `POST /v1/payment-methods/create` to attribute the payment provider's fees for saving the method to that facility, so a client that is invoiced per facility must send it. See [Create Payment Method](#create-payment-method).
* **Products Search: `channelAvailability`** — Product objects returned by `POST /v1/products/search` now carry `channelAvailability`, the channels the operator sells the product through: `ALL` for every channel, including your website, or `CUBBY_ONLY` for sales through Cubby only. Every assigned product is still returned, whatever its channel availability, and Get Move-In Charges and Checkout accept a `CUBBY_ONLY` product like any other, so filtering is up to you. It is `null` when the organization does not use channel availability. If your client parses product objects strictly, add the new property. See [Products Search](#products-search).
* **Rent changes: schedule on any billing date up to 12 months ahead, and edit scheduled rent changes** — `POST /v1/leases/change-rents` accepts any of the lease's billing dates as `rentChangeDate`, from the default date up to 12 months from today. `POST /v1/leases/get-rent-change-schedules` returns a new `rentChangeDates` list of those dates. The new endpoint `POST /v1/leases/update-rent-changes` changes the amount and date of a scheduled rent change; after a notice was sent, Cubby emails a replacement notice at the next send, and a higher amount needs full notice. See [Leases Get Rent Change Schedules](#leases-get-rent-change-schedules), [Leases Change Rents](#leases-change-rents) and [Leases Update Rent Changes](#leases-update-rent-changes).
* **Payments: online charges under one currency unit are rejected** — `POST /v1/leases/make-payment` and `POST /v1/leases/checkout` reject a card, `ACH` or `ACSS` charge of less than one unit of the facility currency (`100` cents, so `$1.00` or `CA$1.00`) with a `400` and error code `8104` before anything reaches the payment processor. See [Make Payment](#make-payment).
* **Payment Methods Create: optional `facilityId`** — `POST /v1/payment-methods/create` accepts an optional `facilityId`, the facility the customer will use the payment method at. When a card is saved for a Stripe facility, the bank shows the $0 check that verifies the card under the facility's name instead of Cubby's. A facility outside the customer's organization, or one your key cannot manage, is rejected with a `403`. Requests without `facilityId` are unchanged, and the card can still be charged at any of the customer's facilities. Bank accounts are not affected. See [Create Payment Method](#create-payment-method).
* **Access codes: `disabledReasons`** — Access codes on `POST /v1/access-codes/search` and on the `accessCode` expansion of `POST /v1/leases/search` now carry `disabledReasons`, which explains why a code is disabled, such as an unpaid balance or an unsigned lease. See [Access Codes Search](#access-codes-search).
* **Access codes: `accessGroups`** — Access codes on `POST /v1/access-codes/search` and on the `accessCode` expansion of `POST /v1/leases/search` now carry `accessGroups`: the keypad zone and access time zone the code is assigned to for each unit the customer rents, each with a stable `id` and `name`. See [Access Codes Search](#access-codes-search).
* **Managers: Manager and Search roles can search managers** — `POST /v1/managers/search` is now included in the [Manager](#manager) and [Search](#search) roles, so keys holding either role can use it. See [Managers Search](#managers-search).
* **Leases: add charges and upsells** — New endpoint `POST /v1/leases/add-charge` posts a one-time
  fee of any amount to a lease's ledger. New endpoints `POST /v1/leases/add-upsell` and
  `POST /v1/leases/remove-upsell` add an upsell to a lease after move-in, and take it off again.
  `POST /v1/leases/get-upsells` accepts `leaseId` instead of `unitId`, to list the upsells available to an existing
  lease, priced against its rent. The new endpoints are available to the [Manager](#manager) role. See [Add Charge](#add-charge),
  [Add Upsell](#add-upsell), [Remove Upsell](#remove-upsell) and [Get Upsells](#get-upsells).
* **Auctions Search: lien cancellation details** — Auctioned leases on `POST /v1/auctions/search` with `status` `CANCELLED` now carry `lienEndDate`, `cancellationReason` (`MANUAL`, `LEASE_PAID` or `RESCHEDULED`), `cancellationReasonNote` and `cancelledBy`. `POST /v1/auctions/cancel-lien` accepts an optional `note`. See [Auctions Search](#auctions-search) and [Cancel lien process](#cancel-lien-process).
* **Documentation: Personal Information and All roles** — The [Roles](#roles) section now documents the [Personal Information](#personal-information) role, which an API key needs to receive customer PII, and the [All](#all) role. "Access to PII" is now part of Personal Information. The role tables now list `POST /v1/discount-strategies/search`, available to the [Manager](#manager) and [Search](#search) roles, and `POST /v1/leases/get-documents-link`, available to the Manager role. The behavior of the API is unchanged.
* **Accrual General Ledger Report: daily accrual and `deferred`** — `POST /v1/reports/general-ledger/accrual` accepts an optional `useDailyAccrualAllocation`. When `true`, charges that cover a service period are recognized day by day, and the days after the report window are returned as deferred, as the Cubby app's Accrual General Ledger report does with "Use daily accrual allocation". Every line now carries `deferred`, `true` for the deferred part of its `account`, so recognized and deferred revenue can be told apart without a GL mapping. See [General Ledger Accrual Based Report](#general-ledger-accrual-based-report).
* **Get Documents** — New endpoint `POST /v1/leases/get-documents` lists a lease's documents, archived ones and those still waiting for the customer's signature included, each with its `name`, `type`, `status`, `archived` flag and `createdAt`. A stored document carries a `downloadUrl` to its file, valid for 15 minutes; it is `null` for an API key without access to PII. The images of the customer's ID are not listed. See [Get Documents](#get-documents).
* **Leases Get Compliances: read access** — `POST /v1/leases/get-compliances` now accepts API keys with read access to leases, such as the Search and Coverages roles. It used to require permission to manage leases. See [Leases Get Compliances](#leases-get-compliances).
* **Checkout: customers blocked from paying online** — Staff can now block a customer from paying online by card, by bank transfer, or both. `POST /v1/leases/checkout` for an existing customer with a block on the requested `methodType` is rejected with a `400` and the error `Online payments with this payment method are blocked for this customer. Staff can still take the payment.` The customer is the one named by `customerId`, or the customer of the lead or reservation the rental would use. The rejection comes before any lead is created or anything is charged, so nothing is left behind. A `methodType` that is not blocked still goes through, and requests that send new customer details are unchanged. See [Checkout](#checkout).
* **Pricing groups: set and clear explicit tier prices** — New endpoint `POST /v1/pricing-groups/set-tier-prices` sets exact Good, Better and Best prices for up to 1,000 pricing groups. Good becomes the web rate, and Better and Best replace the prices calculated from the strategy. New endpoint `POST /v1/pricing-groups/clear-tier-prices` removes Better and Best. Pricing groups with explicit prices carry `tierPriceOverride`, and `tierWebRates` returns the prices in effect on `APPROVED` groups. Available to the [Manager](#manager) role. See [Pricing Groups Set Tier Prices](#pricing-groups-set-tier-prices) and [Pricing Groups Clear Tier Prices](#pricing-groups-clear-tier-prices).
* **Leases: `autoPayRequired`** — Lease objects returned by the API, including `POST /v1/leases/search` and the lease expansions of the customers, units and auctions searches, now carry `autoPayRequired`, `true` when the lease requires AutoPay because it moved in through a storefront set to "Required" or was marked when its facility was imported. See [Leases Search](#leases-search).
* **General Ledger reports: `EXTERNAL_MANAGER_SPECIAL`** — The [General Ledger Cash Based Report](#general-ledger-cash-based-report) and the [General Ledger Accrual Based Report](#general-ledger-accrual-based-report) can return a new `account`, `EXTERNAL_MANAGER_SPECIAL`: the fee a third-party platform kept from a Manager Special sale. The sale itself is in `MANAGER_SPECIAL_SALES`, at its full amount. In the accrual report, `EXTERNAL_MANAGER_SPECIAL` is also a `taxCategory`.
* **Coverage: private policy document on leases** — Lease objects returned by `POST /v1/leases/search` now carry `privatePolicyDocument`, the customer's proof of their own insurance, with its `status` (`PENDING_APPROVAL`, `APPROVED` or `REJECTED`) and `uploadedAt`. See [Leases Search](#leases-search).
* **Coverage: approve or reject a private policy document** — New endpoints `POST /v1/coverage/approve-private-policy` and `POST /v1/coverage/reject-private-policy` approve or reject the customer's private policy document. See [Approve Private Policy](#approve-private-policy).
* **Coverage: cancel a scheduled coverage change** — New endpoint `POST /v1/coverage/cancel-coverage-change` cancels a lease's scheduled coverage change (`coverageChange`). See [Cancel Coverage Change](#cancel-coverage-change).
* **Coverage Enroll and Unenroll: `result`** — `POST /v1/coverage/enroll` and `POST /v1/coverage/unenroll` now return `data.result`: `CHANGED`, `UNCHANGED` or `SCHEDULED`. See [Coverage Enroll](#coverage-enroll).
* **Coverage Enroll: `coverageAutoenrollable` enforced** — `POST /v1/coverage/enroll` now rejects a lease whose `coverageAutoenrollable` is `false` with a `400`.
* **Leases Search: `coverageType` filter** — `POST /v1/leases/search` accepts `coverageType`, returning only leases whose current `coverage.coverageType` is that value. See [Leases Search](#leases-search).

## November 2026

* **Discount strategies: standard discounts** — An operator can now make a standard discount: a discount strategy with one discount, start and expiry dates, and optionally a code. Each strategy on `POST /v1/discount-strategies/search` now has `type`, `STANDARD` or `STRATEGY`. A standard discount also has `startsAt`, `expiresAt` when it has an expiry, and `code` when a renter must type a code to get it. A strategy has none of these three fields. The dates are local times with no zone, read in the time zone of each pricing group's facility. If your client parses `type`, ignore values that it does not know. See [Discount Strategies Search](#discount-strategies-search).
* **Pricing groups: hidden code discounts** — `availableDiscounts` on `POST /v1/pricing-groups/search`, and on the `pricingGroup` expansion of `POST /v1/units/search`, `POST /v1/leads/search` and `POST /v1/leases/search`, leaves out a discount that needs a code. It also leaves out a standard discount that has not started, has expired, or is for existing leases only. `discounts` still lists them all. `POST /v1/storefront/pricing-groups/search` leaves the same discounts out of each unit type's `discounts` and of the `discounts` expansion. `POST /v1/leads/create`, `POST /v1/leads/update`, `POST /v1/leases/create`, `POST /v1/leases/checkout` and `POST /v1/leases/get-move-in-charges` reject a standard discount that is deactivated, has not started, has expired or is for existing leases only with a `400`, and reject more than one discount that needs a code with a `400`. One exception: when a lead already holds a code whose discount has since been deleted, deactivated or unassigned from the lead's pricing group, or is outside its dates, `POST /v1/leads/update` removes the code and that discount from the lead and returns `200`, as the Cubby app does. When the discount was given a different code, the lead keeps it under the new code if `discounts` lists it, and loses it otherwise. Read the lead again to see its `discounts`. `POST /v1/pricing-groups/update-discount-strategies` rejects a newly assigned standard discount that has expired with a `400` and error code `1304`.
* **Leads: `discounts` lists only discounts a new lease can take** — `discounts` on `POST /v1/leads/search`, and on the `leads` expansion of `POST /v1/customers/search`, leaves out a standard discount that has not started, has expired or is for existing leases only, which `POST /v1/leases/create` would reject. See [Leads Search](#leads-search).
* **Leads: the held discount code** — Leads on `POST /v1/leads/search`, and on the `leads` expansion of `POST /v1/customers/search`, carry two new read-only fields: `heldDiscountCode`, the discount code the lead holds, and `heldDiscountId`, the ID of the discount that code gives. Both are `null` when the lead holds no code. To apply the held discount when you create or check out from that lead, or quote for it, list `heldDiscountId` in `discounts`. See [Leads Search](#leads-search).
* **Leases: a `leadId` from another organization is answered as an unknown one** — `POST /v1/leases/create` and `POST /v1/leases/checkout` now reject a `leadId` of another organization with the same `400` and message, `Lead not found.`, as an unknown `leadId`. Before, the message was `Data inconsistency`. They also check that the lead is at the unit's facility or at none, and that it belongs to `customerId`, before they check whether it is converted or marked as a duplicate. So a lead pinned to another facility is always rejected with `The lead belongs to a different facility.`, whatever its status. The status code is `400` in every case, as before.
* **Leads and Leases: marketing attribution** — `POST /v1/leads/create`, `POST /v1/leases/create` and `POST /v1/leases/checkout` accept an optional `attribution` object with the UTM parameters, the Google and Microsoft Ads click IDs, the referrer, the landing page and your own Google Analytics IDs of the website visit that produced the lead or lease. Cubby records the visit with its source, medium and channel on the lead and the lease, so leads from your own website appear with their marketing source in Cubby's reports and in your BigQuery data. See [Lead Attribution](#lead-attribution).
* **Leases Search: `recurringFee` expansion** — `POST /v1/leases/search` accepts a `recurringFee` expansion that returns the recurring fees set on each lease, including fees not charged yet. See [Leases Search](#leases-search).
* **Merchant Services Disbursements Report: `AWAITING_CAPTURE` status** — On `POST /v1/reports/merchant-services-disbursements`, a transaction `status` can now be `AWAITING_CAPTURE`: a payment that waits for the card on a card reader. On `POST /v1/payments/search` such a payment is `PENDING`, and one cancelled before a card was charged is `DECLINED`. No field is added or removed. See [Merchant Services Disbursements Report](#merchant-services-disbursements-report).
* **Facilities: `ACCESS_HOURS` schedule type** — `systemTypes` on the schedules of the `schedules` expansion can now also be `ACCESS_HOURS`, for the schedule that holds a facility's general access hours. A facility has at most one schedule of each system type. See [Facilities](#facilities).
* **Send Email: large attachments arrive as download links** — When the attachments of an email sent with `POST /v1/messages/email/send` total more than 7 MB, the largest ones are no longer attached. The email body ends with a download link for each of them, labelled with the file name, and the links expire 7 days after the email is sent. Before, attachments were always attached, and an email whose attachments were too large for the email provider was not delivered. The request and response are unchanged. See [Send Email](#send-email).
* **Pricing groups and Rent Roll: `targetRate`** — Pricing groups on `POST /v1/pricing-groups/search`, every expanded pricing group, and each entry of `POST /v1/reports/rent-roll` now carry `targetRate`, the rate the operator aims to rent the pricing group at, in cents. It is omitted when the operator has set no target rate. `POST /v1/pricing-groups/change-rates` accepts an optional `targetRate` to set it, or `null` to remove it. See [Pricing Group Search](#pricing-group-search), [Pricing Groups Change Rates](#pricing-groups-change-rates) and [Rent Roll Report](#rent-roll-report).
* **Discounts: `discountStart`** — Periodic discounts on `POST /v1/discounts/search`, and on the `discounts` expansions of `POST /v1/pricing-groups/search` and `POST /v1/storefront/pricing-groups/search`, now carry `discountStart` (`NOW`, `NEXT_MONTH` or `SPECIFIC_MONTH`). See [Discounts Search](#discounts-search).
* **Tax category: `RENT_RESIDENTIAL`** — `taxCategory` can now be `RENT_RESIDENTIAL`, for rent on residential units such as apartments. It appears wherever `taxCategory` is returned, including `POST /v1/reports/general-ledger/accrual` and `POST /v1/reports/aged-receivables`.
* **Storefront Pricing Groups Search: value-pricing prices start from the cheapest tier on offer** — For a value-pricing unit type whose tiers show on the storefront, `price` and `strikethroughPrice` on `POST /v1/storefront/pricing-groups/search` now start from the cheapest tier a customer can still rent, as the storefront card does. They used to start from the web rate. The two differ when the lowest tier is sold out, and the price is then higher, because each tier costs at least $1 more than the tier below it. No field is added or removed, and other unit types are unchanged. `POST /v1/pricing-groups/search` still returns the raw rates. See [Storefront Pricing Groups Search](#storefront-pricing-groups-search).
* **Value pricing: tier prices round to whole dollars, and `tierWebRates` on pricing groups** — Better and Best (`MEDIUM` and `HIGHEST`) tier prices now round to the nearest whole dollar, and 50 cents rounds up. After rounding, each tier price is at least $1 above the tier below it, so a price can go up by more than 50 cents. Good (`LOWEST`) still equals the base rate. Pricing groups on `POST /v1/pricing-groups/search`, and every expanded pricing group, carry a new `tierWebRates` field on `APPROVED` groups: the 3 rounded tier prices at the web rate, in cents, in Good, Better, Best order, per one facility billing cycle like `webRate`. See [Pricing Group Search](#pricing-group-search) and the tier formula in [Value Pricing Strategies Search](#value-pricing-strategies-search).
* **Auctions: complete with a pending deposit refund** — `POST /v1/auctions/complete` with `depositAction` `REFUND` now completes the auction in the same call even when the payment provider does not settle the refund at once: the auctioned lease moves to `COMPLETE` and `depositRefund.status` is `PENDING`. Before, the auctioned lease stayed in `PAYMENT_RECEIVED` until the refund settled. If the payment provider later declines the refund, the deposit stays held for the winner until it is refunded again from the Cubby app. Completion is now also refused while a refund of the bid is pending, as it already was for a refund of the deposit. See [Complete auction](#complete-auction).
* **Checkout Component: AutoPay can be required** — Operators can now set a storefront's AutoPay at checkout to "Optional: Not selected", "Optional: Preselected" or "Required" in the storefront builder; this replaces the "Enable AutoPay by default" checkbox. On a storefront set to "Required", `<cubby-checkout>` shows AutoPay as required instead of a checkbox, saves the card for AutoPay before charging it, and fails a checkout sent without AutoPay with the new response code `7504`. A tenant portal checkout link (`POST /v1/leads/get-checkout-link`) follows the same rule. `POST /v1/leases/disable-auto-pay` still turns AutoPay off on such a lease, and also lifts the requirement, as do `POST /v1/leases/schedule-move-out` and `POST /v1/leases/update-scheduled-move-out` with `disableAutoPay` set to `true`. `POST /v1/leases/checkout` is not affected. See [Checkout Component](#checkout-component).
* **General Ledger reports: `leaseId` on every line** — Line items of `POST /v1/reports/general-ledger/accrual` and the `details` of line items of `POST /v1/reports/general-ledger/cash` now carry `leaseId`, the ID of the lease the entry is booked to. On the cash report each line pairs a payment with the charge it paid, and both always belong to the same lease. `leaseId` is omitted for entries not booked to a lease, such as auction and merchandise sale entries, and on the accrual report the payment method account side of a payment. See [General Ledger Cash Based Report](#general-ledger-cash-based-report) and [General Ledger Accrual Based Report](#general-ledger-accrual-based-report).
* **Leads: get a checkout link** — New endpoint `POST /v1/leads/get-checkout-link` returns `checkoutLink`, the tenant portal link where a customer rents from the quote held on a lead and pays the move-in charges. It is the link Cubby sends in its reservation confirmation, so an integration can now text or read it to the customer itself. The lead must be active and have a pricing group. Available to the `Manager` role. See [Leads Get Checkout Link](#leads-get-checkout-link).
* **Pricing Groups Change Rates: `walkInRate` field** — `POST /v1/pricing-groups/change-rates` now accepts an optional `walkInRate`, in cents. When you send `null`, the walk-in rate comes from the pricing strategy again, or from the standard rate if the group has no strategy. When you leave it out, the walk-in rate does not change. `POST /v1/pricing-groups/search` already returns `walkInRate`. See [Pricing Groups Change Rates](#pricing-groups-change-rates).
* **Leases and Payments: write off balances and issue refunds** — Three new endpoints let an integration that approves money movements in its own systems record them in Cubby. `POST /v1/leases/write-off-balance` writes off the whole balance of a moved-out lease. `POST /v1/leases/refund-balance` refunds the prepaid balance of a moved-out lease by check. `POST /v1/payments/refund` refunds all or part of a payment, split across the leases it paid when it paid several. Each takes a required `bypassApproval`: `true` applies the change at once, and `false` sends it to Cubby's approval queue, where staff approve or reject it as they do today. Each requires you to send back the amount you read, and refuses a request that repeats one already applied or pending with error code `8102`, so a timed-out request can be retried safely. All three need the [Credits and Waives](#credits-and-waives) role, which now includes them: **keys that already hold that role, and keys holding all API permissions, can use these endpoints from this release.** See [Write Off Balance](#write-off-balance), [Refund Balance](#refund-balance) and [Refund Payment](#refund-payment).
* **Storefront Pricing Groups Search: `features` match the storefront** — `features` on `POST /v1/storefront/pricing-groups/search` now always lists what the operator's storefront shows. A feature added to the pricing group appears without any change on the storefront, and a feature the operator hid on the storefront stays out. Features come in the order the operator set on the storefront, followed by the features the operator has not ordered, alphabetically. Previously, once an operator had edited a unit type's features on the storefront, features added to the pricing group later were left out until the operator showed them, and hiding every feature returned all of them. The response shape is unchanged. See [Storefront Pricing Groups Search](#storefront-pricing-groups-search).

## October 2026

* **Leases: quarterly, bi-annual and annual billing cycles** — `billingCycle` on lease objects from [Leases Search](#leases-search) and on the [Rent Roll Report](#rent-roll-report) can now also be `QUARTERLY`, `BI_ANNUAL` or `ANNUAL`, for a lease charged every 3, 6 or 12 months. A lease can be put on one of these cycles at move-in, by a manager or by a customer on the storefront, at a facility where Cubby has turned them on and where its pricing group allows it; a facility's own `billingCycle` stays `MONTHLY` or `DAYS_28`. They convert like the other cycles, at 4, 2 and 1 cycles per year, so a `monthlyRentalAmount` of `10000` at a `MONTHLY` facility is charged as `30000` per quarter. At a `FIRST_OF_MONTH` facility the move-in period is prorated to the 1st against one month of rent before the first full period starts. The `description` of a prepaid charge from `POST /v1/leases/preview-charges` reads `"$370.00 (period rate) x 2 periods"` on these leases, as on weekly ones. Discounts cannot be applied to leases on these cycles. See [Billing Cycles](#billing-cycles).
* **Checkout: a card is saved for AutoPay only after it is charged** — With `enableAutoPay`, `POST /v1/leases/checkout` saved the card to the customer before charging it. A card the bank declined while it was being saved could then not be charged, so the whole checkout failed although the documentation says that saving never affects the charge. The card is now charged first and saved afterwards. If the save fails, the move-in still completes, with `paymentMethodId` `null` and `autoPayEnabled` `false`. `ACH` and `ACSS` bank accounts are still saved before the debit, because Stripe cannot save a bank account after it has been debited. A declined payment still saves nothing. Requests without `enableAutoPay` are unchanged. See [Checkout](#checkout).
* **Auctions: settle and complete** — Two new endpoints set the `NO_BIDS`, `SOLD` and `COMPLETE` statuses that `POST /v1/auctions/search` reports. `POST /v1/auctions/settle` records the outcome of an auction for a lease. With `outcome` `UNSOLD`, the auctioned lease moves to `NO_BIDS`. With `outcome` `SOLD`, it records the winning bidder (an existing customer by `winningBidderId`, or a new one from `winningBidder`) and `bidAmount`, charges the bid and, unless `deposit.collect` is `false`, the cleaning deposit set on the auction's lease configuration, and returns the `balance` the bidder owes with the subtotal and tax of the bid and of the deposit. `POST /v1/auctions/complete` closes a sale that was paid in Cubby and settles the cleaning deposit by `depositAction`: `REFUND` returns it to the bidder, and `RETAIN` keeps it as facility income. The API does not record auction payments, so completing a sale that is still `SOLD` is rejected with a `403`. Completion is also refused while a refund of the deposit is pending, because the auction completes by itself once the refund settles. Auctioned leases now also carry `remainingBid` when an online auction platform kept part of the bid. Available to the `Manager` role.
* **Discounts: `CALL_CENTER_ONLY` visibility** — `visibility` on `pricingGroups[]` of `POST /v1/discounts/search`, and on the `discounts` expansion of `POST /v1/pricing-groups/search`, can now be `CALL_CENTER_ONLY`. A call center only discount is for customers who rent through a call center. Your API key can apply it like any other discount, with no extra role, and `availableDiscounts` on `POST /v1/pricing-groups/search` lists it. If your client does not serve call center customers, for example a website or an aggregator, skip these discounts, as you skip `CUBBY_ONLY` ones. If your client parses `visibility` as a closed set of values, add the new value.
* **Pricing Groups: assign discount strategies** — New endpoint `POST /v1/pricing-groups/update-discount-strategies` assigns discount strategies to pricing groups, changes the `visibility` of an assignment and unassigns strategies. Each entry names a `pricingGroupId`, the strategies to `assign`, each with a `visibility` (`ALL`, `CUBBY_ONLY` or `CALL_CENTER_ONLY`), and the strategies to `unassign`. Strategies that the request does not name stay as they are. The whole request is one transaction: when one entry is rejected, nothing changes. An inactive strategy, a strategy of another organization than the pricing group, a missing `visibility` and a duplicate entry get a `400`. Unassigning a strategy that is not assigned does nothing, so you can send a request again. The endpoint needs the Manager role. See [Pricing Groups Update Discount Strategies](#pricing-groups-update-discount-strategies).
* **Discount strategies: search, and `discountStrategyId` on discounts** — New endpoint `POST /v1/discount-strategies/search` lists an operator's discount strategies. A discount strategy groups discounts, and the operator assigns the strategy to pricing groups. Search by `organizationId`, `pricingGroupId` or `discountStrategyId`. Each strategy returns its discount IDs (`discounts`) and the `pricingGroups` it is assigned to, with the `visibility` of each assignment. `pricingGroups` lists only pricing groups at the facilities your API key can access, and a strategy with no assignment that the key can see returns an empty list. Discount objects now carry `discountStrategyId`, the ID of the strategy that holds the discount, on `POST /v1/discounts/search`, the `discounts` expansion of `POST /v1/pricing-groups/search` and the `discounts` expansion of `POST /v1/storefront/pricing-groups/search`. See [Discount Strategies Search](#discount-strategies-search).
* **Responses can get new fields** — The [Introduction](#introduction) now states that responses can get new fields at any time, and that clients must ignore the fields that they do not recognize. This is not a change in behavior.
* **Leases: waive charges and issue credits** — Two new endpoints let an integration that approves concessions in its own systems apply them in Cubby without a second approval. `POST /v1/leases/waive-charge` waives all or part of one charge, with its tax. `POST /v1/leases/issue-credit` adds a credit to a lease, which Cubby uses on the lease's next charges. Both require you to send back the balance you read: the charge's `waivableAmount` or the lease's `credit` balance from [Ledger Search](#ledger-search). If it has changed, the request is rejected with error code `8101` and nothing is applied. A timed-out waive can therefore be retried without waiving twice. A timed-out credit can too, unless a charge has used up the credit before the retry; [Issue Credit](#issue-credit) explains that case. Both need the new [Credits and Waives](#credits-and-waives) role. Keys holding all API permissions already have it; no other existing role includes it. See [Waive Charge](#waive-charge) and [Issue Credit](#issue-credit).
* **Ledger Search: credit balance and waivable amounts** — Ledger balances now carry `credit`, the lease's unused credit balance. This also appears in the `ledger` expansion of `POST /v1/leases/search`. The new `waivableAmounts` expansion adds `waivableAmount` to every charge when the search is scoped by `leaseId`.
* **Storefront Pricing Groups: `rentable` field** — `POST /v1/storefront/pricing-groups/search` now returns `rentable` on each unit type. It is `false` for a sold-out unit type, which the endpoint returns only when the operator shows sold-out pricing groups on their storefront, and `true` otherwise. It matches `rentableUnits` being above `0` on `POST /v1/pricing-groups/search`. Prices are unchanged. To offer a waitlist for a sold-out unit type, create a lead with `POST /v1/leads/create` and `source` set to `WAITLIST_FORM`.
* **Storefront Pricing Groups Search: `description`** — `POST /v1/storefront/pricing-groups/search` now returns `description` whenever the unit type has a storefront description. It was previously omitted for unit types whose description was hidden on the storefront.
* **Leads: `BUSINESS_DEVELOPMENT` lead source** — `source` accepts a new value, `BUSINESS_DEVELOPMENT`, for leads and rentals that a business development team brings in. Send it on `POST /v1/leads/create`, `POST /v1/leads/update`, `POST /v1/leases/create` and `POST /v1/leases/checkout`. `POST /v1/leads/search` and the `leads` expansion of `POST /v1/customers/search` return it like any other source.
* **Value pricing: tier filling when few units remain** — Value pricing with filling enabled offers `LOWEST` when one unit remains. Fill all tiers offers `LOWEST` plus `MEDIUM` when two remain. Fill lower tiers never offers a unit above its assigned tier, so two `LOWEST` units still offer only `LOWEST`. These rules apply after reservations reduce capacity. `availableTiers` and `rentableTiers` now return the same tiers after reservation holds. Both lists are empty when `rentableUnits` is `0`. Unit selection uses the same allocation. Borrowed units sort by permanent tier before rank within that tier. Reservation conversion keeps the booked tier. A replacement must follow the filling setting. If no permitted replacement exists, checkout stops before payment. The facility’s rate-locking setting continues to control the price.
* **Leases: update a scheduled move-out** — New endpoint `POST /v1/leases/update-scheduled-move-out` changes the scheduled move-out of a lease, which `POST /v1/leases/schedule-move-out` creates but cannot change. Only `leaseId` is required: the properties you send are changed, and the ones you omit are left as they are. A lease with no scheduled move-out is rejected with a `400`. See [Update Scheduled Move Out](#update-scheduled-move-out).
* **Preview Charges: prepay description names the billing period** — On a weekly, bi-weekly or 28-day lease, the `description` of a prepaid charge returned by `POST /v1/leases/preview-charges` now reads `"$61.00 (period rate) x 3 periods"` instead of `"$61.00 (monthly rate) x 3 months"`, because each prepaid period is one billing cycle of the lease, not a month. Monthly leases keep the existing text. Amounts are unchanged. See [Preview Charges](#preview-charges).
* **Reservations hold units back from rent** — At a facility that does not allow overbooking, a reservation now holds a unit back from every other customer on the API, as it already does in the Cubby app and on the storefront. Pricing groups on `POST /v1/pricing-groups/search` (and every expanded pricing group) carry new fields. Three of them match what the Cubby app shows: `reservationsCount`, the reservations held on the group; `allowOverbooking`, whether the facility rents units its reservations hold; and `rentableUnits`, the free units left once those reservations are held back, never below `0`. `availableUnits` is unchanged and still counts every free unit, so offer a group only while `rentableUnits` is above `0`. Both `availableTiers` and `rentableTiers` list the value-pricing tiers a customer without a reservation can rent: a tier drops out when reservations hold its free units, whether they name a unit of the tier or only the tier, and every tier drops out once `rentableUnits` is `0`. `POST /v1/pricing-groups/find-unit-for-tier` returns no unit for a group whose `rentableUnits` is `0`, or for a tier that is not in `rentableTiers`, and never returns a unit that another reservation names; a new `unavailableReason` says why whenever no unit is returned: a group or tier whose free units reservations hold (`RESERVED_OUT`), one with no free unit at all (`NO_INVENTORY`), a requested tier that is not offered (`TIER_UNAVAILABLE`), or a group whose value pricing is not approved (`VALUE_PRICING_INACTIVE`). `POST /v1/leases/create` and `POST /v1/leases/checkout` reject a rental with a `400` and the error `Pricing group is fully booked.` when the group's other reservations already claim every free unit; checkout rejects it before charging anything. The customer who holds a reservation can always convert it, whether it is matched automatically or named with `leadId`. At a facility that allows overbooking nothing changes.
* **Units Search: `reserved` field** — Unit objects now carry `reserved`, which is `true` when at least one customer holds the unit with a reservation, the same hold the Cubby manager app shows as "Reserved" in its units list. A reservation does not block a lease, so `rentability` is unchanged: a vacant, available unit that is reserved still returns `rentable: true`. Use `reserved` to hide or label held units on a storefront. The field appears on every unit object the API returns, including the `unit` expansion of `POST /v1/leases/search`, `/v1/leads/search` and `/v1/tasks/search` and the `units` expansion of `/v1/auctions/search`. See [Units Search](#units-search).
* **Leads, Leases: turn off Cubby's confirmation and receipt emails per request** — An integration that emails customers itself can stop Cubby sending the same email. `POST /v1/leads/create` accepts `sendConfirmationEmail` for reservations, `POST /v1/leases/create` and `POST /v1/leases/checkout` accept `sendConfirmationEmail` for the rental confirmation, and `POST /v1/leases/checkout` and `POST /v1/leases/make-payment` accept `sendReceiptEmail` for the payment receipt. Each defaults to `true`, which keeps today's behaviour: Cubby sends the email when the facility has it turned on. Send `false` to suppress that email for that request only; `true` never sends an email the facility has turned off. Text messages, and every other message Cubby sends, are unchanged. Requests that omit the fields behave as before.
* **Customers Search: `unitNames` on the `leases` expansion** — Customer objects returned with the `leases` expansion now also carry `unitNames`, the names of the units the customer currently occupies, taken from their active leases. Previously the expansion returned lease ids only, so showing a customer's units meant a second call to [Leases Search](#leases-search) and then to [Units Search](#units-search). The existing `leases` array is unchanged and still lists every lease, past and present. See [Customers Search](#customers-search).
* **Aged Receivables Report: `charges` expansion** — `POST /v1/reports/aged-receivables` now supports a `charges` expansion. When requested, each entry includes a `charges` array listing the unpaid charges that make up the lease's balance, with each charge's `account` (`RENT`, `FEES`, `INSURANCE`, `TAX_STATE`, etc.), `entryTime`, accrual period, original `amount`, `outstandingAmount` and aging `range`. A client can apply its own aging windows or split the balance by charge type, and the `outstandingAmount` of a lease's charges adds up to its `totalAmount` and to each of its `ranges`. The bucketed fields are returned unchanged. See [Aged Receivables Report](#aged-receivables-report).
* **Customers: `military` is always a boolean** — `military` on customer objects is now always `true` or `false`; a customer whose military status was never recorded is returned as `false` instead of `null` or leaving the field out. `POST /v1/customers/update` now leaves `military` unchanged when it is sent as `null`, the same as when it is omitted; previously an explicit `null` cleared it. To mark a customer as not military, send `false`. `POST /v1/leases/create` and `POST /v1/leads/create` record a new customer sent without `military` as `false`.
* **Facilities: billing settings** — Facility objects now carry the facility's billing settings: `billingCycle` (`MONTHLY` or `DAYS_28`), `billingOption` (`FIXED` or `FLEXIBLE`), `leaseAnniversary` (`START_DATE` or `FIRST_OF_MONTH`) and `jumpDay`. They tell you which cycle the facility's rates and lease rents are expressed in, whether a customer can choose another cycle at move-in, and how a monthly lease's first period is prorated. The fields appear on every facility object the API returns, including the `facility` / `facilities` expansions of `POST /v1/leases/search`, `/v1/units/search`, `/v1/tasks/search`, `/v1/leads/search`, `/v1/pricing-groups/search` and `/v1/facility-groups/search`. The storefront endpoint `POST /v1/storefront/facilities/search` is unchanged. See [Facilities Search](#facilities-search).
* **Leases Search: `billingCycle` field** — Lease objects now carry `billingCycle`, the cycle the customer is charged on: `WEEKLY`, `BI_WEEKLY`, `DAYS_28` or `MONTHLY`, the same values as `billingCycle` on the Rent Roll report. It is usually the facility's cycle, but a lease imported from a previous system, or one where the customer chose another cycle at move-in, can be on a different one.
* **Documentation: amounts are per facility billing cycle** — No values have changed; the documentation now says which cycle each amount is in. `monthlyRentalAmount`, `rentChangeNewRentAmount` and the coverage `premiumAmount` on Leases Search, the rates on Pricing Groups Search and `premiumAmount` on coverage levels are all per one billing cycle of the facility. For a lease on a different cycle than its facility, `monthlyRentalAmount` is therefore not the rent the customer pays per period. A customer paying $300.00 a month at a 28-day facility comes back as `27692`, the 28-day equivalent. The Rent Roll report's `monthlyRentalAmount` was already converted to the lease's cycle and still is, so the two disagree for such leases. [Billing Cycles](#billing-cycles) explains how to convert between cycles.

## September 2026

* **Leases: prepaid balance and implied paid-through date** — Lease objects now carry `prepaidBalance` and `impliedPaidThroughDate`. A payment made ahead of the lease's charges is held as prepaid balance and does not move `paidThroughDate` or `nextChargeDate` until the charges it pays post. `prepaidBalance` is that held amount, in cents. `impliedPaidThroughDate` is the date the prepaid balance covers when applied to the lease's upcoming recurring charges, and is the date to show a customer who has paid ahead. It equals `paidThroughDate` when the lease holds no prepaid balance. `prepaidBalance` appears on every lease object the API returns. `impliedPaidThroughDate` is populated only when `POST /v1/leases/search` is scoped by `leaseId` or `customerId`, like `nextChargeAmount`, and is `null` otherwise. See [Paid-through date and prepayments](#paid-through-date-and-prepayments).
* **Delinquency Exemptions: set, list, change, and cancel through the API** — Four new endpoints manage the delinquency exemption staff apply from the dashboard. An exemption pauses any combination of automated delinquency fees, overlock and gate lockout, lien eligibility, and collections messages on a lease until an end date. `POST /v1/delinquency-exemptions/create` exempts a lease. `POST /v1/delinquency-exemptions/search` lists the active exemptions of a lease, a customer, or a whole facility, so a bulk apply can be checked in one call per facility. `POST /v1/delinquency-exemptions/update` changes an existing exemption; every property but `leaseId` is optional, so a property you omit is left as it is. Both endpoints carry the exemption's `note`, the free text staff see in the app, and `search` returns it. `POST /v1/delinquency-exemptions/cancel` ends an exemption early and returns the lease to the normal delinquency flow. A lease holds one active exemption at a time: a create for a lease that already has one is rejected with a `400` and does not replace it. The endpoints are keyed by `leaseId`, because a customer can hold several leases. They are available to the Manager role, and `search` also to the Search role. See [Delinquency Exemptions](#delinquency-exemptions).
* **Leads: `MOBILE_APP` and `KIOSK` lead sources** — `source` accepts two new values, `MOBILE_APP` and `KIOSK`, for leads and rentals that come from a mobile app or an on-site kiosk. Send them on `POST /v1/leads/create`, `POST /v1/leads/update`, `POST /v1/leases/create` and `POST /v1/leases/checkout` in place of `OTHER` with a `customSource`. `POST /v1/leads/search` and the `leads` expansion of `POST /v1/customers/search` return them like any other source. Existing leads keep their current `source` and `customSource`, and `OTHER` with a `customSource` still works.
* **Products Search** — New endpoint `POST /v1/products/search`. Returns the merchandise a facility sells: every active product assigned to the facility with a price above zero, with `productId`, `name`, `category`, the facility's `unitPrice` in cents, whether stock is `tracked`, and the current `quantity` for tracked products. Quantity is informational — it may be zero or negative, and the API neither hides nor blocks out-of-stock products. Available to the `Manager` and `Search` roles.
* **Get Move-In Charges: merchandise line items** — `POST /v1/leases/get-move-in-charges` accepts an optional `products` array of `{ productId, quantity }`. Each product is returned as an additional entry in `charges` with `type` `RETAIL_SALES`, the product's `displayName`, `productId`, `quantity`, `unitPrice` and line `amount`; `subtotal`, `tax` and `total` include the merchandise and its sales tax. A repeated product, or a cart of more than 2,000 units in total, returns a `400`; a product that is unknown, archived, priced at zero or not sold at the unit's facility returns a `404`, naming it. Requests without `products` are unchanged.
* **Checkout: merchandise sold with the lease** — `POST /v1/leases/checkout` accepts the same `products` array and charges the lease move-in and the merchandise as one payment; `payment.amount` must equal the `get-move-in-charges` total including merchandise. A checkout that includes merchandise produces a payment in the new `Lease/Merch` category. Merchandise is a sale, not a charge on the lease: it does not appear in `POST /v1/ledgers/search`, and it is reported under retail sales and inventory in Cubby. Until item-level refunds ship, a `Lease/Merch` payment can only be refunded in full, from the Cubby app. `POST /v1/leases/create` does not accept `products` and returns a `400` if it is sent.
* **Lease Compliance: other documents** — `POST /v1/leases/get-compliances` and the `compliance` expansion on `POST /v1/leases/search` now return an `otherDocuments` array next to `documents`, listing each of the lease's other documents with its `name` and `status`. These are documents outside the four compliance types — the terms paired with an optional upgrade, or a document staff added to the rental — so an integration that sells an upgrade can confirm the customer signed its terms. Archived documents are not listed. `documents` is unchanged and still carries exactly the four types. Relatedly, an upsell passed in `upsellFeeIds` of `POST /v1/leases/create` or `POST /v1/leases/checkout` now attaches its terms to the lease for signature when the operator has paired a document with it; the lease is created and billed as before whether or not the document is signed.
* **Tasks: editable through the API** — `POST /v1/tasks/update` edits an existing task: its title, description, due date, the customer or unit it is attached to, and whether it is completed or archived. Every property but `taskId` is optional and independent — omit one to leave it as it is, send it as `null` to clear it — so a client that writes a whole open task object back is safe. A task stays at the facility it was created in, and its assignees, attachments, team assignments and repeat settings are preserved. A task must pass back through `OPEN` to move between the two terminal statuses — see [Task Status](#task-status).
* **Tasks: addressable by ID** — `POST /v1/tasks/create` now returns a `data` object carrying `taskId`, and `POST /v1/tasks/search` accepts `taskId` as a scope returning just that task. Together they let a client create a task and then update or re-read it without searching a facility and matching on title. The `status` field of the create response is unchanged, so a client that only reads that is unaffected; `taskId` is exclusive with the other search scopes, as they are with each other.
* **Tasks: incremental sync** — Task objects now carry `createdAt` and `updatedAt`, and `POST /v1/tasks/search` accepts the strict `updatedAfter` / `updatedBefore` UTC bounds already available on Leases, Leads and Customers Search. Passing the `updatedAt` from your previous response as `updatedAfter` on the next poll returns only the tasks that changed since, instead of re-reading every task in a facility to find the ones that moved.
* **Enable AutoPay: the payment method must match the facility's provider** — `POST /v1/leases/enable-auto-pay` accepted any of the customer's saved payment methods, including one held at a payment provider the lease's facility no longer uses. AutoPay was enrolled and then failed silently on every charge date, because a charge is rejected when the method's provider is not the facility's active one. Such a request is now rejected with a `400` at enrolment instead. This affects only methods the facility could never have charged; a method saved for the facility's current provider is unchanged. A facility that has moved between providers keeps the old provider's tokens on the customer, so an integration holding a `paymentMethodId` from before the move should re-read [Payment Methods Search](#payment-methods-search) and pick a method whose new `paymentServiceProvider` matches the facility.
* **Payment Methods: `paymentServiceProvider` on saved methods** — payment methods returned by `POST /v1/payment-methods/search` now carry a `paymentServiceProvider` field (`STRIPE`, `PAYABLI` or `DEMO`), naming the payment gateway that holds the method's token. A method can only be charged at a facility running on the same provider, and a facility that has moved between providers leaves the old provider's tokens on the customer — charging one of those fails with a `400`. The field is what lets a caller tell them apart; the search itself still returns every saved method, as before.
* **Leads Search: `reservedAt` set on leads created as reservations** — a lead created directly as a reservation, through `POST /v1/leads/create`, the Cubby app, the voice agent or an import, returned `reservedAt: null` even while its `status` read `RESERVATION`. It now reports the moment the hold opened, which is the lead's `createdAt`. Leads promoted into `RESERVATION` are unchanged, except that one re-reserved after a downgrade now reports its most recent promotion rather than its creation date. `reservedAt` on the `leads` expansion of `POST /v1/customers/search` changes the same way.
* **Leads Search: `unqualifiedAt` set on archived reservations** — archiving a lead out of `RESERVATION` records a cancellation rather than a plain archive, and `unqualifiedAt` read only the plain archive unless the lead came from the storefront reservation form. A reservation archived on any other origin — the Cubby app, `POST /v1/leads/create`, the voice agent — returned `null`, as did a storefront-form lead downgraded to a plain lead before being archived. Both now report when the lead was archived. A lead archived more than once, from a reservation on one occasion and from a plain status on another, reports the later of the two rather than whichever its origin selected. `unqualifiedAt` on the `leads` expansion of `POST /v1/customers/search` changes the same way.
* **Pricing Groups Search: `availableTiers` now reads unit assignments** — `availableTiers` on `POST /v1/pricing-groups/search` used to be derived from the number of free units alone: one free unit meant `LOWEST`, two meant `MEDIUM` as well, three meant all of them. It now reports the tiers a customer can actually buy, from the tier each unit is assigned to. A tier is offered when it holds a free unit, or when it can borrow one from a neighbouring tier under the fill setting on the group's value pricing strategy. Expect fewer tiers than before for some groups, because a tier with no free unit and no neighbour to borrow from is no longer listed. The field continues to appear only for a group whose `valuePricingStatus` is `APPROVED`.
* **Pricing Groups Search: `valuePricingStatus` now reports tier assignment** — the status used to read the old per-group unit ranking, so `APPROVED` meant every active unit was ranked. It now reads the tier each unit is assigned to: `REVIEW_REQUIRED` means at least one active unit has no tier, and `APPROVED` means every one of them has. Value pricing runs only on an `APPROVED` group, so a single unassigned unit turns tier pricing off for that group and it sells at its single rate until the assignment is finished.
* **Units Search: `valuePricingTier` field** — Unit objects in `/v1/units/search` now carry a `valuePricingTier` of `LOWEST`, `MEDIUM` or `HIGHEST`, saying which value pricing tier the unit itself belongs to. It is `null` for a unit in a pricing group that does not use value pricing, and for one an operator has not assigned to a tier yet. The field reports what the unit is, not what any past rental was sold as: where a tier had nothing vacant, Cubby can offer a unit from a neighbouring tier at the offered tier's price, and that sale does not change the unit's own tier.
* **Checkout Component: `unit-id` attribute** — `<cubby-checkout>` now accepts a `unit-id` attribute naming the exact unit to rent, instead of letting Cubby assign one from the pricing group. The pricing group is derived from the unit, so `unit-id` alone is sufficient; supplying it alongside `pricing-groups` is accepted as long as the unit belongs to that group. A unit that has been rented by the time the customer checks out fails with the new response code `7503` rather than silently substituting another unit. For a pricing group with value pricing approved, a named unit is charged the tier its ranking gives it, and any `selectedValueTier` sent alongside `unit-id` is ignored. The supported way to pick a `unit-id` is `POST /v1/pricing-groups/find-unit-for-tier`, so the tier you advertise is the tier charged. A unit's tier can change as its neighbours are rented or returned; if it changes between the price shown and the payment, the checkout fails with `7501` and the client should re-quote. Omitting `unit-id` leaves the existing behaviour unchanged.
* **Lock Search: `where` wrapper accepted** — `POST /v1/locks/search` now takes the standard `where` wrapper: `{"where": {"organizationId": "org_..."}}`. It previously read its two scopes only from the top level of the request body, unlike every other search endpoint, and rejected the wrapper with a `403` — so a caller following this documentation received no results whatever their permissions. The top-level form continues to work — there is no plan to remove it, and when both are present the wrapper wins — but it is now **deprecated**, and new integrations should send the wrapper. `leaseId` is also now documented as the second scope; it was always accepted. Exactly one of the two must be supplied, and supplying none or both is rejected with a `403`.
* **Locks: `lockId` supersedes `id`** — `POST /v1/locks/search` and `POST /v1/locks/register` now return `lockId`, the name a lock's identifier already carries on the request side of Disable, Attach, Return and Transfer, so a lock can be passed between those endpoints without renaming the field. Both continue to return `id` alongside it with the same value; `id` is now **deprecated**, with no plan to remove it, and new integrations should read `lockId`. [Lock Identifiers](#lock-identifiers) covers which endpoints produce and consume a lock's ID. `status` and `disabledReason` are unchanged on the wire.
* **Facilities: `enabled` field** — Facility objects now carry an `enabled` boolean saying whether the facility is live in Cubby. A facility is disabled while it is being set up and enabled when it goes live, so a client migrating a portfolio in stages can tell which facilities Cubby is already managing from those still running on a previous system, without tracking the cutover schedule out of band. Disabled facilities were already returned by the API and still are — the field reports their state rather than hiding them. The field appears on every facility object the API returns, including the `facility` / `facilities` expansions of `POST /v1/leases/search`, `/v1/units/search`, `/v1/tasks/search`, `/v1/leads/search`, `/v1/pricing-groups/search` and `/v1/facility-groups/search`. The storefront endpoint `POST /v1/storefront/facilities/search` is unchanged.
* **Leases: a customer's reservation is converted by their move-in** — `POST /v1/leases/create` and `POST /v1/leases/checkout` now convert the reservation the customer holds for the unit being leased, instead of skipping it and minting a second lead. Previously the reservation was left open with no unit alongside a duplicate converted lead, which inflated the customer's open-lead count, split source attribution, and kept the reservation on its expiry reminder schedule — so a customer who had already moved in could still receive "your reservation expires soon" and then a cancellation notice. No client change is needed. The reservation is matched ahead of any plain open lead, because a customer usually enquires before reserving and the general match takes the earliest record. Only a reservation for the same facility and pricing group as the unit being leased is matched, and only one pinned to that unit or to no unit at all — use `leadId` to convert one held against a different unit or group.
* **Leases: name the lead to convert with `leadId`** — `POST /v1/leases/create` and `POST /v1/leases/checkout` accept an optional `leadId`. When supplied it replaces the match-by-shape entirely: that lead is converted even when its pricing group or unit differs from the one being leased, and it is repinned to the leased unit. Any open lead converts, a `RESERVATION` included. The lead must belong to the same facility, or to no facility yet - divergence is allowed on the pricing group and unit only. Rejected with a `400` if the lead is already converted, is marked as a duplicate, belongs to a customer other than `customerId`, is pinned to another facility, or is combined with a new `customer` object.
* **Leads Update: reservations editable** — `POST /v1/leads/update` no longer rejects reservation-backed leads outright. Their fields — coverage, discounts, unit, pricing group, rate, target move-in date — can now be changed, matching what staff can already do in the Cubby app; a reservation keeps requiring a pricing group and a target move-in date, and its rate quote is kept in step. Moving a reservation to a different unit or pricing group re-checks availability the way creating one does, so it cannot be parked on a unit another reservation holds or in a fully booked group unless the facility allows overbooking. Changing a reservation's `status` through this endpoint is still rejected, because leaving `RESERVATION` cancels the hold and requires a cancellation reason this endpoint has no field for; sending the status it already has is accepted, so a client that writes back a whole lead object is unaffected.
* **Customers: communication preferences readable** — `POST /v1/customers/search` now returns a `communicationPreferences` object on every customer, containing an `sms` and an `email` object. Each carries `marketing` (accepts promotions), `suppressed` (has asked, or been marked, to receive no automated messages), and `suppressionReason` (`OPTED_OUT` or `UNDELIVERABLE`) explaining why a channel is suppressed. Together `marketing` and `suppressed` express the customer's full recorded preference on that channel, which Cubby's automated messaging honours apart from required notices and messages a facility sends through its own workflows. No expansion is required, though the object is PII and is skipped for keys without PII access. The same object now also appears on every customer object returned by an expansion: the `customer` expansions of `POST /v1/leases/search`, `POST /v1/leads/search` and `POST /v1/tasks/search`, and the `winningBidders` expansion of `POST /v1/auctions/search`.
* **Leads Create: response** — `POST /v1/leads/create` returns `leadId` and `customerId` in its `data` object. `leadId` is the id [Leads Update](#leads-update) takes and the one `POST /v1/leases/create` and `POST /v1/leases/checkout` accept as `leadId`. `customerId` echoes the request when one was supplied; when the lead was created from a `customer` object it is the newly created customer's id.

## August 2026

* **Documentation: Payabli tokenization fix** — The [Generating a Payment Token](#generating-a-payment-token) guide previously instructed Payabli integrators to create a Basis Theory *token intent* (`bt.tokenIntents.create`). This was incorrect: the Cubby API only accepts plain Basis Theory tokens, and a token-intent ID fails when the payment is processed. The guide now shows `bt.tokens.create`. If you followed the previous instructions, switch to plain tokens.
* **Checkout: ACH / ACSS direct debit** — The `payment` object of `POST /v1/leases/checkout` now accepts `methodType` `ACH` (USD facilities) and `ACSS` (Stripe-backed CAD facilities) alongside the existing `CREDIT_CARD`. Direct-debit requests supply `achAccountType`, `achAccountHolder`, and `achAccountLastFour` (or the `acss*` equivalents) instead of the card fields — the same fields as [Create Payment Method](#create-payment-method). With `enableAutoPay`, the bank account is saved and enrolled in AutoPay just like a card. Direct-debit payments settle asynchronously: `paymentSuccess: true` means the debit was accepted for processing, and it can still be returned later. Existing card integrations are unaffected.
* **Documentation: bank-account tokenization** — [Generating a Payment Token](#generating-a-payment-token) previously covered credit cards only. It now also shows how to tokenize a bank account on each gateway: `us_bank_account` and `acss_debit` payment methods on Stripe, and `bank` tokens on Payabli.
* **Leases: discount eligibility enforced** — `POST /v1/leases/create`, `POST /v1/leases/checkout` and `POST /v1/leases/get-move-in-charges` now reject a `discounts` entry that could not have been offered for the unit: not assigned to the unit's pricing group, or occupancy-percentage or available-units restriction not currently satisfied. The response is a `400` naming the offending discount. A repeated discount id is applied once rather than stacked. Channel visibility is not part of this check: a `CUBBY_ONLY` program assigned to the unit's pricing group is still accepted, and `availableDiscounts` on `POST /v1/pricing-groups/search` still lists it. Filtering on visibility is left to the client, which can read it per pricing group from `pricingGroups[].visibility` on `POST /v1/discounts/search` or on the `discounts` expansion of `POST /v1/pricing-groups/search`. Lead endpoints are unchanged.
* **Pricing Groups Search: assignment visibility on expanded discounts** — Discount objects returned by the `discounts` expansion on `POST /v1/pricing-groups/search` now carry the same `pricingGroups` array as `POST /v1/discounts/search`: every pricing group the discount is assigned to, each with the `visibility` (`ALL` or `CUBBY_ONLY`) configured for that pairing. A client that honours the "Cubby only" channel can read visibility from the same response that lists a pricing group's discounts, instead of one `discounts/search` call per pricing group.
* **Payments Search: `leaseId` filter** — `POST /v1/payments/search` now accepts `leaseId` as a search scope, returning every payment applied to that lease including imported history from a previous management system, alongside the attempts against it that never settled (a `DECLINED` or `FAILED` card, for instance). Because a customer renting several units can settle them in one transaction, a payment belongs to every lease it paid: the same `paymentId` can be returned for more than one `leaseId`, and `amount` remains the full transaction amount rather than the portion applied to the lease searched for. Exactly one of `facilityId`, `customerId`, or `leaseId` must be supplied. Unlike a `facilityId` search, a `leaseId` search does not fall back to a one-month window when the date bounds are omitted.
* **Rent Roll Report: `lastRentChangeDate` field** — Entries in `POST /v1/reports/rent-roll` now include a `lastRentChangeDate` field, the date of the tenant's last completed rent change (omitted if the rent has never changed).
* **Rent Roll Report: `effectiveRate` field** — Entries in `POST /v1/reports/rent-roll` now include an `effectiveRate` field, the net rent for the unit in cents (rent less discounts and waived rent) charged for the current billing period.
* **Managers Search: `phone` filter normalised to E.164** — The `phone` filter on `POST /v1/managers/search` is now normalised to E.164 and matched exactly, so a full number in any common spelling (`555-555-5555`, `(555) 555-5555`, `+15555555555`) matches the same manager. A value that is not a full phone number is now rejected with a `400`, and partial-number search is not supported on this filter. (`customers/search` is unchanged: its `phone` remains a partial match.)

## July 2026

* **Rent Roll Report: `credit` field** — Entries in `POST /v1/reports/rent-roll` now include a `credit` field, the tenant's available credit balance for the unit in cents.
* **Checkout: save card & enable AutoPay** — `POST /v1/leases/checkout` accepts an optional `enableAutoPay` flag. When set, a successful payment also saves the card supplied in `payment` to the customer as a reusable payment method and enrols the new lease in AutoPay using that card; when omitted, the card is charged but not saved. The response gains `paymentMethodId` (the ID of the saved method, `null` when AutoPay was not requested or the save did not succeed) and an `autoPayEnabled` boolean — so integrators can confirm each outcome independently of the payment result; `paymentFailureInfo` remains reserved for payment failures.
* **Pricing Groups: value-pricing tiers** — `POST /v1/pricing-groups/search` now returns `valuePricingStatus` (`NOT_CONFIGURED`, `REVIEW_REQUIRED`, or `APPROVED`) on every pricing group, plus an `availableTiers` array on each `APPROVED` group — the subset of `LOWEST`, `MEDIUM`, `HIGHEST` currently offered, based on how many units are available. New endpoint `POST /v1/pricing-groups/find-unit-for-tier` resolves a selected tier to the concrete unit a renter would be assigned, using the same ranking the storefront applies.
* **Leads Update** — New endpoint `POST /v1/leads/update`. Modifies an existing lead's unit, pricing group, coverage, discounts, rate, status, source, and target move-in date: omitted fields are left unchanged and an explicit `null` clears the value. Validation matches the staff UI (valid unit/coverage for the facility, discounts available for the pricing group, `customRate` required when setting `rateType` to `CUSTOM_RATE`). To stay predictable, update does not perform reservation transitions. _(Superseded September 2026: reservation-backed leads are now editable; only their `status` stays off-limits.)_
* **Leads Search: `origin` and lifecycle timestamps** — `POST /v1/leads/search` now returns an `origin` field describing how the lead was created (`MANAGER`, `API`, `AI_VOICE_AGENT`, `CONTACT_FORM`, `WAITLIST_FORM`, `RESERVATION_FORM`, `WEBSITE_CHECKOUT`, `RESERVED_CHECKOUT`, `ABANDONED_CHECKOUT`, or `FAILED_CHECKOUT`), plus four lifecycle fields: `reservedAt`, `convertedAt`, and `unqualifiedAt` (ISO-8601 UTC timestamps, `null` until the lead reaches that state) and `leaseMoveInDate` (`YYYY-MM-DD`, the start date of the lease created from the lead, or `null`).
* **Leads: coverage / discounts / custom rate** — `POST /v1/leads/create` now accepts `coverageLevelId`, `discounts`, `rateType`, and `customRate` (alongside the existing `unitId`), and `POST /v1/leads/search` returns `coverageType`, `coverageLevelId`, `discounts`, `rateType`, and `customRate` on every lead — including assignments staff set in the Cubby app. The `discounts` array is now populated on lead objects wherever they appear — including the `leads` expansion of `POST /v1/customers/search` (previously omitted there).
* **Communication preferences** — `POST /v1/customers/update`, `POST /v1/leads/create`, `POST /v1/leases/create`, and `POST /v1/leases/checkout` now accept an optional `communicationPreferences` object with per-channel marketing opt-in flags (`smsMarketing`, `emailMarketing`). On the create/checkout endpoints it lives inside the `customer` object. Each flag is optional — `true` opts the channel in to promotions, `false` restricts it to transactional messages, and an omitted flag leaves that channel unchanged.

## June 2026

* **Facility Groups Search** — New endpoint `POST /v1/facility-groups/search`, searchable by `facilityGroupId` or `organizationId`. Each group always carries a `facilityIds` array; a `facilities` expansion adds a top-level array of the full member facility objects. `POST /v1/facilities/search` now also accepts a `facilityGroupId` filter, always returns a `facilityGroupIds` array on each facility, and supports a `facilityGroups` expansion that adds a top-level array of the related facility groups.
* **Discounts: `pricingGroups` field** — Discount objects in `POST /v1/discounts/search` now include a `pricingGroups` array listing every pricing group the discount applies to, with `pricingGroupId`, `name`, and `visibility` (`ALL` or `CUBBY_ONLY`). Visibility is configured per discount-and-pricing-group pairing.
* **Discounts: `applicationPercentage` field** — Discount objects in `POST /v1/discounts/search` (and lease discounts) now include `applicationPercentage` for `PERCENT_DEDUCTED` discounts, expressing the percentage directly (e.g. `10` for 10%). For backward compatibility these discounts continue to populate `applicationAmount` with the percentage scaled by 100 (10% → `1000`). **That `applicationAmount` value for percentage discounts is deprecated and scheduled for removal in mid-July 2026**
* **Get Upsells** — New endpoint `POST /v1/leases/get-upsells`. Returns the optional upsell (upgrade) recurring fees available for a unit. Opt into an upsell at move-in by passing its `feeId` in the `upsellFeeIds` array of `POST /v1/leases/get-move-in-charges`, `POST /v1/leases/create`, or `POST /v1/leases/checkout`.
* **Facilities Search: `schedules` expansion** — `POST /v1/facilities/search` now supports a `schedules` expansion. When requested, each facility object includes a `schedules` array describing the facility's configured schedules (office hours, phone support, etc.).
* **Facilities Search: `timeZone` field** — The facility object in `POST /v1/facilities/search` now includes a `timeZone` field containing the facility's IANA time zone identifier (e.g. `America/New_York`).
* **Units Search: `legacyId` field** — Unit objects in `POST /v1/units/search` now include a `legacyId` field containing the original unit ID from the source management software (e.g. SiteLink), preserved during import so partners can re-map their unit references after a migration. `null` for units not created via import.

## May 2026

* **Merchant Services Disbursements Report** — New endpoint `POST /v1/reports/merchant-services-disbursements` for retrieving batch settlement and transaction details from configured payment providers.
* **Value Pricing Strategies Search** — New endpoint `POST /v1/value-pricing-strategies/search`. `POST /v1/pricing-groups/search` now also returns `valuePricingStrategyId` on each pricing group with a strategy assigned, plus a top-level `valuePricingStrategies` array when the `valuePricingStrategies` expansion is requested.
* **Leases, Leads, Customers Search: `createdAt` / `updatedAt` timestamps** — `createdAt` and `updatedAt` UTC timestamps are now included on objects returned by `POST /v1/leases/search`, `POST /v1/leads/search`, and `POST /v1/customers/search`.
* **Search endpoints: `updatedAfter` / `updatedBefore` filters** — Strict (exclusive) UTC timestamp filters `updatedAfter` and `updatedBefore` added to `/v1/leases/search`, `/v1/leads/search`, and `/v1/customers/search`. Designed as incremental-sync cursors: passing the `updatedAt` from your previous response as `updatedAfter` on the next poll excludes the boundary record.
* **Leases Search: `activeOnOrAfter` / `activeOnOrBefore` filter fix** — These inclusive date filters now apply consistently across all code paths in `/v1/leases/search`.
* **Aged Receivables Report: optional `throughDate` parameter** — `POST /v1/reports/aged-receivables` now accepts an optional `throughDate`. When supplied, aging buckets are computed as of the end of that date, enabling historical snapshots. Defaults to the facility's current date.
* **Get Documents Link** — New endpoint `POST /v1/leases/get-documents-link`. Returns a `documentsLink` URL pointing to the tenant portal page where the tenant can view, manage, and sign lease documents.
* **Documentation: roles and permissions** — New section documenting the `Manager`, `Search`, and `Storefront` API key roles with per-resource access tables.

## April 2026

* **Checkout** — New endpoint `POST /v1/leases/checkout`. Creates a lease and collects the first payment atomically. Accepts all `Create Lease` fields plus a required `payment` object (`amount`, billing address, `methodType`, and gateway token). On payment decline the lease is rolled back; the response includes `paymentSuccess`, `paymentTransactionId`, and `paymentFailureInfo`.
* **Auctions: `leaseConfigurationId` field** — `leaseConfigurationId` added to auction-create requests and auction-search responses, linking an auction to the lease configuration (agreement template) assigned to the pricing group.

## March 2026

* **Leases Search: `scheduledMoveOut` field** — Lease objects in `/v1/leases/search` now include a `scheduledMoveOut` object when a move-out is scheduled: `moveOutDate`, `noticeGivenDate`, `moveOutReason`, `customReason`, and `moveOutTime`.
* **Leads Create: facility-level token support** — `POST /v1/leads/create` now accepts a `facilityId` in place of `organizationId` when using a facility-scoped API token.

## February 2026

* **AutoPay Enable / Disable** — New endpoints `POST /v1/leases/enable-auto-pay` and `POST /v1/leases/disable-auto-pay`. `enable-auto-pay` requires `leaseId` and `paymentMethodId`; `disable-auto-pay` requires `leaseId` only. Lease objects in `/v1/leases/search` now include `autoPayPaymentMethodId`.
* **Leases Search: `coverageChange` field** — Lease objects now include a `coverageChange` object showing the next scheduled coverage change: `coverageType`, `startDate`, `coverageLevelId`, `premiumAmount`, and `coverageAmount`.
* **Lease Compliance** — New endpoints `POST /v1/leases/get-compliances` and a `compliance` expansion on `/v1/leases/search`. Returns per-lease compliance status for each required document type (`LEASE_AGREEMENT`, `COVERAGE`, `IDENTITY`, `VEHICLE`) with statuses `NOT_REQUIRED`, `INCOMPLETE`, `PENDING_APPROVAL`, `SIGNATURE_NEEDED`, `REJECTED`, or `APPROVED`.
* **Accrual General Ledger Report** — New endpoint `POST /v1/reports/general-ledger/accrual`. Returns journal entry line items with `debit`/`credit` amounts, `account`, `taxCategory`, `taxExempt`, `explanation`, and GL mapping fields. Requires `facilityId`, `startDate`, and `reportRelativeDuration`.
* **Ledger Search: `paymentTime` field** — `paymentTime` UTC timestamp added to charge entries in `/v1/ledgers/search`, indicating when the charge was fully paid.
* **Pricing Groups Change Rates: `strikethroughRate` field** — `strikethroughRate` added as an optional property on `POST /v1/pricing-groups/change-rates`. Setting it to `null` removes the strikethrough price; it only displays on the storefront when greater than the web rate.
* **Facilities Search: additional fields** — `internalName`, `organizationId`, `longitude`, `latitude`, and `paymentServiceProvider` (`STRIPE` or `PAYABLI`) added to facility objects in `/v1/facilities/search`.
* **Units Search: `walkthroughOrder` field** — `walkthroughOrder` integer added to unit objects in `/v1/units/search`.

## January 2026

* **Leads Search** — New endpoint `POST /v1/leads/search`. Filters by `organizationId`, `facilityId`, `customerId`, `pricingGroupId`, `unitId`, or `leadId`. Supports `facility`, `unit`, `pricingGroup`, and `customer` expansions.
* **Rent Roll Report** — New endpoint `POST /v1/reports/rent-roll`. Returns a per-unit snapshot including `monthlyRentalAmount`, `rentVarianceAmount`, `totalDue`, `deposit`, `prepaid`, `moveInDate`, `paidThroughDate`, `autoPayEnabled`, overlock status, scheduled rent-change fields, and customer contact details. Requires `facilityIds` and `throughDate`.
* **Payment Methods Create** — New endpoint `POST /v1/payment-methods/create`. Accepts a gateway `token` and `methodType` (`CREDIT_CARD`, `ACH`, or `ACSS`) with method-specific fields (card brand, expiration, last four, holder; ACH/ACSS account type, holder, last four).
* **Units Set Rentability** — New endpoint `POST /v1/units/set-rentability`. Sets a unit's `rentable` boolean; when `false`, requires `unrentableReason` (`REPAIRS_REQUIRED`, `CLEANING_REQUIRED`, `UNDER_RENOVATION`, `USED_BY_FACILITY`, `OTHER`) and an optional `unrentableReasonNote`.

## December 2025

* **Aged Receivables Report** — New endpoint `POST /v1/reports/aged-receivables`. Returns per-lease aging buckets (`RANGE_0_30`, `RANGE_30_60`, `RANGE_60_90`, `RANGE_90_120`, `RANGE_120_PLUS`) for one or more facilities.
* **Ledger Search: `waive` flag** — `waive` boolean added to charge entries in `/v1/ledgers/search`, indicating whether the charge has been waived.
* **Pricing Groups Change Rates** — New endpoint `POST /v1/pricing-groups/change-rates`. Bulk-updates `standardRate` and/or `webRate` for one or more pricing groups by `pricingGroupId`.
* **Customers Search: `companyName` field** — `companyName` added to customer objects returned by `/v1/customers/search` and other endpoints that embed customer data.

## November 2025

* **Change Rents** — New endpoints for scheduling and applying rent changes on leases.
* **Notes Search / Create** — New endpoints `POST /v1/notes/search` and `POST /v1/notes/create`.
* **General Ledger Cash Report: GL mapping fields** — `mappedGlAccount` and `mappedGlAccountNumber` added to line items in `POST /v1/reports/general-ledger/cash` when a GL mapping is configured for the facility.

## October 2025

* **Leases Search: `pricingGroup` expansion** — The `expansions` array on `/v1/leases/search` now supports `pricingGroup`, returning the pricing group object alongside each lease.

## September 2025

* **Lock Transfer** — New endpoint `POST /v1/locks/transfer`. Transfers a lock to a different facility within the same organization. The lock must not be currently attached to a unit.

## December 2024

* **Pricing Groups Search** — New endpoint `POST /v1/pricing-groups/search`. Returns storefront-visible pricing groups by `facilityId` or `pricingGroupId`, including standard rate, web rate, `strikethroughRate`, dimensions, features, and an optional `discounts` expansion.
* **Payments Search** — New endpoint `POST /v1/payments/search`. Filters by `facilityId` or `customerId`, with optional `paymentDateOnOrAfter` / `paymentDateOnOrBefore` date range filters.

# Operator API

## Access Codes

- [Access Codes Search](#access-codes-search)
- [Check Access Code](#check-access-code)

### Access Codes Search

`POST /v1/access-codes/search`

> Request Body — access-codes/search

```json-doc
{
  "where": {
    "facilityId": "fac_<ID>",
    "customerId": "cust_<ID>"
  }
}
```

> Response Body — access-codes/search

```json-doc
{
  "status": 200,
  "data": {
    "accessCodes": [
      {
        "code": "1575",
        "facilityId": "fac_C7bSZyPT6fp",
        "enabled": true,
        "customerId": "cust_K2kybwxRz9L",
        "disabledReasons": [],
        "accessGroups": [
          {
            "unitId": "unit_GfNkzV4itfk",
            "keypadZone": {
              "id": "kz_F4mQx2LpT8c",
              "name": "Main area"
            },
            "accessTimeZone": {
              "id": "atz_H7nRw3KdV5b",
              "externalId": "8",
              "name": "24 Hour Access"
            }
          }
        ]
      },
      {
        "code": "8302",
        "facilityId": "fac_C7bSZyPT6fp",
        "enabled": false,
        "customerId": "cust_P7dmwqLs4Na",
        "disabledReasons": ["BALANCE_UNPAID", "LEASE_NOT_SIGNED"],
        "accessGroups": [
          {
            "unitId": "unit_Qw8RtY2uLp4",
            "keypadZone": null,
            "accessTimeZone": {
              "id": "atz_M2cTy9XeJ4s",
              "externalId": "1",
              "name": "Standard Access"
            }
          }
        ]
      },
      {/* ... */}
    ]
  }
}
```

Search for access codes by facility or customer

### Required Properties
* `facilityId` - the ID of the facility to search for access codes

### Optional Properties
* `customerId` - limits results to the access codes of this customer

### Response Parameters
* `code` - the code the holder enters at the keypad
* `facilityId` - the ID of the facility the code belongs to
* `enabled` - `true` when the code gives gate access, `false` when it is disabled
* `customerId` - the ID of the customer the code belongs to. `null` on a vendor's code
* `disabledReasons` - why the code is disabled. The list is empty when `enabled` is `true`. A code can be disabled for
  several reasons at once. Possible values:

| Value | Meaning |
|-------|---------|
| `HARD_LOCKOUT` | Staff locked the customer out of the facility. Only staff can lift the lockout. |
| `BALANCE_UNPAID` | The customer has an unpaid balance that blocks gate access, such as a unit in gate lockout or a first payment that hasn't been made. |
| `LEASE_NOT_SIGNED` | The facility requires a signed lease for gate access, and the customer hasn't signed one. |
| `MOVE_IN_DATE_NOT_REACHED` | The move-in date of every lease the customer has at the facility is still in the future. |
| `NEW_CODE_NOT_ACTIVATED` | The code hasn't been turned on since it was created. A manager has to turn it on. |
| `OTHER` | The code is disabled for a reason not listed above, such as a manager turning it off. A disabled vendor code always has this value. Always appears alone. |

New values may be added. Treat a value you don't recognize as `OTHER`.

* `accessGroups` - the keypad zones and access time zones the code is assigned to in Cubby, whether or not the code
  is enabled. There is one group for each unit the customer rents at the facility. A unit with neither a keypad zone
  nor an access time zone has no group. Each group has:
    * `unitId` - the unit the group belongs to. It is `null` when staff set the keypad zone or access time zone on
      the access code and no unit of the customer takes it, as on a vendor's code
    * `keypadZone` - the keypad zone of the unit, or the one staff set on this access code in its place. `null` when
      none is set
    * `accessTimeZone` - the access time zone of the unit, or the one staff set on this access code in its place.
      `null` when none is set

  A keypad zone and an access time zone have:
    * `id` - a stable ID, which stays the same when staff rename it
    * `name` - the name staff gave it in Cubby
    * `externalId` - on an access time zone only: the ID of the same schedule in the gate system, which staff enter
      in Cubby as its External ID. If you operate the gate system, staff can enter your ID there and you can match
      on it

  What a keypad zone and an access time zone stand for depends on the gate system. On most, the keypad zone is an
  area of the facility and the access time zone is the hours of access. On some, the keypad zone is the access level
  and there is no access time zone.

The `accessCode` expansion of [Leases Search](#leases-search) returns the same access code objects.

### Check Access Code

`POST /v1/access-codes/check`

> Request Body — access-codes/check

```json-doc
{
  "facilityId": "fac_<ID>",
  "code": "1575"
}
```

> Response Body — access-codes/check

```json-doc
{
  "status": 200,
  "data": {
    "accessAllowed": true,
    "message": "Access allowed"
  }
}
```

Check if an access code is valid for a facility

### Required Properties
* `facilityId` - the ID of the facility to check the access code against
* `code` - the access code to check

### Response Parameters
* `accessAllowed` - a boolean indicating if the access code is valid
* `message` - a message indicating the result of the check; examples include `"Access allowed"`, `"Code not found"`, and
  `"Code disabled"`


## Access Logs

- [Access Logs Create](#access-logs-create)

### Access Logs Create

`POST /v1/access-logs/create`

> Request Body — access-logs/create

```json-doc
{
  "facilityId": "fac_<ID>",
  "entries": [
    {
      "occurredAt": "2026-12-20T23:30:00Z",
      "code": "1575",
      "gate": "Front gate",
      "result": "GRANTED"
    },
    {
      "occurredAt": "2026-12-21T00:05:12Z",
      "code": "9999",
      "gate": "Exit keypad",
      "result": "DENIED",
      "reason": "OUTSIDE_OF_HOURS"
    }
  ]
}
```

> Response Body — access-logs/create

```json-doc
{
  "status": 200,
  "data": {
    "created": 2
  }
}
```

Stores gate access log entries from your own gate system. The facility's gate system must be set up in Cubby as Custom
Solution. Stored entries show in Cubby like those of any connected gate: in the gate access logs and in the customer's
activity.

Each entry is stored for the customer or vendor who holds its `code` at the facility when you send it. If nobody holds
the code, the entry is stored without a customer or vendor, and a denied one shows as an unknown code, whatever its
`reason`.

A request can safely be sent again: an entry with the same `occurredAt`, `code`, `gate` and `result` as a stored one is
ignored. If two requests with the same entry run at the same time, one can be rejected with a `400` and store nothing.
Send it again to store its other entries. Stored entries cannot be changed or deleted through the API.

### Required Properties
* `facilityId` - the ID of the facility the entries happened at
* `entries` - the entries to store, from 1 to 500 per request. Each entry has:
  * `occurredAt` - when the entry happened, as an ISO-8601 UTC timestamp (e.g. `2026-12-20T23:30:00Z`), at most 5
    minutes in the future. A UTC offset in place of `Z`, such as `2026-12-20T18:30:00-05:00`, is also accepted. Send it
    at least to the second, or repeated attempts with the same code are stored as one
  * `code` - the access code entered at the gate, with any leading zeros, at most 255 characters
  * `gate` - the name of the gate or keypad, at most 255 characters
  * `result` - `GRANTED` when the gate let the person through, `DENIED` when it refused them
  * `reason` - optional, only for a `DENIED` entry: why the gate refused the code. `CODE_DISABLED` when the code is
    disabled, `OUTSIDE_OF_HOURS` when it gives no access at that time or at that gate

### Response Parameters
* `created` - the number of entries stored by this request, without the ones that were already stored

### Error Conditions
* A facility whose gate system is not set up as Custom Solution, or that also has a connected gate system, is rejected
  with a `400`
* A request with a missing or invalid property, with no entries or with more than 500 is rejected with a `400`, and
  nothing is stored


## Locks

- [Lock Register](#lock-register)
- [Lock Search](#lock-search)
- [Lock Disable](#lock-disable)
- [Lock Attach](#lock-attach)
- [Lock Return](#lock-return)
- [Lock Transfer](#lock-transfer)

### Lock Identifiers

A lock is identified by its `lockId`. [Lock Register](#lock-register) returns the `lockId` of the lock it created
and [Lock Search](#lock-search) returns one for every lock it finds; [Lock Disable](#lock-disable),
[Lock Attach](#lock-attach), [Lock Return](#lock-return) and [Lock Transfer](#lock-transfer) each take a `lockId`.
A lock can therefore be carried from one of these endpoints to the next without renaming the field.

Register and Search also return that same value as `id`, the name they used before `lockId` existed. `id` is
**deprecated but still supported**: it continues to be returned and there is no plan to remove it, so existing
integrations need not change. New integrations should read `lockId`. Any change to this will be announced in
the [Changelog](#changelog).

### Lock Register
`POST /v1/locks/register`

> Request Body — locks/register

```json-doc
{
  "serial": "M9U2FK",
  "combo": "2934",
  "location": "fac|org_<ID>",
  "actor": "user_<ID>",
}
```

> Response Body — locks/register

```json-doc
{
  "status": 200,
  "data": {
    "lockId": "lock_<ID>",
    "id": "lock_<ID>"                      // Deprecated. Use lockId
  }
}
```

Adds a new lock to the system. The lock is initially in an "available" state.
Available locks can be associated with a location until they are attached to a unit.

### Required Properties

* `serial` - the serial number of the lock
* `combo` - the current combination for unlocking the lock
* `location` - the `facility` or `organization` where the lock is physically present

### Error Conditions

* It is an error to add a lock whose serial already exists in the system

### Response Parameters

| Parameter      | Description                                                               |
|----------------|---------------------------------------------------------------------------|
| lockId         | The ID of the newly registered lock                                       |
| id             | **Deprecated.** Use `lockId` — see [Lock Identifiers](#lock-identifiers)  |

### Lock Search
`POST /v1/locks/search`

> Request Body — locks/search

```json-doc
{
  "where": {
    "organizationId": "org_<ID>"
  }
}
```

> Response Body — locks/search

```json-doc
{
  "status": 200,
  "data": {
    "locks": [
      {
        "lockId": "lock_<ID>",
        "id": "lock_<ID>",                 // Deprecated. Use lockId
        "facilityId": "fac_C7bSZyPT6fp",
        "organizationId": "org_4a2da7d271a",
        "serial": "M9U2FK",
        "combo": "2934",
        "status": "AVAILABLE | OPERATOR_USE | TENANT_USE | DISABLED",
        "attachedTo": "unit_<ID>",
        "disabledReason": "DAMAGED | MISSING"
      },
      {/* ... */}
    ]
  }
}
```

Search for locks by organization, or for the locks attached to a single lease

### Required Properties

Exactly one of the following must be provided. Sending neither, or both, is rejected with a `403`.

* `organizationId` - limits results to locks held by a particular organization
* `leaseId` - limits results to the locks attached to a particular lease

This endpoint also accepts the two scopes at the top level of the body, without the `where` wrapper —
`{"organizationId": "org_<ID>"}` — the shape it took before the wrapper was supported. That form is
**deprecated but still supported**: it continues to work and there is no plan to remove it, so existing
integrations need not change. New integrations should send the `where` wrapper shown above, which is the shape
every other search endpoint takes. When both are present the wrapper wins. Any change to this will be announced
in the [Changelog](#changelog).

### Response Parameters

| Parameter      | Description                                                                                        |
|----------------|----------------------------------------------------------------------------------------------------|
| lockId         | The ID of the lock — see [Lock Identifiers](#lock-identifiers)                                     |
| id             | **Deprecated.** Use `lockId`                                                                       |
| facilityId     | The facility where the lock is physically present                                                  |
| organizationId | The organization where the lock is physically present                                              |
| serial         | The serial number of the lock                                                                      |
| combo          | The current combination for unlocking the lock                                                     |
| status         | The current status of the lock.                                                                    |
| attachedTo     | The unit to which the lock is attached (only when status is either `OPERATOR_USE` or `TENANT_USE`) |
| disabledReason | The reason the lock is disabled (only when status is `DISABLED`)                                   |

### Lock Disable
`POST /v1/locks/disable`

> Request Body — locks/disable

```json-doc
{
  "lockId": "lock_<ID>",
  "reason": "DAMAGED | MISSING",
  "actor": "user_<ID>"
}
```

Marks the lock as disabled, detaching it from any units it may be attached to.

### Required Properties

* `lockId` - the ID of the lock which will be disabled
* `reason` - the reason for disabling the lock, which can be `DAMAGED` or `MISSING`

### Optional Properties

* `actor` - the user who performed this action

### Lock Attach
`POST /v1/locks/attach`

> Request Body — locks/attach

```json-doc
{
  "lockId": "lock_<ID>",
  "attachTo": "space_<ID>",
  "lockUse": "TENANT_USE | OPERATOR_USE",
  "actor": "user_<ID>"
}
```

Attaches a lock to a unit either by renting it to a tenant or by restricting access to the unit.

### Required Properties

* `lockId` - the ID of the lock
* `attachTo` - the ID of the space the lock will be attached to
* `lockUse` - `TENANT_USE` lock use means that the lock has been rented-to or loaned-to a tenant; the code will be
  immediately accessible to the tenant, and it is even possible that the tenant will change the code. `OPERATOR_USE` means
  the purpose of the lock is to restrict access to the unit

### Optional Properties

* `actor` - the user who performed this action

### Error Conditions

* Cannot attach a lock to a space which already has a different lock attached to it

### Lock Return
`POST /v1/locks/return`

> Request Body — locks/return

```json-doc
{
  "lockId": "lock_<ID>",
  "actor": "user_<ID>"
}
```

Puts the lock back into inventory, detaching it from any unit it may be currently attached to and
marking it available for re-use.

### Required Properties

* `lockId` - the ID of the lock

### Optional Properties

* `actor` - the user who performed this action

### Lock Transfer
`POST /v1/locks/transfer`

> Request Body — locks/transfer

```json-doc
{
  "lockId": "lock_<ID>",
  "facilityId": "fac_<ID>"
}
```

Transfers the lock to a different facility, which must belong to the same organization as the lock's current facility.
The lock must not be attached to a unit.

### Required Properties

* `lockId` - the ID of the lock
* `facilityId` - the ID of the facility to which the lock will be transferred


## Organizations

- [Organizations Search](#organizations-search)

### Organizations Search
`POST /v1/organizations/search`

> Request Body — organizations/search

```json-doc
{
  "where": {
    "organizationId": "org_4a2da7d271a"
  }
}
```

> Response Body — organizations/search

```json-doc
{
  "status": 200,
  "data": {
    "organizations": [
      {
        "organizationId": "org_4a2da7d271a",
        "name": "Anisha Estates"
      },
      {/* ... */}
    ]
  }
}
```

Returns metadata for co-managed organization(s)

### Optional Properties

* `organizationId` - limits results to organizations with a specific ID, otherwise all co-managed organizations are
  returned

## Managers

- [Managers Search](#managers-search)

### Managers Search

`POST /v1/managers/search`

> Request Body — managers/search

```json-doc
{
  "where": {
    // one of:
    "organizationId": "org_4a2da7d271a",
    // "facilityId": "fac_C7bSZyPT6fp"
    "phone": "555-555-5555",
    "email": "manager@example.com",
    "name": "Jane",
    "includePermissions": true
  }
}
```

> Response Body — managers/search

```json-doc
{
  "status": 200,
  "data": {
    "managers": [
      {
        "managerId": "user_4a2da7d271a",
        "name": "Jane Smith",
        "email": "manager@example.com",
        "phone": "+15555555555",
        "organizationId": "org_4a2da7d271a",
        "organizationPermissions": {
          "organizationId": "org_4a2da7d271a",
          "name": "Anisha Estates",
          "permissions": {
            "read": ["Task"],
            "manage": ["Task", "Note"]
          }
        },
        "facilitiesPermissions": [
          {
            "facilityId": "fac_C7bSZyPT6fp",
            "name": "315 Anisha Estates",
            "permissions": {
              "read": ["Task"],
              "manage": ["Task", "Note"]
            }
          },
          {/* ... */}
        ]
      },
      {/* ... */}
    ]
  }
}
```

Search for managers by facility, organization, or contact information

### Required Properties

Exactly one of the following must be provided. Sending neither, or both, is rejected with a `403`.

* `facilityId` - limits results to managers at a specific facility
* `organizationId` - limits results to managers in a specific organization

### Optional Properties
* `phone` - filters managers by phone number. Normalised to E.164 and matched exactly, so a full
  number in any common spelling (`555-555-5555`, `(555) 555-5555`, `+15555555555`) matches the same
  manager, and a value that is not a full phone number is rejected with a `400`. Partial-number
  search is not supported on this filter. (`customers/search` is unchanged: its `phone` remains a
  partial match.)
* `email` - filters managers by email address
* `name` - filters managers by name
* `includePermissions` - a boolean indicating whether to include permission details in the response (defaults to `true`)

## Facilities

- [Facilities Search](#facilities-search)

### Facilities Search
`POST /v1/facilities/search`

> Request Body — facilities/search

```json-doc
{
  "where": {
    // one of:
    "facilityId": "fac_C7bSZyPT6fp"
    // "organizationId": "org_4a2da7d271a"
    // "facilityGroupId": "fg_4a2da7d271a"
  },
  "expansions": [
    "organization",
    "schedules",
    "facilityGroups"
  ]
}
```

> Response Body — facilities/search

```json-doc
{
  "status": 200,
  "data": {
    "facilities": [
      {
        "facilityId": "fac_C7bSZyPT6fp",
        "name": "315 Anisha Estates",
        "internalName": "Anisha",
        "enabled": true,
        "contact": {
          "address": "315 Anisha Estates",
          "address2": "",
          "city": "Thompsonview",
          "state": "Alaska",
          "country": "USA",
          "zip": "98748",
          "email": "",
          "phone": ""
        },
        "organizationId": "org_4a2da7d271a",
        "longitude": "-122.419418",
        "latitude": "37.774929",
        "timeZone": "America/New_York",
        "paymentServiceProvider": "STRIPE | PAYABLI",
        "billingOption": "FIXED | FLEXIBLE",
        "billingCycle": "MONTHLY | DAYS_28",
        "leaseAnniversary": "START_DATE | FIRST_OF_MONTH",
        "jumpDay": 10,
        "schedules": [
          {
            "name": "Office Hours",
            "schedule": [
              null,
              {"from": "09:00:00", "to": "17:00:00"},
              {"from": "09:00:00", "to": "17:00:00"},
              {"from": "09:00:00", "to": "17:00:00"},
              {"from": "09:00:00", "to": "17:00:00"},
              {"from": "09:00:00", "to": "17:00:00"},
              null
            ],
            "category": "SYSTEM | CUSTOM",
            "systemTypes": ["PHONE_SUPPORT", "OFFICE_HOURS"]
          },
          {/* ... */}
        ],
        "facilityGroupIds": ["fg_4a2da7d271a"]
      },
      {/* ... */}
    ],
    "organizations": [
      {
        "organizationId": "org_4a2da7d271a",
        "name": "Anisha Estates"
      },
      {/* ... */}
    ],
    "facilityGroups": [
      {
        "facilityGroupId": "fg_4a2da7d271a",
        "name": "Main Street Campus",
        "organizationId": "org_4a2da7d271a"
      },
      {/* ... */}
    ]
  }
}
```

Returns metadata for all co-managed facilities

Each facility object includes a `paymentServiceProvider` field indicating which payment gateway
the facility is configured to use — either `STRIPE` or `PAYABLI`. Use this to determine which
token-generation flow to follow when collecting payment details (see
[Generating a Payment Token](#generating-a-payment-token)).

Each facility object always includes a `facilityGroupIds` array — the ext ids of the facility groups it belongs to
(empty when the facility is in no group). This is the lightweight membership signal and requires no expansion.

Each facility object includes an `enabled` boolean saying whether the facility is live in Cubby. A facility is
disabled while it is being set up and enabled when it goes live, so during a phased migration `enabled` distinguishes
the facilities Cubby is already managing from those still running on a previous system. Disabled facilities are
returned like any other — the flag reports their state rather than hiding them. The same field appears on every
facility object returned by an expansion: the `facility` / `facilities` expansions of `POST /v1/leases/search`,
`POST /v1/units/search`, `POST /v1/tasks/search`, `POST /v1/leads/search`, `POST /v1/pricing-groups/search` and
`POST /v1/facility-groups/search`.

Each facility object carries the facility's billing settings. Like `enabled`, they appear on every facility object
returned by an expansion as well:

* `billingCycle` - `MONTHLY` or `DAYS_28` (every 28 days). The cycle the facility's rates, premiums and lease rents are
  expressed in, and the cycle new leases are created on unless another one is chosen. See
  [Billing Cycles](#billing-cycles).
* `billingOption` - `FIXED` or `FLEXIBLE`. At a `FIXED` facility, new leases are created on the facility's
  `billingCycle`. At a `FLEXIBLE` facility, a customer can choose another cycle at move-in where the pricing group
  allows it. It does not tell you the cycle of an existing lease: a lease imported from a previous system keeps its
  original cycle under either option, so read `billingCycle` on each lease from [Leases Search](#leases-search).
* `leaseAnniversary` - when leases on a `MONTHLY`, `QUARTERLY`, `BI_ANNUAL` or `ANNUAL` cycle are charged.
  `START_DATE`: on the day of the month the lease started. `FIRST_OF_MONTH`: on the 1st, with the first period
  prorated to the end of the move-in month. A `QUARTERLY`, `BI_ANNUAL` or `ANNUAL` lease prorates that first period
  against one month of rent too, then is charged every 3, 6 or 12 months from the 1st. Leases on a `WEEKLY`,
  `BI_WEEKLY` or `DAYS_28` cycle are charged every cycle from their move-in date, whatever this setting.
* `jumpDay` - a day of the month, used when `leaseAnniversary` is `FIRST_OF_MONTH`. A lease that moves in on or after
  this day pays the prorated rest of the move-in month plus its first full period at move-in. One that moves in before
  it pays the prorated rest of the month only. `32` turns this off.

### Required Properties

Exactly one of the following must be provided. Sending none, or more than one, is rejected with a `403`.

* `facilityId` - limits results to a specific facility
* `organizationId` - limits results to facilities belonging to a specific organization
* `facilityGroupId` - limits results to the facilities that are members of a specific facility group

### Optional Properties
* `expansions` - an array of strings which can be used to include additional data in the response; supported for this
  endpoint are `organization`, `schedules` and `facilityGroups`

When the `facilityGroups` expansion is requested, the response additionally includes a top-level `facilityGroups`
array (sibling to `facilities`) containing the de-duplicated set of facility groups that the returned facilities
belong to. Each entry has `facilityGroupId`, `name`, and `organizationId`. Match them to facilities via each
facility's `facilityGroupIds`. Without the expansion, only the per-facility `facilityGroupIds` (above) is returned.
See [Facility Groups](#facility-groups) for the full facility-group resource.

When the `schedules` expansion is requested, each facility object includes a `schedules` array describing the
facility's configured schedules (office hours, phone support, etc.). Each schedule has the following fields:

* `name` - the schedule's display name
* `schedule` - the weekly schedule definition: a JSON array of exactly 7 elements, one per day of the week ordered
  Sunday first (index `0` = Sunday, `6` = Saturday). Each element is either `null` (closed that day) or an object
  `{"from": "HH:MM:SS", "to": "HH:MM:SS"}` giving the open and close times in the facility's local time zone. The
  example above is closed on Sunday and Saturday and open 09:00–17:00 Monday through Friday.
* `category` - `SYSTEM` for Cubby-managed schedules or `CUSTOM` for operator-defined schedules
* `systemTypes` - for `SYSTEM` schedules, the system functions the schedule drives; zero or more of `ACCESS_HOURS`,
  `OFFICE_HOURS`, `PHONE_SUPPORT`


## Facility Groups

- [Facility Groups Search](#facility-groups-search)

Facility groups are named, organization-level collections of facilities. A facility can belong to multiple groups at
once. They are commonly used to present several nearby facilities as a single location to customers.

### Facility Groups Search
`POST /v1/facility-groups/search`

> Request Body — facility-groups/search

```json-doc
{
  "where": {
    "facilityGroupId": "fg_4a2da7d271a",
    "organizationId": "org_4a2da7d271a"
  },
  "expansions": [
    "facilities"
  ]
}
```

> Response Body — facility-groups/search

```json-doc
{
  "status": 200,
  "data": {
    "facilityGroups": [
      {
        "facilityGroupId": "fg_4a2da7d271a",
        "name": "Main Street Campus",
        "organizationId": "org_4a2da7d271a",
        "facilityIds": ["fac_C7bSZyPT6fp", "fac_D8cTZyQU7gq"]
      },
      {/* ... */}
    ],
    "facilities": [
      {
        "facilityId": "fac_C7bSZyPT6fp",
        "name": "315 Anisha Estates",
        "organizationId": "org_4a2da7d271a",
        "/* ... same shape as Facilities Search ... */": ""
      },
      {/* ... */}
    ]
  }
}
```

Each facility group always includes a `facilityIds` array — the ext ids of its member facilities (empty when the
group has none). This requires no expansion.

### Required Properties

Exactly one of the following must be provided. Sending neither, or both, is rejected with a `403`.

* `facilityGroupId` - returns the single matching facility group
* `organizationId` - returns all facility groups belonging to a specific organization

### Optional Properties
* `expansions` - an array of strings which can be used to include additional data in the response; the only supported
  value for this endpoint is `facilities`

When the `facilities` expansion is requested, the response additionally includes a top-level `facilities` array
(sibling to `facilityGroups`) containing the de-duplicated full facility objects (same shape as
[Facilities Search](#facilities-search)) for all member facilities of the returned groups. Match them to groups via
each group's `facilityIds`. Without the expansion, only the per-group `facilityIds` is returned.


## Units

- [Units Search](#units-search)
- [Unit Set Rentability](#unit-set-rentability)

### Units Search
`POST /v1/units/search`

> Request Body — units/search

```json-doc
{
  "where": {
    // one of:
    "unitId": "unit_GfNkzV4itfk"
    // "facilityId": "fac_C7bSZyPT6fp"
    // "pricingGroupId": "pg_4a2da7d271a"
  },
  "expansions": [ ... ]
}
```

> Response Body — units/search

```json-doc
{
  "status": 200,
  "data": {
    "units": [
      {
        "unitId": "unit_GfNkzV4itfk",
        "name": "M001",
        "width": 20,
        "depth": 30,
        "height": null,
        "area": 600,
        "volume": null,
        "overlocked": false,
        "rentability": {
          "rentable": true,
          "unrentableReason": "ACTIVE_LEASE | REPAIRS_REQUIRED | CLEANING_REQUIRED | UNDER_RENOVATION | USED_BY_FACILITY | OTHER",
          "unrentableReasonNote": "Note why the unit is unavailable"
         },
        "insurable": true,
        "floorName": "1",
        "facilityId": "fac_C7bSZyPT6fp",
        "leaseId": "lease_V4w64pjUwVK",
        "free": false,
        "reserved": false,
        "pricingGroupId": "pg_4a2da7d271a",
        "accessInstructions": "Your unit is located on the first floor, down the hall to the left.",
        "walkthroughOrder": 1,
        "legacyId": "19455",
        "valuePricingTier": "MEDIUM"
      },
      {/* ... */}
    ],
    "pricingGroups": [
      {/* ... */}
    ],
    "leases": [
      {/* ... */}
    ],
    "facilities": [
      {/* ... */}
    ]
  }
}
```

Returns metadata for spaces at co-managed facilities

* `free` - `true` when the unit has no active lease.
* `reserved` - `true` when at least one customer holds the unit with a reservation. A reservation is a soft hold, so a
  reserved unit can still be `rentable`: leasing it is not blocked. Use this flag to hide or label held units on a
  storefront.

### Required Properties

Exactly one of the following must be provided. Sending none, or more than one, is rejected with a `403`.

* `unitId` - limits results to a specific unit
* `facilityId` - limits results to spaces in a particular facility
* `pricingGroupId` - limits results to spaces in a particular pricing group

### Optional Properties
* `expansions` - an array of strings which can be used to include additional data in the response; supported for this
* endpoint are `facility`, `lease` and `pricingGroup`

### Unit Set Rentability

`POST /v1/units/set-rentability`

> Request Body — units/set-rentability

```json-doc
{
  "unitId": "unit_GfNkzV4itfk",
  "rentable": false,
  "unrentableReason": "REPAIRS_REQUIRED | CLEANING_REQUIRED | UNDER_RENOVATION | USED_BY_FACILITY | OTHER",
  "unrentableReasonNote": "Note why the unit is unavailable"
}
```

Sets the rentability of a unit.

### Required Properties
* `unitId` - the ID of the unit to update
* `rentable` - boolean indicating if the unit is rentable or not
* if `rentable` is `false`:
  * `unrentableReason` - the reason why the unit is not rentable. Can be one of the following:
    * `REPAIRS_REQUIRED`
    * `CLEANING_REQUIRED`
    * `UNDER_RENOVATION`
    * `USED_BY_FACILITY`
    * `OTHER`
  * `unrentableReasonNote` - a note explaining the reason why the unit is not rentable. This field is optional.
* if `rentable` is `true` these two fields are ignored

## Pricing Groups

- [Pricing Group Search](#pricing-group-search)
- [Pricing Groups Change Rates](#pricing-groups-change-rates)
- [Pricing Groups Set Tier Prices](#pricing-groups-set-tier-prices)
- [Pricing Groups Clear Tier Prices](#pricing-groups-clear-tier-prices)
- [Pricing Groups Update Discount Strategies](#pricing-groups-update-discount-strategies)
- [Pricing Groups Find Unit For Tier](#pricing-groups-find-unit-for-tier)
- [Discounts Search](#discounts-search)
- [Discount Strategies Search](#discount-strategies-search)
- [Value Pricing Strategies Search](#value-pricing-strategies-search)

### Pricing Group Search

`POST /v1/pricing-groups/search`

> Request Body — pricing-groups/search

```json-doc
{
  "where": {
    // one of:
    "facilityId": "fac_4a2da7d271a"
    // "pricingGroupId": "pg_4a2da7d271a"
  },
  "expansions": [ ... ]
}
```
> Response Body — pricing-groups/search

```json-doc
{
  "status": 200,
  "data": {
    "pricingGroups": [
      {
        "pricingGroupId": "pg_4a2da7d271a",
        "facilityId": "fac_C7bSZyPT6fp",
        "leaseConfigurationId": "leaseconfig_4a2da7d271a",
        "name": "Standard",
        "width": 20,
        "depth": 30,
        "height": null,
        "area": 600,
        "vehicleStorage": false,
        "parking": false,
        "standardRate": 22000,
        "walkInRate": 20000,
        "webRate": 18000,
        "strikethroughRate": 16000,
        "targetRate": 24000,
        "features": [
          "Climate controlled",
          "Ground floor",
          "Drive-up"
        ],
        "discounts": [
          "discount_JgNkzV4itfk",
          "discount_ji43jNjKuf"
        ],
        "availableDiscounts": [
          "discount_JgNkzV4itfk"
        ],
        "availableUnits": 14,
        "reservationsCount": 2,
        "allowOverbooking": false,
        "rentableUnits": 12,
        "valuePricingStrategyId": "vps_4a2da7d271a",
        "valuePricingStatus": "APPROVED",
        "availableTiers": [ "LOWEST", "MEDIUM", "HIGHEST" ],
        "rentableTiers": [ "LOWEST", "MEDIUM", "HIGHEST" ],
        "tierWebRates": [ 18000, 20050, 22075 ],
        "tierPriceOverride": {
          "mediumTierRate": 20050,
          "highestTierRate": 22075
        }
      },
      {/* ... */}
    ],
    "discounts": [
      {/* ... */}
    ],
    "facilities": [
      {/* ... */}
    ],
    "valuePricingStrategies": [
      {/* ... */}
    ]
  }
}
```

Search for pricing groups by facilityId or pricingGroupId.

### Required Properties

Exactly one of the following must be provided. Sending none, or more than one, is rejected with a `403`.

* `facilityId` - limits results to pricing groups in a particular facility
* `pricingGroupId` - limits results to a specific pricing group
* `organizationId` - limits results to an organization

### Optional Properties
* `expansions` - an array of strings which can be used to include additional data in the response; supported for this
  endpoint are `discounts`, `facilities`, `valuePricingStrategies`. Expanded discount objects have the same shape as
  [Discounts Search](#discounts-search), including the `discountStrategyId` of the strategy that holds the discount
  and the `pricingGroups` array that carries the channel `visibility` configured for each assignment

### Response Parameters
* `standardRate`, `walkInRate`, `webRate`, `strikethroughRate` - rates in cents, per one billing cycle of the pricing
  group's facility (`billingCycle` on [Facilities Search](#facilities-search)). At a `DAYS_28` facility they are
  28-day rates. To show one as a weekly or monthly rate, convert it as described in [Billing Cycles](#billing-cycles)
* `targetRate` - the rate the operator aims to rent the pricing group at, in cents, per one billing cycle like
  `standardRate`. Omitted when the operator has set no target rate; use `standardRate` then
* `discounts` - every active discount program assigned to the pricing group
* `availableDiscounts` - the subset of `discounts` that can currently be applied, after filtering each program's
  occupancy-percentage and available-units restrictions against the pricing group's current unit counts. It also leaves
  out discounts that need a code, and standard discounts that have not started, have expired or are for existing leases
  only
* `area` - the floor area of units in the pricing group, in square feet (`width` × `depth`)
* `availableUnits` - the number of units in the pricing group currently available for rent, before reservations are
  held back
* `reservationsCount` - the number of reservations held on the pricing group, counted whether or not the facility
  allows overbooking
* `allowOverbooking` - `true` when the pricing group's facility allows overbooking: its reservations hold no unit back,
  so a customer without a reservation can rent every free unit. Set in the facility's reservation settings in the
  Cubby app
* `rentableUnits` - the number of units in the pricing group a customer without a reservation can rent now:
  `availableUnits`, less the group's reservations, never below `0`. At a facility that allows overbooking,
  reservations hold nothing back and `rentableUnits` equals `availableUnits`. Offer a group for rent only while
  `rentableUnits` is above `0`
* `valuePricingStatus` - the tier-assignment state of the pricing group's value-pricing configuration:
  `NOT_CONFIGURED` (no strategy assigned), `REVIEW_REQUIRED` (a strategy is assigned but one or more active units
  have no tier), or `APPROVED` (a strategy is assigned and every active unit has a tier). Tier pricing is live only
  when `APPROVED`: one unassigned unit turns it off for the whole group, which then sells at its single rate.
* `availableTiers` - the value-pricing tiers a customer without a reservation can rent now. Offer only these tiers, and
  get the unit for a chosen tier with [Pricing Groups Find Unit For Tier](#pricing-groups-find-unit-for-tier). Present
  only on an `APPROVED` group, and empty when `rentableUnits` is `0`. Depending on the tier filling setting of the
  strategy in the Cubby app, a tier with no free unit of its own can be offered with a unit from another tier
* `rentableTiers` - the same list as `availableTiers`
* `tierWebRates` - the 3 value-pricing tier prices at the web rate, in Good, Better, Best (`LOWEST`, `MEDIUM`,
  `HIGHEST`) order, in cents, per one billing cycle of the facility, like `webRate`. They are the prices Cubby
  charges for an in-app rental at the web rate. Present only on an `APPROVED` group. All 3 are always listed, even
  when a tier cannot be rented now; `availableTiers` says which tiers can be rented. Explicit prices
  from `tierPriceOverride` are included
* `tierPriceOverride` - the explicit Better and Best prices, set with
  [Pricing Groups Set Tier Prices](#pricing-groups-set-tier-prices) or by a manager in the Cubby app. Omitted when
  neither tier has one. They apply only while the group is `APPROVED`. It has:
  * `mediumTierRate` - the Better (`MEDIUM`) price, in cents, per one billing cycle of the facility. `null` when
    Better follows the strategy
  * `highestTierRate` - the Best (`HIGHEST`) price, in cents, per one billing cycle of the facility. `null` when Best
    follows the strategy

### Pricing Groups Change Rates

`POST /v1/pricing-groups/change-rates`

> Request Body — pricing-groups/change-rates

```json-doc
{
  "pricingGroups": [
    {
      "pricingGroupId": "pg_4a2da7d271a",
      "standardRate": 23000,
      "webRate": 21000,
      "walkInRate": 22000,
      "strikethroughRate": 25000,
      "targetRate": 24000
    }
  ]
}
```

Changes rates for pricing groups. Only the rates that are to be updated need to be included in the request.

### Required Properties
* `pricingGroupId` - the ID of the pricing group to update

### Optional Properties
* `standardRate` - the new standard rate for the pricing group.  Cannot be `null` if provided.
* `webRate` - the new web rate for the pricing group.  If `null`, the web rate defaults to the configured pricing strategy, or the pricing group's standard rate.
* `walkInRate` - the new walk-in rate for the pricing group.  If `null`, the walk-in rate defaults to the configured pricing strategy, or the pricing group's standard rate.
* `strikethroughRate` - the strikethrough price to display on the storefront.  If `null`, the strikethrough price is disabled.  Even when enabled, the strikethrough price won't display on your storefront when it's less than or equal to the web rate.
* `targetRate` - the new target rate for the pricing group, above `0`. If `null`, the target rate is removed, and [Pricing Group Search](#pricing-group-search) no longer returns one.


### Pricing Groups Set Tier Prices

`POST /v1/pricing-groups/set-tier-prices`

> Request Body — pricing-groups/set-tier-prices

```json-doc
{
  "pricingGroups": [
    {
      "pricingGroupId": "pg_4a2da7d271a",
      "lowestTierRate": 10050,
      "mediumTierRate": 11575,
      "highestTierRate": 13025
    }
  ]
}
```

> Response Body — pricing-groups/set-tier-prices

```json-doc
{
  "status": 200
}
```

Sets exact Good, Better and Best (`LOWEST`, `MEDIUM`, `HIGHEST`) prices for one or more value-pricing pricing
groups. Use it when your system calculates the tier prices itself.

* `lowestTierRate` becomes the web rate, as `webRate` on [Pricing Groups Change Rates](#pricing-groups-change-rates)
  does
* `mediumTierRate` and `highestTierRate` replace the prices calculated from the strategy increases.
  [Pricing Group Search](#pricing-group-search) returns them in `tierPriceOverride`

Better and Best are charged exactly as sent on every channel, and do not change when the web rate or the walk-in rate
changes. The storefront shows them rounded to the nearest whole dollar.

You can set prices on a group in any `valuePricingStatus`, but Better and Best are sold only while it is `APPROVED`.

The prices stay until you replace them, remove them with
[Pricing Groups Clear Tier Prices](#pricing-groups-clear-tier-prices), or the group's value pricing strategy is removed
or replaced. A manager can also change or remove them in the Cubby app.

### Required Properties
* `pricingGroups` - the pricing groups to change, from 1 to 1,000 entries. Each entry has:
  * `pricingGroupId` - the ID of the pricing group
  * `lowestTierRate` - the Good (`LOWEST`) price, in cents, per one billing cycle of the facility, like `webRate`
  * `mediumTierRate` - the Better (`MEDIUM`) price, in cents, per one billing cycle of the facility
  * `highestTierRate` - the Best (`HIGHEST`) price, in cents, per one billing cycle of the facility

Each price must be an integer from 1 to 10000000 ($100,000). A value with a decimal point, such as `11575.0`, is
rejected with a `400`.

### Error Conditions
The request is all or nothing: if any entry fails, no prices change. It is rejected with a `400` when:

* two entries name the same pricing group
* a pricing group has no value pricing strategy
* `mediumTierRate` is less than `lowestTierRate` plus 100 cents, rounded up to a whole dollar. For example, with a
  `lowestTierRate` of 10050, `mediumTierRate` must be at least 10200
* `highestTierRate` is less than `mediumTierRate` plus 100 cents


### Pricing Groups Clear Tier Prices

`POST /v1/pricing-groups/clear-tier-prices`

> Request Body — pricing-groups/clear-tier-prices

```json-doc
{
  "pricingGroupIds": [
    "pg_4a2da7d271a"
  ]
}
```

> Response Body — pricing-groups/clear-tier-prices

```json-doc
{
  "status": 200
}
```

Removes the explicit Better and Best prices, including those a manager set in the Cubby app. Both tiers then follow the
strategy increases again, and [Pricing Group Search](#pricing-group-search) no longer returns `tierPriceOverride`.

Good does not change. To remove a web rate override, send `webRate: null` to
[Pricing Groups Change Rates](#pricing-groups-change-rates).

Clearing a pricing group that has no explicit prices succeeds and changes nothing. A request that names the same
pricing group more than once is rejected with a `400`, and changes nothing.

### Required Properties
* `pricingGroupIds` - the IDs of the pricing groups to clear, from 1 to 1,000 IDs


### Pricing Groups Update Discount Strategies

`POST /v1/pricing-groups/update-discount-strategies`

> Request Body — pricing-groups/update-discount-strategies

```json-doc
{
  "pricingGroups": [
    {
      "pricingGroupId": "pg_4a2da7d271a",
      "assign": [
        {
          "discountStrategyId": "dstrat_4a2da7d271a",
          "visibility": "ALL | CUBBY_ONLY | CALL_CENTER_ONLY"
        }
      ],
      "unassign": [
        "dstrat_Jf8kLm3PqRt"
      ]
    }
  ]
}
```

> Response Body — pricing-groups/update-discount-strategies

```json-doc
{
  "status": 200
}
```

Assigns discount strategies to pricing groups, changes the `visibility` of an assignment, and unassigns strategies.
Use [Discount Strategies Search](#discount-strategies-search) to get the `discountStrategyId` of a strategy and the
pricing groups it is assigned to.

* To assign a strategy, or to change the `visibility` of one that is already assigned, add it to `assign`
* To unassign a strategy, add its ID to `unassign`. Unassigning a strategy that is not assigned does nothing

Strategies that the request does not name stay as they are. The request is all or nothing: if any entry is rejected,
nothing changes.

The request gets a `400`, and changes nothing, when:

* an `assign` entry names an inactive strategy (`active` is `false`). You can unassign an inactive strategy.
* an `assign` entry names a standard discount that has expired and is not yet assigned to the pricing group (error
  code `1304`). You can still change the `visibility` of an expired discount that is already assigned, or unassign it.
* a strategy belongs to another organization than the pricing group, and the API key can access both
  organizations. When the key cannot access the strategy's organization, the request gets a `403` instead.
* an `assign` entry has no `visibility`.
* `assign` or `unassign` is `null`. Omit them, or send an empty list, to assign or unassign nothing.
* the same `pricingGroupId` is in the request more than once.
* the same `discountStrategyId` is more than once in the `assign` and `unassign` lists of one pricing group: twice in
  `assign`, twice in `unassign`, or once in each.

The request gets a `403` when an ID is not known, when the API key cannot access a pricing group or a strategy, or when
the strategies belong to more than one organization.

### Required Properties
* `pricingGroups` - the pricing groups to change, with at least one entry. Each entry has:
  * `pricingGroupId` - the ID of the pricing group

### Optional Properties
* `assign` - the strategies to assign to the pricing group, or whose `visibility` to change. Each entry has:
  * `discountStrategyId` - the ID of the strategy
  * `visibility` - required. `ALL`, `CUBBY_ONLY` or `CALL_CENTER_ONLY`, the `visibility` that Discounts Search shows for each discount of
    the strategy in the pricing group
* `unassign` - the IDs of the strategies to unassign from the pricing group


### Pricing Groups Find Unit For Tier

`POST /v1/pricing-groups/find-unit-for-tier`

> Request Body — pricing-groups/find-unit-for-tier

```json-doc
{
  "pricingGroupId": "pg_4a2da7d271a",
  "tier": "LOWEST | MEDIUM | HIGHEST"
}
```

> Response Body — pricing-groups/find-unit-for-tier

```json-doc
{
  "status": 200,
  "data": {
    "unitId": "unit_4a2da7d271a"
  }
}
```

> Response Body — pricing-groups/find-unit-for-tier (no unit to rent)

```json-doc
{
  "status": 200,
  "data": {
    "unavailableReason": "RESERVED_OUT"
  }
}
```

Returns the unit a customer without a reservation gets for a value-pricing tier: of the units the tier is offered with,
the one that has been vacant the longest. Units held by reservations are skipped, unless the facility allows
overbooking. Call [Pricing Group Search](#pricing-group-search) first and offer only the tiers listed in
`availableTiers`.

### Required Properties
* `pricingGroupId` - the pricing group to resolve the unit within
* `tier` - the selected value-pricing tier, one of `LOWEST`, `MEDIUM`, `HIGHEST`

### Response Parameters
* `unitId` - the ID of the resolved unit. Omitted when no unit is found; `unavailableReason` then says why.
* `unavailableReason` - why no unit was found, present whenever `unitId` is omitted:
  * `VALUE_PRICING_INACTIVE` - the pricing group's `valuePricingStatus` is not `APPROVED`, so it sells no tier
  * `NO_INVENTORY` - the group has no free unit
  * `RESERVED_OUT` - the group has free units, but reservations hold every unit the `tier` could be offered with. Never
    returned at a facility that allows overbooking
  * `TIER_UNAVAILABLE` - the group has units to rent, but the requested `tier` is not currently offered (i.e. not
    present in the group's `availableTiers`)

### Discounts Search

`POST /v1/discounts/search`

> Request Body — discounts/search

```json-doc
{
  "where": {
    // one of:
    "pricingGroupId": "pg_4a2da7d271a"
    // "discountId": "discount_JgNkzV4itfk"
  }
}
```

> Response Body — discounts/search

```json-doc
{
  "status": 200,
  "data": {
    "discounts": [
      {
        "discountId": "discount_JgNkzV4itfk",
        "discountStrategyId": "dstrat_4a2da7d271a",
        "name": "First Month Free",
        "type": "PERPETUAL | PERIODIC | PAID_UPFRONT | ONE_TIME",
        "active": true,
        "status": "PUBLISHED | ARCHIVED",

        // Periodic discount fields
        "discountStart": "NOW | NEXT_MONTH | SPECIFIC_MONTH",
        "startAfterMonths": 1,
        "discountedMonths": 1,
        
        // Upfront discount fields
        "upfrontPaidMonths": 1,
        "upfrontFreeMonths": 1,
        
        // Periodic / perpetual discount fields.
        "applicationMethod": "PERCENT_DEDUCTED | AMOUNT_DEDUCTED | AMOUNT_FIXED",
        "applicationAmount": 1000,        // AMOUNT_DEDUCTED / AMOUNT_FIXED: value in cents. PERCENT_DEDUCTED: percentage x100 (10% -> 1000), DEPRECATED (see Changelog)
        "applicationPercentage": 10,      // PERCENT_DEDUCTED only, a percentage (0-100)
        
        // every pricing group the discount applies to, with its channel visibility
        "pricingGroups": [
          {
            "pricingGroupId": "pg_4a2da7d271a",
            "name": "Standard",
            "visibility": "ALL | CUBBY_ONLY | CALL_CENTER_ONLY"
          }
        ]
      },
      {/* ... */}
    ]
  }
}
```

Search for discounts by pricing group or discount id

A discount expresses its value through `applicationAmount` and/or `applicationPercentage`, depending on `applicationMethod`:

* `AMOUNT_DEDUCTED` (a flat sum off the rent) and `AMOUNT_FIXED` (a fixed replacement rent) carry `applicationAmount`, in cents.
* `PERCENT_DEDUCTED` (a percentage off the rent) carries `applicationPercentage`, a percentage between 0 and 100. For backward compatibility it currently also populates `applicationAmount` with the percentage scaled by 100 (10% → `1000`). That `applicationAmount` value is **deprecated** and scheduled for removal in mid-July 2026 — migrate to `applicationPercentage`.

Each discount carries `discountStrategyId`, the ID of the discount strategy that holds the discount. A discount
strategy groups discounts, and an operator assigns the strategy, not the discount, to pricing groups. Use
[Discount Strategies Search](#discount-strategies-search) to get the strategy.

A `PERIODIC` discount reduces the rent of `discountedMonths` months. `discountStart` says when they start:

* `NOW` - at move-in. A prorated move-in period is discounted and counts as the first of `discountedMonths`.
* `NEXT_MONTH` - on the first full month. A prorated move-in period is not discounted.
* `SPECIFIC_MONTH` - after `startAfterMonths` full months.

`NOW` and `NEXT_MONTH` differ only when the move-in period is prorated, for example when the facility bills on the 1st. With anniversary billing they behave the same.

`startAfterMonths` is `0` unless `discountStart` is `SPECIFIC_MONTH`.

Each discount also carries a `pricingGroups` array listing every pricing group it applies to. Each entry has the pricing group's `pricingGroupId` and `name`, plus the `visibility` (`ALL`, `CUBBY_ONLY` or `CALL_CENTER_ONLY`) configured for that discount in that pricing group — visibility is per discount-and-pricing-group pairing, so the same pricing group may show a different value on a different discount.

### Required Properties
* `pricingGroupId` - limits results to discounts in a particular pricing group
* or `discountId` - limits results to a specific discount


### Discount Strategies Search

`POST /v1/discount-strategies/search`

> Request Body — discount-strategies/search

```json-doc
{
  "where": {
    // exactly one of:
    "organizationId": "org_<ID>"
    // "pricingGroupId": "pg_4a2da7d271a"
    // "discountStrategyId": "dstrat_4a2da7d271a"
  }
}
```

> Response Body — discount-strategies/search

```json-doc
{
  "status": 200,
  "data": {
    "discountStrategies": [
      {
        "discountStrategyId": "dstrat_4a2da7d271a",
        "name": "Spring Promotions",
        "active": true,
        "type": "STANDARD | STRATEGY",
        // only for a standard discount that needs a code
        "code": "SPRING50",
        // only for a standard discount; local times in the time zone of each pricing group's facility
        "startsAt": "2026-03-01T00:00:00",
        "expiresAt": "2026-05-31T23:59:00",
        "discounts": [
          "discount_JgNkzV4itfk",
          "discount_ji43jNjKuf"
        ],
        // the pricing groups the strategy is assigned to, at the facilities your API key can access
        "pricingGroups": [
          {
            "pricingGroupId": "pg_4a2da7d271a",
            "name": "Standard",
            "visibility": "ALL | CUBBY_ONLY | CALL_CENTER_ONLY"
          }
        ]
      },
      {/* ... */}
    ]
  }
}
```

Search for discount strategies by organization, pricing group or discount strategy ID. A request without a `where`
object gets a `400`.

A discount strategy groups discounts. An operator assigns the strategy, not each discount, to pricing groups. Each
assignment has a channel `visibility`, `ALL`, `CUBBY_ONLY` or `CALL_CENTER_ONLY`, which is the `visibility` that
[Discounts Search](#discounts-search) shows for each discount of the strategy in that pricing group. A strategy
belongs to one organization.

Each strategy carries:

* `discountStrategyId` - the ID of the strategy. The `discountStrategyId` of a discount on
  [Discounts Search](#discounts-search) refers to it
* `name` - the name of the strategy
* `active` - `true` when the strategy is active
* `type` - `STANDARD` for a standard discount: one discount with dates and, optionally, a code. `STRATEGY` for a
  strategy, whose discounts depend on occupancy
* `code` - the code a renter types to get a standard discount. Not present when the discount needs no code. A
  discount that needs a code is never in `availableDiscounts` on [Pricing Groups](#pricing-groups)
* `startsAt` - when a standard discount starts. Not present for a strategy
* `expiresAt` - when a standard discount expires. Not present for a strategy, or when the discount does not expire.
  `startsAt` and `expiresAt` are local times with no zone, read in the time zone of each pricing group's facility
* `discounts` - the IDs of the discounts in the strategy. Use [Discounts Search](#discounts-search) to get them.
  An API key with access to the organization can search by `discountId`. An API key with access to some facilities
  gets a `403` for `discountId`; it searches by the `pricingGroupId` of a pricing group at one of those facilities,
  which returns the discounts of every strategy assigned to that pricing group. So before a strategy is assigned at
  one of its facilities, such a key sees the strategy and its `discounts` but not the discounts' details
* `pricingGroups` - the pricing groups the strategy is assigned to, each with its `pricingGroupId`, `name` and
  `visibility`

`pricingGroups` lists only pricing groups at the facilities your API key can access. An API key with access to the
organization sees every assignment. An API key with access to some facilities sees only the assignments at those
facilities. A strategy with no assignment that the key can see is still returned, with an empty `pricingGroups`
list. An unassigned strategy also has an empty list.

With `pricingGroupId`, the search returns the strategies assigned to that pricing group. Each strategy lists all its
assignments that the key can see, not only that pricing group.

### Required Properties

Exactly one of the following must be provided. Sending none, or more than one, is rejected with a `403`.

* `organizationId` - returns every strategy of the organization, assigned or not. An API key with access to some
  facilities of the organization can use it
* `pricingGroupId` - returns the strategies assigned to the pricing group. The pricing group must be at a facility
  that the API key can access, or the request gets a `403`
* `discountStrategyId` - returns the strategy with this ID. An API key with access to some facilities of the
  strategy's organization can use it

### Value Pricing Strategies Search

`POST /v1/value-pricing-strategies/search`

> Request Body — value-pricing-strategies/search

```json-doc
{
  "where": {
    "valuePricingStrategyId": "vps_4a2da7d271a"
  }
}
```

> Response Body — value-pricing-strategies/search

```json-doc
{
  "status": 200,
  "data": {
    "valuePricingStrategies": [
      {
        "valuePricingStrategyId": "vps_4a2da7d271a",
        "name": "Unit Type Value Pricing",
        "tiers": [
          {
            "tier": "LOWEST",
            "name": "Standard",
            "benefits": [
              "Furthest from the entrance",
              "Best when you rarely visit your unit"
            ]
          },
          {
            "tier": "MEDIUM",
            "name": "Premium",
            "increaseType": "AMOUNT",
            "increaseAmount": 400,
            "benefits": [
              "Convenient Location",
              "Save money and steps"
            ]
          },
          {
            "tier": "HIGHEST",
            "name": "VIP",
            "increaseType": "PERCENTAGE",
            "increasePercentage": 15.00,
            "benefits": [
              "Best Location",
              "Closest to entrance, elevator, or stairs"
            ]
          }
        ]
      }
    ]
  }
}
```

Search for value-pricing strategies by strategy id, facility id, or organization id. Exactly one `where` field must be specified.

A value-pricing strategy defines how much more the Better (`MEDIUM`) and Best (`HIGHEST`) tiers cost than Good
(`LOWEST`), which is sold at the pricing group's `webRate`. `tierWebRates` on
[Pricing Group Search](#pricing-group-search) returns the resulting prices, so you do not have to calculate them.

Cubby calculates the price of a tier from its `increaseType`:

* `AMOUNT`: effective rate = `webRate + increaseAmount` (where both are in cents)
* `PERCENTAGE`: effective rate = `webRate * (1 + increasePercentage / 100)`

The effective rate of a non-`LOWEST` tier is then rounded to the nearest 100 cents (a whole dollar), and 50 cents rounds up. Round once, on the exact result. The `LOWEST` tier rate is `webRate`, not rounded.

After rounding, each tier rate is at least 100 cents above the tier below it:

* `MEDIUM`: if the rounded rate is less than `webRate + 100` rounded up to a whole dollar, the rate is `webRate + 100` rounded up to a whole dollar.
* `HIGHEST`: if the rounded rate is less than the `MEDIUM` rate + 100, the rate is the `MEDIUM` rate + 100. This also applies when the strategy gives `HIGHEST` a smaller increase than `MEDIUM`.

For example, at a `webRate` of 1600 with increases of 10% and 15%, both tiers round to 1800, so `MEDIUM` is 1800 and `HIGHEST` is 1900.

A tier with an explicit price, set with [Pricing Groups Set Tier Prices](#pricing-groups-set-tier-prices) or in the
Cubby app, is sold at that price instead. It does not change the price of the other tier: with increases of 10% and 20%
at a `webRate` of 11000, an explicit Better price of 14000 leaves Best at 13200.

Each non-`LOWEST` tier carries exactly one of `increaseAmount` or `increasePercentage`, matching its `increaseType`. The `LOWEST` tier never carries `increaseType`, `increaseAmount`, or `increasePercentage` — by definition it has no increase.

### Required Properties
* `valuePricingStrategyId` — returns the strategy with this id
* or `facilityId` — returns the distinct set of strategies assigned to any pricing group in the facility
* or `organizationId` — returns all strategies belonging to the organization (regardless of assignment)


## Customers

- [Customers Search](#customers-search)
- [Customer Update](#customer-update)

### Customers Search

`POST /v1/customers/search`

> Request Body — customers/search

```json-doc
{
  "where": {
    // one of:
    "customerId": "cust_BqaN6zApXCH",
    // "organizationId": "org_4a2da7d271a"
    // "facilityId": "fac_C7bSZyPT6fp"
    "name": "Bebe Flatley",
    "phone": "+15943590263",
    "email": "bebe.flatley@example.com",
    "lease": "ACTIVE | ANY", 
    "lead": "ACTIVE | ANY"
  },
  "expansions": [ 
    "leads" 
  ]
}
```

> Response Body — customers/search

```json-doc
{
  "status": 200,
  "data": {
    "customers": [
      {
        "customerId": "cust_BqaN6zApXCH",
        "createdAt": "2024-03-01T12:00:00.000000Z",
        "updatedAt": "2024-03-01T12:00:00.000000Z",
        "name": "Bebe Flatley",
        "firstName": "Bebe",
        "lastName": "Flatley",
        "companyName": "Cubby",
        "dateOfBirth": "1990-01-01",
        "military": false,
        "contact": {
          "address": "2055 Earnest Mountain",
          "address2": "Apt. 805",
          "city": "Johnston",
          "state": "Minnesota",
          "country": "USA",
          "zip": "15219",
          "email": "",
          "phone": "+15943590263",
        },
        "idType": "DRIVER_LICENSE | PASSPORT | STATE_ID | MILITARY_ID",
        "idNumber": "123456789",
        "communicationPreferences": {
          "sms": {
            "marketing": false,
            "suppressed": true,
            "suppressionReason": "OPTED_OUT | UNDELIVERABLE"   // null when suppressed is false
          },
          "email": {
            "marketing": true,
            "suppressed": false,
            "suppressionReason": null
          }
        },
        "leases": [
          "lease_V4w64pjUwVK"
        ],
        "unitNames": [
          "A117"
        ],
        "leads": [
          "lead_4a2da7d271a"
        ]
      }
    ],
    "leases": [
      {/* ... */}
    ],
    "leads": [
      {
        "leadId": "lead_4a2da7d271a",
        "createdAt": "2024-03-01T12:00:00.000000Z",
        "updatedAt": "2024-03-01T12:00:00.000000Z",
        "source": "WALK_IN",
        "status": "NEW",
        "pricingGroupId": "pg_4a2da7d271a",
        "message": "I'm interested in a 10x10 unit",
        "targetMoveInDate": "2024-03-01"
      }    
    ]
  }
}
       
```

Search for customers

### Required Properties

Exactly one of the following must be provided. Sending none, or more than one, is rejected with a `403`.

* `customerId` - limits results to a specific customer
* `organizationId` - limits results to customers in a particular organization
* `facilityId` - limits results to customers in a particular facility

### Optional Properties
* `name` - limits results to customers with a specific name
* `phone` - limits results to customers with a specific phone number
* `email` - limits results to customers with a specific email address
* `lease` - if provided, limits results to either customers with an active lease (`ACTIVE`) or customers with any lease (`ANY`)
* `lead` - if provided, limits results to customers with a specific lead status (`ACTIVE` or `ANY`)
* `updatedAfter` - limits results to customers whose `updatedAt` is **strictly after** the given UTC timestamp (ISO-8601, e.g. `2024-03-01T12:00:00.000000Z`). Use for incremental polling — pass the timestamp of your last sync to skip the boundary record on the next call.
* `updatedBefore` - limits results to customers whose `updatedAt` is **strictly before** the given UTC timestamp.
* `expansions` - an array of strings which can be used to include additional data in the response; supported for this
  endpoint are `leases` and `leads`

The `leases` expansion returns two fields on each customer: `leases`, the ids of every lease the customer has ever
held, and `unitNames`, the names of the units they currently occupy — the units of their active leases only. A
customer with no active lease comes back with an empty `unitNames`. Unit names are unique within a facility but not
across a portfolio, so a customer renting unit `A117` at two facilities has `A117` twice.

### Communication Preferences

Every customer object carries a `communicationPreferences` object recording, per channel, the contact preference Cubby
holds for that customer. It requires no expansion — a customer who has never expressed a preference is treated as opted
in to everything. It is PII, so it is skipped for API keys without the
[Personal Information](#personal-information) role.

It contains one object per channel — `sms` and `email` — each with the same three fields:

* `marketing` - whether the customer accepts promotional messages on that channel
* `suppressed` - whether the customer has asked, or been marked, to receive no automated messages on that channel
* `suppressionReason` - why the channel is suppressed; `null` when it is not

`marketing` and `suppressed` are independent, and together express three states:

| `marketing` | `suppressed` | The customer's recorded preference for that channel |
|-------------|--------------|-----------------------------------------------------|
| `true` | `false` | Everything, including promotions. **This is the default.** |
| `false` | `false` | Transactional messages only — receipts, payment and account notices, lien and collections notices. No promotions. |
| `false` | `true` | No automated messages. |

`marketing: true` with `suppressed: true` is contradictory and is never returned.

These fields report what the customer has asked for. Cubby's own automated messaging honours them, with three
exceptions:

* **Required notices.** A small set of notices a facility is obliged to send goes out on a suppressed channel anyway:
  lien and pre-lien notices, rent-change notices, and private policy and auto-pay method expiry notices.
* **Lead and reservation messages.** Rental quotes, and reservation confirmations, cancellations and reminders, follow
  the customer's own action on a reservation and are sent without consulting either field.
* **Facility workflows.** A facility can build its own automated messaging in Cubby's workflow builder. Workflow SMS
  honours both fields, but only when the facility has turned that option on for the workflow, and workflow email
  consults neither. On email in particular, treat `marketing` as the customer's stated wish rather than an enforced
  block.

So use these fields to decide what *you* send, and to segment out customers who have asked to be left alone; do not read
them as a guarantee that a customer has received nothing. Nothing enforces them on your behalf: `POST
/v1/messages/sms/send` and `POST /v1/messages/email/send` deliver to a suppressed channel without complaint, and
facility staff can contact a customer manually from the Cubby app on a suppressed channel — the app warns them that the
customer has opted out, but does not stop them.

`suppressionReason` is `null` whenever a channel is not suppressed. When it is suppressed, exactly one reason applies:

* `OPTED_OUT` - the customer asked to stop, or someone set the preference on their behalf: a carrier-level SMS opt-out
  (the customer replied `STOP`), a choice made in the tenant portal, or a preference set by facility staff or through
  this API. Honour it.
* `UNDELIVERABLE` - the transition that suppressed the channel was a failed delivery: an email hard bounce, a spam
  complaint (once a recipient reports a message as spam, the email provider rejects later sends to that address), or an
  invalid or unreachable phone number. It records *why the channel became suppressed*, and is not a statement that the
  customer still wants to hear from you — a spam complaint is itself a rejection, and because Cubby keeps one reason per
  channel and does not replace it, a customer who later asks to stop on an already-suppressed channel continues to be
  reported as `UNDELIVERABLE`. Treat it as a signal to investigate, never as permission to resume contact.

Read both fields together. `suppressed: true` on its own is not an opt-out — permanently suppressing a customer whose
phone number simply contains a typo loses a contactable customer — but `UNDELIVERABLE` on its own is not consent
either. Where it reflects contact details Cubby cannot reach, correcting them is the right response; where it reflects a
spam complaint or a later opt-out, there is nothing to correct. Resuming marketing on the strength of `UNDELIVERABLE`
alone is never right.

A carrier-level SMS opt-out is recorded when Cubby's next send to that customer is rejected, so `sms.suppressed` can
lag a customer's `STOP` by one message.

Suppression and its reason are read-only. `POST /v1/customers/update` sets the `marketing` flags through its own flat
`communicationPreferences` object (`smsMarketing` / `emailMarketing`); note that writing either flag for a customer
whose channel is currently suppressed lifts that suppression, and the channel receives transactional messages again.

### Customer Update

`POST /v1/customers/update`

> Request Body — customers/update

```json-doc
{
  "customerId": "cust_BqaN6zApXCH",
  "name": "Bebe Flatley",
  "contact": {
    "address": "2055 Earnest Mountain",
    "address2": "Apt. 805",
    "city": "Johnston",
    "zip": "15219"
  },
  "communicationPreferences": {
    "smsMarketing": true,
    "emailMarketing": false
  }
}
```
Updates customer information.  Only the fields that are to be updated need to be included in the request.

### Required Properties
* `customerId` - the ID of the tenant to update

### Optional Properties
* `name` - the name of the customer
* `companyName` - the company name of the customer
* `contact` - an object containing the customer's contact and address information:
  * `address` - the address of the customer
  * `address2` - the second line of the address of the customer
  * `city` - the city of the customer
  * `state` - the state of the customer
  * `country` - the country of the customer
  * `zip` - the zip code of the customer
  * `email` - the email address of the customer
  * `phone` - the phone number of the customer
* `dateOfBirth` - the date of birth of the customer
* `military` - a boolean indicating if the customer is military; `null` leaves it unchanged
* `idType` - the type of ID the customer has
* `idNumber` - the number of the ID the customer has
* `communicationPreferences` - an object controlling the customer's marketing opt-in per channel. Each flag is optional; omit a flag to leave that channel's current preference unchanged:
  * `smsMarketing` - a boolean; `true` opts in to promotional SMS, `false` records that the customer wants transactional SMS only
  * `emailMarketing` - a boolean; `true` opts in to promotional email, `false` records that the customer wants transactional email only

Writing either flag also lifts an existing suppression on that channel: a customer whose channel is `suppressed`
(see [Communication Preferences](#communication-preferences)) starts receiving transactional messages again. Read the
customer's current state from `POST /v1/customers/search` first if that matters to you.

## Leads

- [Leads Search](#leads-search)
- [Leads Create](#leads-create)
- [Leads Update](#leads-update)
- [Leads Get Checkout Link](#leads-get-checkout-link)

### Leads Search
`POST /v1/leads/search`

> Request Body — leads/search

```json-doc
{
  "where": {
    "facilityId": "fac_C7bSZyPT6fp"
  },
  "expansions": [ ... ]
}
```

> Response Body — leads/search

```json-doc
{
  "status": 200,
  "data": {
    "leads": [
      {
        "leadId": "lead_4a2da7d271a",
        "createdAt": "2024-03-01T12:00:00.000000Z",
        "updatedAt": "2024-03-05T09:30:00.000000Z",
        "source": "WALK_IN",
        "origin": "MANAGER",
        "status": "RESERVATION",
        "facilityId": "fac_C7bSZyPT6fp",
        "pricingGroupId": "pg_4a2da7d271a",
        "unitId": "unit_GfNkzV4itfk",
        "message": "I'm interested in a 10x10 unit",
        "targetMoveInDate": "2024-03-01",
        "customerId": "cust_BqaN6zApXCH",
        "coverageType": "ORGANISATION",
        "coverageLevelId": "covlevel_4a2da7d271a",
        "discounts": [ "discount_4a2da7d271a" ],
        "heldDiscountCode": "SPRING50",
        "heldDiscountId": "discount_4a2da7d271a",
        "rateType": "CUSTOM_RATE",
        "customRate": 14900,
        "reservedAt": "2024-03-03T15:42:00.000000Z",
        "convertedAt": null,
        "unqualifiedAt": null,
        "leaseMoveInDate": null
      }
    ],
    "customers": [
      {/* ... */}
    ],
    "units": [
      {/* ... */}
    ],
    "pricingGroups": [
      {/* ... */}
    ],
    "facilities": [
      {/* ... */}
    ]
  }
}
```

Search for leads by facility

### Required Properties

Exactly one of the following must be provided. Sending none, or more than one, is rejected with a `403`.

* `organizationId` - limits results to leads in a particular organization
* `facilityId` - limits results to leads in a particular facility
* `customerId` - limits results to leads for a particular customer
* `pricingGroupId` - limits results to leads for a particular pricing group
* `unitId` - limits results to leads for a particular unit
* `leadId` - limits results to a specific lead

### Optional Properties
* `updatedAfter` - limits results to leads whose `updatedAt` is **strictly after** the given UTC timestamp (ISO-8601, e.g. `2024-03-01T12:00:00.000000Z`). Use for incremental polling — pass the timestamp of your last sync to skip the boundary record on the next call.
* `updatedBefore` - limits results to leads whose `updatedAt` is **strictly before** the given UTC timestamp.
* `expansions` - an array of strings which can be used to include additional data in the response; supported for this 
endpoint are `facility`, `unit`, `pricingGroup` and `customer`

### Response Parameters
* `leadId` - the ID of the lead
* `createdAt` - the date and time the lead was created, as an ISO-8601 UTC timestamp (e.g. `2024-03-01T12:00:00.000000Z`)
* `updatedAt` - the date and time the lead was last updated, as an ISO-8601 UTC timestamp (e.g. `2024-03-01T12:00:00.000000Z`)
* `source` - the source of the lead. Can be one of the following:
  * `WALK_IN`
  * `CALL`
  * `CONTACT_FORM`
  * `ABANDONED_CHECKOUT`
  * `FAILED_CHECKOUT`
  * `RESERVED_CHECKOUT`
  * `WEBSITE_CHECKOUT`
  * `SMS_MESSAGE`
  * `WAITLIST_FORM`
  * `RESERVATION_FORM`
  * `WEBSITE`
  * `REFERRAL`
  * `SEARCH_ENGINE`
  * `DIGITAL_AD`
  * `BILLBOARD`
  * `PHYSICAL_AD`
  * `AI_VOICE_AGENT`
  * `SPAREFOOT`
  * `MOBILE_APP`
  * `KIOSK`
  * `BUSINESS_DEVELOPMENT`
  * `OTHER`
* `customSource` - a custom source for the lead, if `source` is `OTHER`
* `origin` - how the lead was created. Can be one of the following:
  * `MANAGER` - manually created by a manager (see `source` / `customSource` for the underlying channel)
  * `API` - created through the external API (e.g. `POST /v1/leads/create`)
  * `AI_VOICE_AGENT` - created by the AI voice agent
  * `CONTACT_FORM` - submitted through a website contact form
  * `WAITLIST_FORM` - submitted through a website waitlist form
  * `RESERVATION_FORM` - submitted through a website reservation form
  * `WEBSITE_CHECKOUT` - online checkout completed as a rental
  * `RESERVED_CHECKOUT` - contact details captured at the first step of a multi-step online checkout; nothing is reserved, even when `unitId` is set
  * `ABANDONED_CHECKOUT` - online checkout that was started but not completed
  * `FAILED_CHECKOUT` - online checkout that failed at payment
* `status` - the status of the lead. Can be one of the following:
  * `NEW`
  * `ON_HOLD`
  * `IN_PROGRESS_HOT`
  * `IN_PROGRESS_COLD`
  * `CONVERTED`
  * `UNQUALIFIED`
  * `DUPLICATE`
  * `RESERVATION` - the lead holds a reservation on its pricing group, pinned to `unitId` when a unit was named; `unitId` is cleared if that unit stops being available
* `facilityId` - the ID of the facility the lead is interested in
* `pricingGroupId` - the ID of the pricing group the lead is interested in
* `unitId` - the ID of the unit the lead is interested in
* `message` - a free text message about the lead
* `targetMoveInDate` - the target move-in date for the lead
* `customerId` - the ID of the customer associated with the lead
* `coverageType` - the protection-plan coverage selected on the lead. One of `NONE`, `ORGANISATION` (a facility coverage level), or `PRIVATE_POLICY`. `null` if no coverage has been set
* `coverageLevelId` - the ID of the selected coverage level when `coverageType` is `ORGANISATION`; otherwise `null`
* `discounts` - an array of discount-program IDs applied to the lead that a new lease can take now; an empty array when none are applied. A standard discount that has not started, has expired or is for existing leases only is left out, so every listed ID passes the discount checks of [Create Lease](#create-lease).
* `heldDiscountCode` - the discount code the lead holds, as the renter or staff entered it, or `null` when it holds none. Read-only
* `heldDiscountId` - the ID of the discount that `heldDiscountCode` gives, or `null` when the lead holds no code. Read-only. To apply it, list this ID in `discounts` on [Create Lease](#create-lease), [Checkout](#checkout) or [Get Move-In Charges](#get-move-in-charges); the lead does not add it by itself. The discount must still be available, as for any discount in `discounts`
* `rateType` - the quoted rate type on the lead. One of `WALK_IN_RATE`, `WEB_RATE`, or `CUSTOM_RATE`. `null` if unset
* `customRate` - the custom monthly rate (in cents) quoted on the lead when `rateType` is `CUSTOM_RATE`; otherwise `null`

The coverage, discount, and rate assignments above are returned regardless of whether they were set through the API or by staff in the Cubby app.

* `reservedAt` - ISO-8601 UTC timestamp when the lead most recently became a reservation, whether it was created as one or promoted into one later, or `null` if it never was one. It is not cleared when the reservation ends - read `status` for whether the hold is still live
* `convertedAt` - ISO-8601 UTC timestamp when the lead converted into a customer / lease, or `null` if it has not converted
* `unqualifiedAt` - ISO-8601 UTC timestamp when the lead was last archived as unqualified - for a lead archived out of a reservation, when the reservation was cancelled - or `null` if it has not been archived
* `leaseMoveInDate` - the start date of the lease created from this lead (`YYYY-MM-DD`), or `null` if no lease has been created

### Leads Create

`POST /v1/leads/create`

> Request Body — leads/create

```json-doc
{
  "organizationId": "org_4a2da7d271a",
  "customerId": "cust_BqaN6zApXCH",
  "source": "WALK_IN"
  "customSource": "Google Ads",
  "pricingGroupId": "pg_4a2da7d271a",
  "unitId": "unit_GfNkzV4itfk",
  "facilityId": "fac_C7bSZyPT6fp",
  "message": "I'm interested in a 10x10 unit",
  "targetMoveInDate": "2024-03-01",
  "reservation": false,
  "coverageLevelId": "covlevel_4a2da7d271a",
  "discounts": [ "discount_4a2da7d271a" ],
  "rateType": "CUSTOM_RATE",
  "customRate": 14900,
  "customer": {
      "name": "Bebe Flatley",
      "dateOfBirth": "1990-01-01",
      "military": false,
      "contact": {
        "address": "2055 Earnest Mountain",
        "address2": "Apt. 805",
        "city": "Johnston",
        "state": "Minnesota",
        "country": "USA",
        "zip": "15219",
        "email": "",
        "phone": "+15943590263"
      },
      "communicationPreferences": {
        "smsMarketing": true,
        "emailMarketing": false
      }
    }
}
```

> Response Body — leads/create

```json-doc
{
  "status": 200,
  "data": {
    "leadId": "lead_4a2da7d271a",
    "customerId": "cust_BqaN6zApXCH"
  }
}
```

Creates a new lead.  If `customerId` is not provided, a new customer will be created. A `customerId` must belong
to a customer of the organization in `organizationId`; a customer of another organization is rejected with a `400`.

The response returns the new lead's `leadId` and the `customerId` of the customer it belongs to. Keep the
`leadId` if you intend to follow the lead up: it is the id [Leads Update](#leads-update) takes, and the one
[Create Lease](#create-lease) and [Checkout](#checkout) accept as `leadId` to convert this specific lead.
`customerId` echoes the request when one was supplied, and is the id of the newly created customer when the
lead was created from a `customer` object — keep it to reuse that customer on a later call instead of
re-finding them with [Customers Search](#customers-search).

### Required Properties
* `organizationId` - the ID of the organization the lead belongs to.  At least one of `organizationId` or `facilityId` must be provided
* `facilityId` - the ID of the facility the lead is interested in.  Can be used instead of `organizationId` for facility-level API access.  At least one of `organizationId` or `facilityId` must be provided
* `source` - the source of the lead, which can be one of the following:
  * `WALK_IN`
  * `CALL`
  * `CONTACT_FORM`
  * `ABANDONED_CHECKOUT`
  * `FAILED_CHECKOUT`
  * `RESERVED_CHECKOUT`
  * `WEBSITE_CHECKOUT`
  * `SMS_MESSAGE`
  * `WAITLIST_FORM`
  * `RESERVATION_FORM`
  * `WEBSITE`
  * `REFERRAL`
  * `SEARCH_ENGINE`
  * `DIGITAL_AD`
  * `BILLBOARD`
  * `PHYSICAL_AD`
  * `AI_VOICE_AGENT`
  * `SPAREFOOT`
  * `MOBILE_APP`
  * `KIOSK`
  * `BUSINESS_DEVELOPMENT`
  * `OTHER`

If `source` is `OTHER`, `customSource` must be provided.

### Optional Properties
* `customerId` - the ID of an existing customer.  If not provided, a new customer will be created using the `customer` property
* `customSource` - a custom source for the lead.  Required if `source` is `OTHER`, otherwise ignored
* `unitId` - the ID of the unit the lead is interested in
* `pricingGroupId` - the ID of the pricing group the lead is interested in
* `message` - a free text message about the lead
* `targetMoveInDate` - the target move-in date for the lead
* `reservation` - a boolean indicating if the lead has a reservation, defaults to `false`. If `true`, `pricingGroupId` and `targetMoveInDate` must be provided
* `sendConfirmationEmail` - a boolean, defaults to `true`. When `true` or omitted, Cubby emails its reservation confirmation if the facility has that email turned on. Set it to `false` when you email the customer your own: Cubby then does not email its reservation confirmation for this reservation. `true` cannot turn on an email the facility has turned off. The text message still follows the facility's settings. Ignored when `reservation` is not `true`
* `coverageLevelId` - the ID of a facility coverage level to assign to the lead as its protection plan. The level must be active for the lead's facility
* `discounts` - an array of discount-program IDs to apply to the lead. Each must be active and available for the lead's pricing group, so `pricingGroupId` must also be provided
* `rateType` - the quoted rate type for the lead. One of `WALK_IN_RATE`, `WEB_RATE`, or `CUSTOM_RATE`. Setting `CUSTOM_RATE` requires the lead to have a facility or pricing group
* `customRate` - the custom monthly rate to quote, in cents. Required when `rateType` is `CUSTOM_RATE`; ignored otherwise
* `customer.communicationPreferences` - when creating a new customer, an object controlling the customer's marketing opt-in per channel. Each flag is optional; omit a flag to leave that channel at its default:
  * `smsMarketing` - a boolean; `true` opts in to promotional SMS, `false` records that the customer wants transactional SMS only
  * `emailMarketing` - a boolean; `true` opts in to promotional email, `false` records that the customer wants transactional email only
* `attribution` - the website visit that produced the lead. See [Lead Attribution](#lead-attribution)

### Lead Attribution

> Attribution object — leads/create, leases/create and leases/checkout

```json-doc
{
  "attribution": {
    "utmSource": "google",
    "utmMedium": "cpc",
    "utmCampaign": "boise-spring",
    "utmTerm": "storage units boise",
    "utmContent": "ad-variant-b",
    "gclid": "Cj0KCQiA...",
    "gbraid": "0AAAAAD...",
    "wbraid": "CjkKEQiA...",
    "msclkid": "a1b2c3d4e5f6...",
    "referrer": "https://www.google.com/",
    "landingPage": "https://www.example-storage.com/boise?utm_source=google&utm_medium=cpc",
    "gaMeasurementId": "G-ABC123XYZ",
    "gaClientId": "1234567890.1795600000",
    "gaSessionId": "1795600000"
  }
}
```

When a lead or lease comes from your own website, send `attribution` with the request that the visitor's form or
checkout makes. Every field is optional. Without `attribution`, nothing changes. No value makes the request fail:
text longer than Cubby stores is shortened, and a click ID or Google Analytics ID longer than Cubby stores is left
out.

#### Capturing the visit

On the first page of the visit, read:

* `landingPage` from `location.href`
* `referrer` from `document.referrer`
* the UTM parameters and click IDs from the query string of that page

Keep them, for example in `localStorage`, and send them when the visitor submits a form or checks out. Read them on
the first page only. On your form page, `document.referrer` is a page of your own site, and the visit would count as
`Direct`.

Send the UTM parameters and click IDs in their own fields. Cubby does not read them from `landingPage`.

Read the Google Analytics IDs when the visitor submits the form or checks out, not on the first page, so that
`gaSessionId` is the session that converted.

When the visitor comes back later, replace the stored visit unless the new one is direct: no UTM parameters, no
click ID, and no referrer from another site. Google Analytics also credits a conversion to the last visit that was
not direct.

Send `attribution` only on the request made during the visit. A later [Create Lease](#create-lease) for the same
lead, for example one made at your office, does not need it. The lease is then attributed to the lead's `source`.

#### How Cubby classifies the visit

Cubby records the visit on the lead, and on the lease when one is created, and works out its source, medium and
channel. Channels have Google Analytics' names, such as `Paid Search`, `Organic Social` or
`Email`:

* a Google Ads click (`gclid`, `gbraid` or `wbraid`) is `google` / `cpc`, `Paid Search`, and a Microsoft Ads click
  (`msclkid`) is `bing` / `cpc`, `Paid Search`, whatever the UTM parameters say
* otherwise UTM parameters are used as sent, and the channel follows from the kind of source (search engine, social
  network, video site, email, AI assistant) and medium (paid, display, social, organic, email, referral). Google
  Business Profile links tagged as `gbp`, `gmb` or `local` count as `Organic Search`
* otherwise the referrer decides: a search engine is `Organic Search`, a social network `Organic Social`, an email
  service or webmail `Email`, an AI assistant `AI Assistant`, another site `Referral`, and no referrer, or one from
  your own site, `Direct`

The `utmMedium` is the lead's **Marketing source** in Cubby's lead reports, as it is for leads from Cubby's
storefront. A visit without one leaves it empty, even a Google Ads click: Google's auto-tagging adds `gclid` but no
UTM parameters. Add `utm_medium` to your ad URLs to see those leads by marketing source.

No API endpoint returns the visit. If you have a Cubby BigQuery share, the visit is in your data:

* `customer_touches` has `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`, `gclid`,
  `traffic_source`, `traffic_medium` and `channel`. Its `source` is the UTM medium, or the lead's `source` without one
* `customer_touches` also has `site_ga_client_id` and `site_ga_session_id`, the IDs from your own Google Analytics.
  Join them to your Google Analytics BigQuery export, which has the rest of the visit, on `user_pseudo_id` =
  `site_ga_client_id` and the `ga_session_id` event parameter = `site_ga_session_id`. They do not join to Cubby's
  `ga_events`
* `leads` takes `marketing_source` from the lead's first touch when Cubby's Google Analytics has no session for it

Cubby stores the host of `referrer`, and the host and path of `landingPage`. Query strings are not stored.

### Attribution Properties
* `utmSource`, `utmMedium`, `utmCampaign`, `utmTerm`, `utmContent` - the UTM parameters of the landing page
* `gclid`, `gbraid`, `wbraid` - the Google Ads click ID of the landing page. Google adds `gbraid` or `wbraid`
  instead of `gclid` for some iOS traffic.
  Send each under its own name, not as `gclid`: any one of the three marks the visit as a Google Ads click
* `msclkid` - the Microsoft Ads click ID of the landing page
* `referrer` - the address of the page that sent the visitor to your site. For a visitor from an Android app, the
  `android-app://` address the browser reports
* `landingPage` - the address of the first page of the visit
* `gaMeasurementId` - the measurement ID (`G-...`) of your Google Analytics property
* `gaClientId` - your Google Analytics client ID for the visitor, from `gtag('get', '<measurement ID>', 'client_id', ...)`
* `gaSessionId` - your Google Analytics session ID, from `gtag('get', '<measurement ID>', 'session_id', ...)`. Read
  it when the visitor submits the form or checks out

### Leads Update

`POST /v1/leads/update`

> Request Body — leads/update

```json-doc
{
  "leadId": "lead_4a2da7d271a",
  "unitId": "unit_GfNkzV4itfk",
  "pricingGroupId": "pg_4a2da7d271a",
  "status": "IN_PROGRESS_HOT",
  "targetMoveInDate": "2024-03-01",
  "coverageLevelId": "covlevel_4a2da7d271a",
  "discounts": [ "discount_4a2da7d271a" ],
  "rateType": "CUSTOM_RATE",
  "customRate": 14900
}
```

Updates an existing lead. Only the fields to change need to be included: an omitted field is left unchanged, while an explicit `null` clears the value (where the field is clearable). The same validation rules as `leads/create` apply to the resulting lead, with one exception: when the lead holds a discount code whose discount has been deleted, deactivated or unassigned from the lead's pricing group, or is outside its dates, the update removes the code and that discount from the lead instead of rejecting the request, even when `discounts` lists it. When the discount was given a different code, the lead keeps it under the new code if `discounts` lists it, and loses it otherwise.

A lead that is already a reservation can be updated here, and its fields follow the same rules staff see in the Cubby app: a reservation keeps requiring a `pricingGroupId` and a `targetMoveInDate`, so neither can be cleared, and changing either keeps its rate quote in step. Moving a reservation to a different `unitId` or `pricingGroupId` re-checks availability the same way creating one does, so a unit another reservation already holds, or a fully booked pricing group, is rejected with a `400` unless the facility allows overbooking; restating the unit or group the reservation already holds is not a move and is always accepted.

The endpoint still performs no reservation transitions. On a reservation, `status` cannot be changed — leaving `RESERVATION` cancels the hold and records a cancellation reason, which this endpoint has no field for. Sending the status the reservation already has is accepted and does nothing, so writing back a whole lead object is fine. On any lead, `status` cannot be set to `RESERVATION`, nor to `CONVERTED` — a lead becomes converted only when a lease is created for it, which is what [Create Lease](#create-lease) and [Checkout](#checkout) do.

### Required Properties
* `leadId` - the ID of the lead to update

### Optional Properties
* `facilityId` - reassign the lead to a different facility
* `pricingGroupId` - the ID of the pricing group the lead is interested in
* `unitId` - the ID of the unit the lead is interested in
* `status` - the status of the lead. One of `NEW`, `ON_HOLD`, `IN_PROGRESS_HOT`, `IN_PROGRESS_COLD`, `UNQUALIFIED`, or `DUPLICATE`. `RESERVATION` and `CONVERTED` cannot be set through this endpoint, and no status change is accepted on a lead that is currently a reservation
* `source` - the source of the lead. Cannot be changed for leads originating from a contact form or abandoned checkout, and cannot be cleared
* `customSource` - a custom source for the lead. Required when `source` is `OTHER`
* `message` - a free text message about the lead
* `targetMoveInDate` - the target move-in date for the lead
* `coverageLevelId` - the ID of a facility coverage level to assign as the lead's protection plan; an explicit `null` clears coverage. The level must be active for the lead's facility
* `discounts` - an array of discount-program IDs to apply to the lead; an explicit `null` or empty array clears all discounts. Each must be active and available for the lead's pricing group
* `rateType` - the quoted rate type for the lead. One of `WALK_IN_RATE`, `WEB_RATE`, or `CUSTOM_RATE`. Setting `CUSTOM_RATE` requires the lead to have a facility or pricing group
* `customRate` - the custom monthly rate to quote, in cents. Required in the same request whenever `rateType` is set to `CUSTOM_RATE`; ignored otherwise

### Leads Get Checkout Link

`POST /v1/leads/get-checkout-link`

> Request Body — leads/get-checkout-link

```json-doc
{
  "leadId": "lead_4a2da7d271a"
}
```

> Response Body — leads/get-checkout-link

```json-doc
{
  "status": 200,
  "data": {
    "checkoutLink": "https://portal.example.com/checkout/1?token=abc123"
  }
}
```

Generates a link which can be sent to the customer to rent online: they review the quote held on the lead and pay
the move-in charges in the tenant portal. This is the link Cubby sends in its reservation confirmation
email and text message. Each request generates a new link, which expires after 30 days. AutoPay at this
checkout follows the storefront's AutoPay setting, as described under [Checkout Component](#checkout-component).

The request is rejected with a `400` when:
* the lead's status is `CONVERTED`, `UNQUALIFIED` or `DUPLICATE`
* the lead has no `pricingGroupId`. Set one with [Leads Update](#leads-update), then request the link again
* the lead's facility is not active on a storefront that has a tenant portal domain

### Required Properties
* `leadId` - the ID of the lead to generate a checkout link for

## Leases

- [Leases Search](#leases-search)
- [Leases Get Compliances](#leases-get-compliances)
- [Leases Get Rent Change Schedules](#leases-get-rent-change-schedules)
- [Leases Change Rents](#leases-change-rents)
- [Leases Update Rent Changes](#leases-update-rent-changes)
- [Leases Cancel Rent Changes](#leases-cancel-rent-changes)
- [Lease Update Alternative Contacts](#lease-update-alternative-contacts)
- [Get Upsells](#get-upsells)
- [Preview Charges](#preview-charges)
- [Get Move-In Charges](#get-move-in-charges)
- [Create Lease](#create-lease)
- [Checkout](#checkout)
- [Cancel Lease](#cancel-lease)
- [Schedule Move Out](#schedule-move-out)
- [Update Scheduled Move Out](#update-scheduled-move-out)
- [Get Payment Link](#get-payment-link)
- [Get Documents Link](#get-documents-link)
- [Get Documents](#get-documents)
- [Make Payment](#make-payment)
- [Add Charge](#add-charge)
- [Add Upsell](#add-upsell)
- [Remove Upsell](#remove-upsell)
- [Waive Charge](#waive-charge)
- [Issue Credit](#issue-credit)
- [Write Off Balance](#write-off-balance)
- [Refund Balance](#refund-balance)
- [Enable AutoPay](#enable-autopay)
- [Disable AutoPay](#disable-autopay)

### Leases Search
`POST /v1/leases/search`

> Request Body — leases/search

```json-doc
{
  "where": {
    "facilityId": "fac_C7bSZyPT6fp",
    "activeOnOrAfter": "2024-03-01",
    "activeOnOrBefore": "2024-03-31"
  },
  "expansions": [ ... ]
}
```

> Response Body — leases/search

```json-doc
{
  "status": 200,
  "data": {
    "leases": [
      {
        "leaseId": "lease_V4w64pjUwVK",
        "createdAt": "2024-03-01T12:00:00.000000Z",
        "updatedAt": "2024-03-01T12:00:00.000000Z",
        "moveInDate": "2024-03-06",
        "moveOutDate": null,
        "monthlyRentalAmount": 20800,
        "billingCycle": "MONTHLY",
        "paidThroughDate": "2024-03-06",
        "impliedPaidThroughDate": "2024-05-06",
        "prepaidBalance": 45344,
        "nextChargeAmount": 22672,
        "nextChargeDate": "2024-04-06",
        "delinquencyStartDate": null,
        "overlockNeeded": false,
        "alternativeContacts": [
          {
            "name": "Tyrell Maurice",
            "phone": "+122233344455",
            "email": "tyrel@test.test.test"
          }
        ],
        "coverage": {
          "coverageType": "ORGANISATION",
          "startDate": "2024-05-01",
          "coverageLevelId": "covlevel_4a2da7d271a",
          "premiumAmount": 1500,
          "coverageAmount": 100000
        },
        "coverageChange": {
          "coverageType": "ORGANISATION",
          "startDate": "2024-06-01",
          "coverageLevelId": "covlevel_341f3jNjKuf",
          "premiumAmount": 2000,
          "coverageAmount": 150000
        },
        "privatePolicyNumber": null,
        "privatePolicyExpirationDate": null,
        "coverageAutoenrollable": true,
        "privatePolicyDocument": null,
        "unitContents": "Personal vehicle",
        "storingVehicle": true,
        "vehicle": {
          "type": "SEDAN | SUV | TRUCK | RV | TRAILER | BOAT | PLANE | MOTORCYCLE | OTHER",
          "licenseNumber": "ABC123",
          "state": "MN"
        },
        "customerId": "cust_BqaN6zApXCH",
        "unitId": "unit_GfNkzV4itfk",
        "pricingGroupId": "pg_4a2da7d271a",
        "facilityId": "fac_C7bSZyPT6fp",
        "rentChangeScheduledDate": "2024-06-01",
        "rentChangeNewRentAmount": 22000,
        "scheduledMoveOut": {
          "moveOutDate": "2024-07-01",
          "noticeGivenDate": "2024-06-01",
          "moveOutReason": "OTHER",
          "customReason": "Moving to a new city",
          "moveOutTime": "MORNING"
        }
      }
    ],
    "tenants": [
      {/* ... */}
    ],
    "units": [
      {/* ... */}
    ],
    "pricingGroups": [
      {/* ... */}
    ],
    "facilities": [
      {/* ... */}
    ],
    "ledgers": [
      {/* ... */}
    ],
    "compliances": [
      {/* ... */}
    ],
    "recurringFees": [
      {
        "leaseId": "lease_V4w64pjUwVK",
        "feeId": "fee_8kQwPz3LmTr",
        "createdAt": "2024-03-01T12:00:00.000000Z",
        "name": "Smart Unit Service",
        "amount": 1200
      }
    ]
  }
}
```

Returns metadata for leases at co-managed facilities

### Required Properties

Exactly one of the following must be provided. Sending none, or more than one, is rejected with a `403`.

* `leaseId` - limits results to a specific lease
* `facilityId` - limits results to leases in a particular facility
* `customerId` - limits results to leases for a particular customer

### Optional Properties
* `activeOnOrAfter` - limits results to leases which are active on or after a specific date
* `activeOnOrBefore` - limits results to leases which are active on or before a specific date
* `updatedAfter` - limits results to leases whose `updatedAt` is **strictly after** the given UTC timestamp (ISO-8601, e.g. `2024-03-01T12:00:00.000000Z`). Use for incremental polling — pass the timestamp of your last sync to skip the boundary record on the next call.
* `updatedBefore` - limits results to leases whose `updatedAt` is **strictly before** the given UTC timestamp.
* `coverageType` - limits results to leases whose current `coverage.coverageType` is the given value:
  `ORGANISATION`, `PRIVATE_POLICY` or `NONE`. Omitted or `null` returns leases of every coverage type
* `expansions` - an array of strings which can be used to include additional data in the response; supported for this
* endpoint are `facility`, `unit`, `pricingGroup`, `ledger`, `customer`, `compliance`, `recurringFee`, `accessCode`
  (the access codes of the returned leases' customers, as returned by [Access Codes Search](#access-codes-search))

### Response Properties
* `createdAt` - the date and time the lease was created, as an ISO-8601 UTC timestamp (e.g. `2024-03-01T12:00:00.000000Z`)
* `updatedAt` - the date and time the lease was last updated, as an ISO-8601 UTC timestamp (e.g. `2024-03-01T12:00:00.000000Z`)
* `moveOutDate` - the date the lease ended (YYYY-MM-DD). `null` while the lease is active; a scheduled move-out is in
  `scheduledMoveOut`
* `billingCycle` - the cycle the lease is charged on: `WEEKLY`, `BI_WEEKLY`, `DAYS_28`, `MONTHLY`, `QUARTERLY`,
  `BI_ANNUAL` or `ANNUAL`. Usually the same as the facility's `billingCycle`, but it can differ. See
  [Billing Cycles](#billing-cycles)
* `monthlyRentalAmount` - the lease's rent in cents, per one billing cycle of the lease's **facility**, not of the
  lease. Despite the name, it is a 28-day amount at a `DAYS_28` facility. When the lease's `billingCycle` differs from
  its facility's, convert it as described in [Billing Cycles](#billing-cycles) to get the rent the customer is charged
  per period
* `nextChargeAmount` - total amount that will be charged on `nextChargeDate` including insurance, additional fees and taxes. Will be populated only when searching by `leaseId` or `customerId`. It is the actual charge, so it is already in the lease's own `billingCycle`
* `rentChangeNewRentAmount` - the rent in cents after the scheduled rent change, per one billing cycle of the lease's
  facility, like `monthlyRentalAmount`
* `paidThroughDate` - the last day covered by the charges that have posted to the lease and been paid
* `prepaidBalance` - the lease's prepaid (credit) balance in cents: money received ahead of charges that have not posted yet. `0` when the lease holds none
* `impliedPaidThroughDate` - the last day the lease would be paid through once `prepaidBalance` is applied to the lease's upcoming recurring charges (rent, coverage, recurring fees and their taxes, at the current rates). Will be populated only when searching by `leaseId` or `customerId`. See [Paid-through date and prepayments](#paid-through-date-and-prepayments)
* `autoPayRequired` - `true` when the lease requires AutoPay: it moved in through a storefront whose AutoPay at
  checkout is set to "Required", or it was marked when its facility was imported. The tenant can't turn AutoPay
  off in the tenant portal. A manager in Cubby, [Disable AutoPay](#disable-autopay), or
  [Schedule Move Out](#schedule-move-out) or [Update Scheduled Move Out](#update-scheduled-move-out) with
  `disableAutoPay` set to `true` lifts the requirement
* `coverage` - the current coverage details for the lease:
  * `coverageType` - the type of coverage, which can be `ORGANISATION` for organization-provided coverage,`PRIVATE_POLICY` for tenant-provided coverage or `NONE` for no coverage required
  * If `coverageType` is `ORGANISATION`:
    * `startDate` - the date the coverage started
    * `coverageLevelId` - the ID of the coverage level for the lease
    * `premiumAmount` - the current premium amount in cents, per one billing cycle of the lease's facility
    * `coverageAmount` - the current coverage amount in cents
* `coverageChange` - the next scheduled coverage change for the lease, if such change exists:
  * `coverageType` - the type of coverage for the upcoming change, which can be `ORGANISATION` for organization-provided coverage,`PRIVATE_POLICY` for tenant-provided coverage or `NONE` for no coverage required
  * `startDate` - the date the coverage change will take effect
  * `coverageLevelId` - the ID of the new coverage level for the lease, if the coverage change is to organization-provided coverage
  * `premiumAmount` - the new premium amount in cents, per one billing cycle of the lease's facility
  * `coverageAmount` - the new coverage amount in cents
* `privatePolicyNumber` - the policy number of the customer's own insurance, as entered in Cubby. Empty when none was entered
* `privatePolicyExpirationDate` - the expiration date of the customer's own insurance (YYYY-MM-DD), or `null`
* `coverageAutoenrollable` - `false` when the lease is blocked from enrollment; [Coverage Enroll](#coverage-enroll)
  rejects it
* `privatePolicyDocument` - the customer's proof of their own insurance, or `null` when none is on file or the lease is
  on a coverage plan. A lease can have this document without `privatePolicyNumber` or `privatePolicyExpirationDate`:
  * `status` - `PENDING_APPROVAL` (not reviewed yet), `APPROVED` or `REJECTED`
  * `uploadedAt` - when the document was uploaded, as an ISO-8601 UTC timestamp
* `scheduledMoveOut` - details about a scheduled move-out for the lease, if one exists:
  * `moveOutDate` - the date the tenant will move out (YYYY-MM-DD)
  * `noticeGivenDate` - the date the tenant gave notice (YYYY-MM-DD)
  * `moveOutReason` - the reason for moving out; one of `NONE`, `CANT_AFFORD`, `NO_NEED`, `MOVING`, `CONSOLIDATING`, `BAD_EXPERIENCE`, `AUCTION`, or `OTHER`
  * `customReason` - a custom reason for the move-out, present when `moveOutReason` is `OTHER`
  * `moveOutTime` - the preferred time of day for the move-out; one of `MORNING`, `LUNCHTIME`, `AFTERNOON`, `EVENING`, or `ANYTIME`
* `alternativeContacts` - the lease's alternative contacts, each containing:
  * `name` - the contact's name
  * `email` - the contact's email address
  * `phone` - the contact's phone number
  * `address`, `address2`, `city`, `state`, `country`, `zip` - the contact's mailing address
  * `note` - a note about the contact

With the `recurringFee` expansion, `recurringFees` lists the recurring fees set on each returned lease, including fees
not charged yet. Adding or removing a recurring fee does not change the lease's `updatedAt`:
* `leaseId` - the lease the fee is set on
* `feeId` - the fee's ID
* `createdAt` - when the fee was added to the lease, as an ISO-8601 UTC timestamp
* `name` - the fee's name as shown to customers
* `amount` - the fee in cents, per one billing cycle of the lease's facility, like `monthlyRentalAmount`

### Paid-through date and prepayments

A payment larger than the lease's outstanding balance does not move `paidThroughDate` or `nextChargeDate`. The
excess is held as `prepaidBalance`, and Cubby applies it to each charge as that charge posts on its charge date.
`paidThroughDate` therefore only covers charges that have already posted.

`impliedPaidThroughDate` answers "how far ahead is this customer paid?". It is the date the lease's current
`prepaidBalance` reaches when it is applied to the upcoming recurring charges, one billing period at a time, and it
only counts whole periods the balance fully covers. It is the same date the Cubby app shows as the implied
paid-through date on the lease, and the one the `${Lease.ImpliedPaidThroughDate}` template variable prints.

* When the lease holds no prepaid balance, or the balance does not cover one full period, `impliedPaidThroughDate`
  equals `paidThroughDate`.
* When the lease has an outstanding balance, that balance is settled from the prepaid balance first.
* The date is an estimate at the current rates. A scheduled rent change, a coverage change or a new fee changes what
  the balance covers when it takes effect.
* `impliedPaidThroughDate` is populated only when [Leases Search](#leases-search) is scoped by `leaseId` or
  `customerId`. It is `null` when the search is scoped by `facilityId`, and on the lease objects returned by other
  endpoints. `prepaidBalance` is always populated.

For example, a lease is charged $226.72 on the 1st of each month and is paid through 2024-03-31. The customer pays
$453.44 on 2024-03-15. The lease then reports `paidThroughDate` `2024-03-31`, `prepaidBalance` `45344` and
`impliedPaidThroughDate` `2024-05-31`. When the 2024-04-01 charge posts, the prepaid balance pays it:
`paidThroughDate` becomes `2024-04-30` and `prepaidBalance` becomes `22672`.


### Leases Get Compliances

`POST /v1/leases/get-compliances`

> Request Body — leases/get-compliances

```json-doc
{
  "leaseIds": [
    "lease_V4w64pjUwVK"
  ]
}
```

> Response Body — leases/get-compliances

```json-doc
{
  "status": 200,
  "data": {
    "compliances": [
      {
        "leaseId": "lease_V4w64pjUwVK",
        "documents": [
          {
            "type": "LEASE_AGREEMENT | COVERAGE | IDENTITY | VEHICLE",
            "status": "NOT_REQUIRED" | "INCOMPLETE" | "PENDING_APPROVAL" | "SIGNATURE_NEEDED" | "REJECTED" | "APPROVED"
          }
        ],
        "otherDocuments": [
          {
            "name": "Storage Defender Terms",
            "status": "PENDING_APPROVAL" | "SIGNATURE_NEEDED" | "REJECTED" | "APPROVED"
          }
        ]
      },
      {/* ... */}
    ]
  }
}
```

Returns the compliance status for leases

Statuses are returned for ended leases too. The customer can act on `INCOMPLETE`, `SIGNATURE_NEEDED` or `REJECTED`
only while the lease is active.

### Required Properties
* `leaseIds` - an array of lease IDs to get compliance status for

### Response Parameters
* `leaseId` - the ID of the lease
* `documents` - an array of documents required for the lease to be compliant, each containing
* `type` - the type of the document, which can be one of the following:
  * `LEASE_AGREEMENT`
  * `COVERAGE`
  * `IDENTITY`
  * `VEHICLE`
* `status` - the status of the document, which can be one of the following:
  * `NOT_REQUIRED` - the lease does not need this document
  * `INCOMPLETE` - the document is required and the customer has not completed it
  * `PENDING_APPROVAL` - signed or uploaded by the customer, waiting for staff approval
  * `SIGNATURE_NEEDED` - waiting for the customer to sign
  * `REJECTED` - rejected by staff; the customer needs to provide it again
  * `APPROVED`
* `otherDocuments` - an array of the lease's other documents, such as the terms paired with an optional upgrade or a
  document added by staff, each containing
  * `name` - the name of the document
  * `status` - the status of the document, which can be one of the following:
    * `SIGNATURE_NEEDED` - waiting for the customer to sign
    * `PENDING_APPROVAL` - signed by the customer, waiting for staff approval
    * `REJECTED`
    * `APPROVED`

### Leases Get Rent Change Schedules

`POST /v1/leases/get-rent-change-schedules`

> Request Body — leases/get-rent-change-schedules

```json-doc
{
  "leaseIds": [
    "lease_V4w64pjUwVK"
  ]
}
```

> Response Body — leases/get-rent-change-schedules

```json-doc
{
  "status": 200,
  "data": {
    "rentChangeSchedules": [
      {
        "leaseId": "lease_V4w64pjUwVK",
        "rentChangeDate": "2024-06-01",
        "noticeDate": "2024-05-02",
        "rentChangeDates": [
          { "rentChangeDate": "2024-06-01", "noticeDate": "2024-05-02", "isDefault": true },
          { "rentChangeDate": "2024-07-01", "noticeDate": "2024-06-01", "isDefault": false },
          {/* ... one entry per billing date, up to 12 months from today ... */}
        ]
      },
      {/* ... */}
    ]
  }
}
```

Returns the dates on which a rent change can take effect for each lease.

A rent change takes effect on one of the lease's billing dates. The **default date** is the earliest billing date that
still leaves the facility's full notice period. A rent change can take effect on the default date or on any later
billing date up to 12 months from today.
While a change of the lease's billing day is pending, only the default date is allowed.

The **notice date** follows from the date and the facility's rent change notice setting: the date minus the notice
period, today (or tomorrow when no send remains today) for immediate notices, or `null` when the facility sends no
notice.

### Required Properties
* `leaseIds` - an array of lease IDs to get rent change schedules for

### Response Parameters
* `leaseId` - the ID of the lease
* `rentChangeDate` - the default date
* `noticeDate` - the notice date for the default date
* `rentChangeDates` - every date the rent change can take effect on, earliest first. Each entry contains:
  * `rentChangeDate` - a billing date of the lease
  * `noticeDate` - the notice date for that date
  * `isDefault` - `true` for the default date, `false` for every other date

### Leases Change Rents

`POST /v1/leases/change-rents`

> Request Body — leases/change-rents

```json-doc
{
  "leases": [
    {
      "leaseId": "lease_V4w64pjUwVK",
      "newRentAmount": 22000,
      "rentChangeDate": "2024-07-01",
      "noticeDate": "2024-06-01"
    }
  ]
}
```

Schedules a rent change for each lease. A lease can have only one scheduled rent change; to change it, use
[Leases Update Rent Changes](#leases-update-rent-changes). The date must be one of the lease's `rentChangeDates` from
[Leases Get Rent Change Schedules](#leases-get-rent-change-schedules).

The request is all or nothing: if any lease fails, nothing is scheduled, and `errors` has one message per failed
lease.

### Required Properties
* `leases` - a non-empty array of lease rent change objects, each containing:
  * `leaseId` - the ID of the lease to change the rent for
  * `newRentAmount` - the new rent amount in cents

### Optional Properties
  * `rentChangeDate` - the date the rent change takes effect. It must be one of the lease's `rentChangeDates`. If
  not provided, the default date is used.
  * `noticeDate` - the notice date you expect, as returned by the get rent change schedules endpoint. You cannot
  choose the notice date: it is always the notice date for `rentChangeDate`. If you send it and it is different, the
  lease fails.

### Leases Update Rent Changes

`POST /v1/leases/update-rent-changes`

> Request Body — leases/update-rent-changes

```json-doc
{
  "leases": [
    {
      "leaseId": "lease_V4w64pjUwVK",
      "newRentAmount": 23000,
      "rentChangeDate": "2024-08-01"
    }
  ]
}
```

Changes the amount, and optionally the date, of each lease's scheduled rent change, before or after its notice is
sent. A new date follows the rules of [Leases Change Rents](#leases-change-rents) and gets a new notice date. If you
leave out `rentChangeDate`, the date does not change.

If Cubby already sent a notice for the rent change, by email or through Cubby's mail service, Cubby emails the tenant
a replacement notice at the next hourly send outside tenant quiet hours, also at a facility that now sends no notices.
If the new amount is higher than the amount in the last notice, the date must be on or after the default date. The
update fails if the replacement notice would go out after the day the rent change starts; the message names the first
date it can move to.

The request is all or nothing, with one message per failed lease.

### Required Properties
* `leases` - a non-empty array of lease rent change objects, each containing:
  * `leaseId` - the ID of the lease whose scheduled rent change to update
  * `newRentAmount` - the new rent amount in cents

### Optional Properties
  * `rentChangeDate` - the new date. It must be one of the lease's `rentChangeDates`, or the date already scheduled. If
  not provided, the date does not change.
  * `noticeDate` - the notice date you expect. If you send it and it is different, the lease fails.

### Leases Cancel Rent Changes

`POST /v1/leases/cancel-rent-changes`

> Request Body — leases/cancel-rent-changes

```json-doc
{
  "leaseIds": [
    "lease_V4w64pjUwVK"
  ]
}
```

Cancels scheduled rent changes for leases

### Lease Update Alternative Contacts

`POST /v1/leases/update-alternative-contacts`

> Request Body — leases/update-alternative-contacts

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "alternativeContacts": [
    {
      "name": "Tyrell Maurice",
      "phone": "+122233344455",
      "email": "tyrel@test.test.test"
    }
  ]
}
```

Updates the alternative contacts for a lease

### Required Properties
* `leaseId` - the ID of the lease to update
* `alternativeContacts` - an array of alternative contacts


### Get Upsells

`POST /v1/leases/get-upsells`

> Request Body — leases/get-upsells

```json-doc
{
  "unitId": "unit_GfNkzV4itfk",
  "rentAmount": 20800
}
```

> Response Body — leases/get-upsells

```json-doc
{
  "status": 200,
  "data": {
    "upsells": [
      {
        "feeId": "fee_3kLmN2pQrSt",
        "name": "Climate Control Upgrade",
        "description": "Keeps your unit between 55°F and 85°F year-round",
        "amount": 1500
      },
      {
        "feeId": "fee_8XyZab9CdEf",
        "name": "Premium Access Hours",
        "description": "24/7 facility access",
        "amount": 500
      }
    ]
  }
}
```

Returns the optional upsell (upgrade) recurring fees available for a unit or an existing lease. Only active fees
configured as optional upgrades on the unit's pricing group are returned. The `amount` is the recurring charge per
billing cycle; for percentage-based fees it is computed against `rentAmount`.

For a new lease, send `unitId`. Opt into an upsell at move-in by passing its `feeId` in the `upsellFeeIds` array of
[Get Move-In Charges](#get-move-in-charges), [Create Lease](#create-lease), or [Checkout](#checkout).

For an existing lease, send `leaseId`. The list does not mark the upsells the lease already has; compare `feeId` with
the lease's `recurringFees` from the `recurringFee` expansion of [Leases Search](#leases-search). An upsell the lease
has but the operator no longer offers is not listed. Add or remove an upsell with [Add Upsell](#add-upsell) and
[Remove Upsell](#remove-upsell).

An upsell can come with terms the customer has to sign. When such an upsell is added to a lease, its
document is attached to the lease for signature automatically; no separate call is needed. Its status
is reported in `otherDocuments` of [Leases Get Compliances](#leases-get-compliances).

### Required Properties

Exactly one of the following must be provided. Sending neither, or both, is rejected with a `403`.

* `unitId` - the ID of the unit, for a new lease
* `leaseId` - the ID of an existing lease

### Optional Properties
* `rentAmount` - the rent amount to use as the base when computing percentage-based fee amounts. Defaults to the pricing group's standard rate for `unitId`, and to the lease's rent for `leaseId`. With `unitId`, pass the same value here as on [Get Move-In Charges](#get-move-in-charges) or [Create Lease](#create-lease) to get a preview that matches the billed amount.

### Preview Charges

`POST /v1/leases/preview-charges`

> Request Body — leases/preview-charges

```json-doc
{
  "leaseId": "lease_jOi8joH3Hu",
  "prepayMonths": 3,
  "paymentMethodId": "pm_V4w64pjUwVK"
}
```

> Response Body — leases/preview-charges

```json-doc
{
  "status": 200,
  "data": {
    "subtotal": 16710,
    "tax": 1545,
    "totalBeforePayments": 18255,
    "totalPaid": 0,
    "prepaidBalance": 0,
    "total": 18255,
    "charges": [
      {
        "type": "RENT",
        "displayName": "Rent",
        "description": "$61.00 (monthly rate) x 3 months",
        "accruesOn": "2026-06-01",
        "accruesThrough": "2026-08-31",
        "amount": 12810,
        "undiscountedAmount": 18300,
        "discounts": [ "Summer Special" ]
      },
      {
        "type": "INSURANCE",
        "displayName": "Coverage",
        "description": "",
        "accruesOn": "2026-06-01",
        "accruesThrough": "2026-08-31",
        "amount": 2400,
        "undiscountedAmount": 2400,
        "discounts": []
      },
      {
        "type": "FEES",
        "displayName": "Admin Fee",
        "description": "",
        "amount": 1500,
        "undiscountedAmount": 1500,
        "discounts": []
      }
    ]
  }
}
```

Returns a charges breakdown for an existing lease. With no `prepayMonths`, it returns the lease's current
outstanding charges. When `prepayMonths` is provided, the response also includes the projected charges for
prepaying that many billing periods, so `total` reflects the full cost to bring the lease current and
prepay ahead. Any amount already paid toward the outstanding charges (`totalPaid`) and the lease's prepaid
credit balance (`prepaidBalance`) are deducted from `totalBeforePayments` to produce `total`, so `total` is
the amount that would actually be collected. Projected charges account for discounts applied to the specific
months they cover (not averaged across the period), coverage premiums, recurring fees, and taxes. All
monetary values are in cents.

When `paymentMethodId` is supplied and resolves to a credit-card method at a facility with credit-card
processing fees configured, the fee is added to the breakdown (as a `FEES` charge) and included in
`subtotal`, `tax`, `totalBeforePayments`, and `total`, so `total` equals the `amount` to send to
[Make Payment](#make-payment) with that method to fully settle the charges. Omit `paymentMethodId` (or
supply a non-credit method, or a facility with no fee configured) to get the fee-free charges.

### Required Properties
* `leaseId` - the ID of the lease

### Optional Properties
* `prepayMonths` - the number of billing periods to prepay. Omit (or `null`) to return only the current
  outstanding charges. Defaults to `null`.
* `paymentMethodId` - a saved payment method to preview the payment against. When it is a credit-card method
  and the facility has credit-card processing fees configured, the returned totals include that fee. Must
  belong to the lease's customer. Omit (or `null`) to exclude credit-card fees. Defaults to `null`.

### Response Parameters
| Parameter | Description |
| -- | -- |
| `subtotal` | Subtotal in cents before tax |
| `tax` | Tax amount in cents |
| `totalBeforePayments` | Charges in cents before deducting payments and prepaid balance (`subtotal` + `tax`) |
| `totalPaid` | Amount in cents already paid toward the outstanding charges |
| `prepaidBalance` | The lease's prepaid (credit) balance in cents, applied to offset the charges |
| `total` | Amount in cents still owed, after deducting `totalPaid` and `prepaidBalance` (floored at zero) |
| `charges[].type` | Charge category. One of `RENT`, `INSURANCE`, `FEES`, `DEPOSIT`. Taxes are summed into `tax` and discounts are folded into the parent charge's `discounts`, so they are not returned as separate charges |
| `charges[].displayName` | Human-readable name of the charge |
| `charges[].description` | Charge description, may be empty. A prepaid charge on a monthly lease reads `"$61.00 (monthly rate) x 3 months"`; on a weekly, bi-weekly or 28-day lease it reads `"$61.00 (period rate) x 3 periods"` |
| `charges[].accruesOn` | Charge period start date (ISO-8601), omitted for point charges |
| `charges[].accruesThrough` | Charge period end date (ISO-8601), omitted for point charges |
| `charges[].amount` | Charge amount in cents, after discounts |
| `charges[].undiscountedAmount` | Charge amount in cents, before discounts |
| `charges[].discounts` | Names of the discount programs applied to the charge |

### Error Conditions
* `404` - the lease was not found

### Get Move-In Charges

`POST /v1/leases/get-move-in-charges`

> Request Body — leases/get-move-in-charges

```json-doc
{
  "unitId": "unit_GfNkzV4itfk",
  "moveInDate": "2024-03-06",
  "rentAmount": 20800,
  "coverageLevelId": "covlevel_4a2da7d271a",
  "chargeDeposit": true,
  "chargeMoveInFee": true,
  "taxExempt": false,
  "storingVehicle": true,
  "discounts": [ "discount_JgNkzV4itfk" ],
  "upsellFeeIds": [ "fee_3kLmN2pQrSt" ],
  "products": [ { "productId": "prod_8XyZab9CdEf", "quantity": 1 } ]
}
```

> Response Body — leases/get-move-in-charges

```json-doc
{
  "status": 200,
  "data": {
    "subtotal": 35676,
    "tax": 3018,
    "total": 38694,
    "charges": [
      {
        "accruesOn": "2024-10-21",
        "accruesThrough": "2024-11-20",
        "type": "RENT",
        "displayName": "Rent",
        "description": "",
        "amount": 21000,
        "undiscountedAmount": 21000,
        "discounts": []
      },
      {
        "type": "COVERAGE",
        "displayName": "Coverage",
        "description": "",
        "accruesOn": "2024-10-21",
        "accruesThrough": "2024-11-20",
        "amount": 800,
        "undiscountedAmount": 800,
        "discounts": []
      },
      {
        "type": "FEES",
        "displayName": "Move-in Fee",
        "description": "",
        "amount": 2500,
        "undiscountedAmount": 2500,
        "discounts": []
      },
      {
        "type": "DEPOSIT",
        "displayName": "Security Deposit",
        "description": "",
        "amount": 10000,
        "undiscountedAmount": 10000,
        "discounts": []
      },
      {
        "type": "RETAIL_SALES",
        "displayName": "Disc Lock 70mm",
        "description": "",
        "productId": "prod_8XyZab9CdEf",
        "quantity": 1,
        "unitPrice": 1376,
        "amount": 1376,
        "undiscountedAmount": 1376,
        "discounts": []
      }
    ]
  }
}
```

Returns the charges for a lease move-in.

Merchandise can be added to the move-in with `products`. Each product appears as its own entry in `charges`
with `type` `RETAIL_SALES`, the product name as `displayName`, and `productId`, `quantity`, `unitPrice` and
the line `amount` (`unitPrice` × `quantity`, before tax). Sales tax on merchandise is included in `tax`, so
`total` is the full amount a [Checkout](#checkout) with the same `products` will charge. Merchandise is
taxed under the facility's retail tax rules regardless of `taxExempt`, which applies to the lease charges only.
Prices come from
[Products Search](#products-search) at the time of the call and are not reserved; if a price changes before
checkout, the checkout total will differ and the checkout is rejected.

### Required Properties
* `unitId` - the ID of the unit
* `moveInDate` - the date the tenant is moving in
* `rentAmount` - the rent amount

### Optional Properties
* `coverageLevelId` - the ID of the coverage level, defaults to `null`
* `chargeDeposit` - a boolean indicating if the deposit should be charged, defaults to `true`
* `chargeMoveInFee` - a boolean indicating if the move-in fee should be charged, defaults to `true`
* `taxExempt` - a boolean indicating if the charges are tax exempt, defaults to `false`
* `storingVehicle` - a boolean indicating whether the tenant is storing a vehicle. Determines which tax category applies to rent, so it should match the value sent to [Create Lease](#create-lease) / [Checkout](#checkout) to get a matching total. Defaults to the unit's pricing group parking setting.
* `discounts` - an array of discount IDs, defaults to `[]`
* `upsellFeeIds` - an array of upsell fee IDs to include as recurring charges on the lease. Each ID must come from [Get Upsells](#get-upsells) for the same `unitId`; passing a fee that is not an active optional upgrade for the unit returns a `400` error. Defaults to `[]`.
* `products` - an array of merchandise to sell with the move-in, defaults to `[]`. Each entry has:
  * `productId` - the ID of the product, from [Products Search](#products-search) for the unit's facility
  * `quantity` - the number of units, a positive integer. The quantities across all of `products` may not add up to more than 2,000.

### Error Conditions
* `400` - a `productId` appears more than once in `products`; the message names the product
* `400` - a `quantity` is not a positive integer, or the quantities across `products` add up to more than 2,000
* `404` - a `productId` is not sold at the unit's facility: it is unknown, archived, priced at zero, or assigned to another facility; the message names the product

### Create Lease

`POST /v1/leases/create`

Creates a new lease without collecting payment. Use this endpoint when payment is handled
separately or is not required at move-in time. To create a lease and collect payment in a
single step, use the [Checkout](#checkout) endpoint instead.

Merchandise cannot be sold without a payment, so this endpoint does not accept `products`;
sending a non-empty `products` array returns a `400` error. Use [Checkout](#checkout) to sell
merchandise with the lease.

At a facility that does not allow overbooking, a rental is rejected with a `400` and the error
`Pricing group is fully booked.` when the pricing group's reservations already claim every
free unit. The message does not change, so a client can match on it to recognise this
rejection. A customer converting their own reservation is never rejected for it.
`rentableUnits` on [Pricing Group Search](#pricing-group-search) already accounts for
reservations, so offer a group only while it is above `0`.

> Request Body — leases/create (existing customer)

```json-doc
{
  "unitId": "unit_GfNkzV4itfk",
  "moveInDate": "2024-03-06",
  "rentAmount": 20800,
  "customerId": "cust_BqaN6zApXCH",
  "leadId": "lead_7pQvR2xTmWs",
  "coverageLevelId": "covlevel_4a2da7d271a",
  "chargeDeposit": true,
  "chargeMoveInFee": true,
  "taxExempt": false,
  "storingVehicle": true,
  "discounts": [ "discount_JgNkzV4itfk" ],
  "upsellFeeIds": [ "fee_3kLmN2pQrSt" ],
  "source": "WEBSITE",
  "customSource": null
}
```

> Request Body — leases/create (new customer)

```json-doc
{
  "unitId": "unit_GfNkzV4itfk",
  "moveInDate": "2024-03-06",
  "rentAmount": 20800,
  "customer": {
    "name": "Bebe Flatley",
    "contact": {
      "address": "2055 Earnest Mountain",
      "address2": "Apt. 805",
      "city": "Johnston",
      "state": "Minnesota",
      "country": "USA",
      "zip": "15219",
      "email": "bebe.flatley@example.org",
      "phone": "+15943590263"
    },
    "communicationPreferences": {
      "smsMarketing": true,
      "emailMarketing": false
    }
  },
  "source": "WEBSITE"
}
```

> Response Body — leases/create

```json-doc
{
  "status": 200,
  "data": {
    "leaseId": "lease_V4w64pjUwVK"
  }
}
```

### Required Properties
* `unitId` - the ID of the unit
* `moveInDate` - the date the tenant is moving in
* `rentAmount` - the rent amount
* the tenant, as exactly one of the following. Sending neither, or both, is rejected with a `400`.
  * `customerId` - the ID of an existing customer
  * `customer` - a new customer:
    * `name` - the name of the tenant
    * `phone` - the phone number of the tenant

### Optional Properties
* `leadId` - the ID of the lead this lease converts. When supplied it replaces the automatic match: that lead is converted even when its pricing group or unit differs from the one being leased, and it is repinned to the leased unit. Any open lead qualifies, including a reservation. The lead must be at the same facility as the unit being leased, or at no facility yet - a lead pinned to another facility in the organization is rejected rather than moved. Rejected with a `400` if the lead is already converted, is marked as a duplicate, belongs to a customer other than `customerId`, is pinned to another facility, or is combined with a new `customer` object. When omitted, the customer's reservation for this unit is converted if they hold one, otherwise their earliest matching open lead, otherwise a new lead is created. **Whichever lead is converted, fields you omit from this request are reset to the defaults documented here rather than kept as the lead had them** — pass `discounts`, `coverageLevelId` and `rentAmount` explicitly to preserve a promotion, coverage or rate already agreed on a reservation.
* `coverageLevelId` - the ID of the coverage level, defaults to `null`
* `chargeDeposit` - a boolean indicating if the deposit should be charged, defaults to `true`
* `chargeMoveInFee` - a boolean indicating if the move-in fee should be charged, defaults to `true`
* `taxExempt` - a boolean indicating if the charges are tax exempt, defaults to `false`
* `storingVehicle` - a boolean indicating whether the tenant is storing a vehicle. When `true`, the vehicle storage addendum is attached to the lease for signing. Defaults to the unit's pricing group parking setting.
* `sendConfirmationEmail` - a boolean, defaults to `true`. When `true` or omitted, Cubby emails its rental confirmation if the facility has that email turned on. Set it to `false` when you email the customer your own: Cubby then does not email its rental confirmation for this lease. `true` cannot turn on an email the facility has turned off. The text message still follows the facility's settings
* `discounts` - an array of discount IDs, defaults to `[]`
* `upsellFeeIds` - an array of upsell fee IDs to add as recurring charges on the lease. Each ID must come from [Get Upsells](#get-upsells) for the same `unitId`; passing a fee that is not an active optional upgrade for the unit returns a `400` error. When an upsell comes with terms to sign, that document is attached to the lease for signature, and its status is reported in `otherDocuments` of [Leases Get Compliances](#leases-get-compliances). Defaults to `[]`.
* `source` - the lead source, defaults to `OTHER`. One of: `WALK_IN`, `CALL`, `CONTACT_FORM`, `WEBSITE`, `REFERRAL`, `SEARCH_ENGINE`, `DIGITAL_AD`, `BILLBOARD`, `PHYSICAL_AD`, `AI_VOICE_AGENT`, `SPAREFOOT`, `MOBILE_APP`, `KIOSK`, `BUSINESS_DEVELOPMENT`, `OTHER`
* `customSource` - a custom source description, used when `source` is `OTHER`
* `attribution` - the website visit that produced the lease. It is recorded on the lease, and on the lead when this request creates the lead. See [Lead Attribution](#lead-attribution)
* `alternativeContacts` - an array of alternative contacts for the lease
* `customer` - the tenant information:
  * `name` - the name of the tenant
  * `dateOfBirth` - the date of birth of the tenant
  * `military` - a boolean indicating if the tenant is military; defaults to `false` when omitted
  * `contact` - the tenant's contact and address information:
    * `address` - the address of the tenant
    * `address2` - the second line of the address of the tenant
    * `city` - the city of the tenant
    * `state` - the state of the tenant
    * `country` - the country of the tenant
    * `zip` - the zip code of the tenant
    * `email` - the email address of the tenant
    * `phone` - the phone number of the tenant
  * `communicationPreferences` - an object controlling the new customer's marketing opt-in per channel. Each flag is optional; omit a flag to leave that channel at its default:
    * `smsMarketing` - a boolean; `true` opts in to promotional SMS, `false` records that the customer wants transactional SMS only
    * `emailMarketing` - a boolean; `true` opts in to promotional email, `false` records that the customer wants transactional email only

### Checkout

`POST /v1/leases/checkout`

Creates a new lease and collects payment for the move-in charges in a single step.
Accepts all the same fields as [Create Lease](#create-lease), plus a required `payment`
object.

A lead is created first, then the lease is created and the move-in charges are charged.
If the payment is declined, the lease is rolled back but the lead survives. The same applies
when the rental is rejected with `Pricing group is fully booked.` because it would take
reserved inventory, as described under [Create Lease](#create-lease): the rejection is
returned before the payment step, so nothing is charged. If the payment
succeeds, the response includes the `leaseId`, `paymentTransactionId`, and
`paymentSuccess: true`. If the payment is declined, `leaseId` is `null`,
`paymentSuccess` is `false`, and `paymentFailureInfo` contains the reason.

The move-in charges can be paid with a credit card or by direct debit — `ACH` at USD
facilities, `ACSS` at Stripe-backed CAD facilities. A `methodType` the facility's setup
does not allow is rejected with a 400 error. Direct-debit payments settle asynchronously:
`paymentSuccess: true` means the debit was accepted by the payment gateway, but it can
still be returned later (e.g. insufficient funds), in which case the amount is charged
back to the lease.

Staff can block a customer from paying online by card, by bank transfer, or both. When the
customer is an existing one with a block on the requested `methodType` (named by `customerId`, or
the customer of the lead or reservation the rental would use), the request is rejected with a 400
error, `Online payments with this payment method are blocked for this customer. Staff can still
take the payment.`, before any lead is created or anything is charged. Another `methodType` that
is not blocked still goes through.

When `enableAutoPay` is `true`, the payment method supplied in `payment` is also saved to the
customer as a reusable payment method and the new lease is enrolled in AutoPay using it.
Saving never affects the charge: if it fails the payment still stands, and the
`paymentMethodId` and `autoPayEnabled` response fields report the outcome of each. A card is
saved only after the charge succeeds; an `ACH` or `ACSS` bank account is saved before the debit,
because Stripe cannot save it afterwards. The saved method is only retained when the payment
succeeds — a declined payment rolls it back together with the lease. When `enableAutoPay` is omitted or `false`, the payment method is charged but
not saved — `paymentMethodId` is `null` and `autoPayEnabled` is `false`.

The `payment.amount` must match the total from [Get Move-In Charges](#get-move-in-charges)
exactly, otherwise a 400 error is returned. A card, `ACH` or `ACSS` total under one unit of the facility
currency (`100` cents) is also rejected with a `400` and error code `8104`: no lease is created and the processor
is not called. See [A declined payment is still a 200](#a-declined-payment-is-still-a-200) under Make Payment.

Merchandise can be sold with the lease by passing `products`, the same array accepted by
[Get Move-In Charges](#get-move-in-charges). The move-in charges and the merchandise are
charged as one payment, so `payment.amount` must equal the `get-move-in-charges` total for the
same `products`. A checkout that includes merchandise produces a payment in the `Lease/Merch`
category (a checkout without merchandise stays in the `Lease` category). Merchandise is a
sale, not a charge on the lease: it is not part of the lease balance, it does not appear in
[Ledger Search](#ledger-search), and it is reported under retail sales and inventory in Cubby.
Until item-level merchandise refunds ship, a `Lease/Merch` payment can only be refunded in
full, from the Cubby app.

> Request Body — leases/checkout (new customer)

```json-doc
{
  "unitId": "unit_GfNkzV4itfk",
  "moveInDate": "2024-03-06",
  "rentAmount": 20800,
  "coverageLevelId": "covlevel_4a2da7d271a",
  "chargeDeposit": true,
  "chargeMoveInFee": true,
  "taxExempt": false,
  "storingVehicle": true,
  "discounts": [ "discount_JgNkzV4itfk" ],
  "upsellFeeIds": [ "fee_3kLmN2pQrSt" ],
  "products": [ { "productId": "prod_8XyZab9CdEf", "quantity": 1 } ],
  "customer": {
      "name": "Bebe Flatley",
      "contact": {
        "address": "2055 Earnest Mountain",
        "address2": "Apt. 805",
        "city": "Johnston",
        "state": "Minnesota",
        "country": "USA",
        "zip": "15219",
        "email": "bebe.flatley@example.org",
        "phone": "+15943590263"
      }
   },
   "source": "WEBSITE",
   "customSource": null,
   "enableAutoPay": true,
   "payment": {
      "amount": 38694,
      "address": {
          "address": "2055 Earnest Mountain",
          "address2": "Apt. 805",
          "city": "Johnston",
          "state": "Minnesota",
          "country": "USA",
          "zip": "15219",
          "email": "bebe.flatley@example.com",
          "phone": "+15943590263"
      },
      "methodType": "CREDIT_CARD",
      "token": "pm_card_visa",
      "cardBrand": "VISA",
      "cardExpiration": "03/24",
      "cardLastFour": "1234",
      "cardHolder": "Bebe Flatley"
   }
}
```

> Payment object — leases/checkout (ACH direct debit)

```json-doc
{
   "payment": {
      "amount": 37198,
      "methodType": "ACH",
      "token": "pm_usBankAccount_success",
      "achAccountType": "CHECKING",
      "achAccountHolder": "Bebe Flatley",
      "achAccountLastFour": "6789"
   }
}
```

> Payment object — leases/checkout (ACSS direct debit)

```json-doc
{
   "payment": {
      "amount": 37198,
      "methodType": "ACSS",
      "token": "pm_acssDebit_success",
      "acssHolderType": "PERSONAL",
      "acssAccountHolder": "Bebe Flatley",
      "acssAccountLastFour": "6789"
   }
}
```

> Response Body — leases/checkout (success)

```json-doc
{
  "status": 200,
  "data": {
    "leaseId": "lease_V4w64pjUwVK",
    "paymentTransactionId": "payment_8kLmN2pQrSt",
    "paymentSuccess": true,
    "paymentMethodId": "pm_V4w64pjUwVK",
    "autoPayEnabled": true
  }
}
```

> Response Body — leases/checkout (declined)

```json-doc
{
  "status": 200,
  "data": {
    "leaseId": null,
    "paymentTransactionId": "payment_8kLmN2pQrSt",
    "paymentSuccess": false,
    "paymentFailureInfo": {
      "reason": "Insufficient funds",
      "explanation": "The account did not have sufficient funds to cover the transaction amount."
    },
    "paymentMethodId": null,
    "autoPayEnabled": false
  }
}
```

### Required Properties

All properties from [Create Lease](#create-lease), plus:

* `payment` - payment information for the move-in charges:
  * `amount` - the amount to be charged (must equal the total from get-move-in-charges for the same `products`)
  * `methodType` - the type of payment method, which can be `CREDIT_CARD`, `ACH` or `ACSS`
  * `token` - the token generated by the payment gateway
  * `address` - the billing address associated with the payment method:
    * `address` - the street address
    * `address2` - the second line of the street address
    * `city` - the city
    * `state` - the state
    * `country` - the country
    * `zip` - the zip code
    * `email` - the email address
    * `phone` - the phone number
* If `methodType` is `CREDIT_CARD`, the following properties are also required:
  * `cardBrand` - the brand of the credit card, which can be one of the following:
    * `VISA`
    * `MASTERCARD`
    * `AMERICAN_EXPRESS`
    * `DISCOVER`
    * `DINERS_CLUB`
    * `JCB`
    * `MAESTRO`
    * `UNIONPAY`
    * `MIR`
    * `ELO`
    * `HIPER`
    * `HIPERCARD`
    * `FORBRUGSFORENINGEN`
    * `VISA_ELECTRON`
    * `UNKNOWN`
  * `cardExpiration` - the expiration date of the credit card in MM/YY format
  * `cardLastFour` - the last four digits of the credit card
  * `cardHolder` - the name of the cardholder
* If `methodType` is `ACH`, the following properties are also required:
  * `achAccountType` - the type of ACH account, which can be `CHECKING` or `SAVINGS`
  * `achAccountHolder` - the name of the account holder
  * `achAccountLastFour` - the last four digits of the ACH account
* If `methodType` is `ACSS`, the following properties are also required:
  * `acssHolderType` - the type of ACSS account holder, which can be `PERSONAL` or `BUSINESS`
  * `acssAccountHolder` - the name of the account holder
  * `acssAccountLastFour` - the last four digits of the ACSS account

### Optional Properties

All optional properties from [Create Lease](#create-lease) also apply, plus:

* `products` - an array of merchandise to sell with the lease, as on [Get Move-In Charges](#get-move-in-charges): each entry has a `productId` from [Products Search](#products-search) for the unit's facility and a positive integer `quantity`. Defaults to `[]`. The same `400` and `404` conditions as on Get Move-In Charges apply.
* `enableAutoPay` - a boolean (defaults to `false`). When `true`, a successful payment saves the payment method supplied in `payment` to the customer as a reusable payment method and enrols the lease in AutoPay using it. When `false`, the payment method is charged but not saved. AutoPay is only enabled when the payment succeeds and the payment method is saved; check the `autoPayEnabled` response flag to confirm.
* `sendReceiptEmail` - a boolean, defaults to `true`. When `true` or omitted, Cubby emails its receipt if the facility has that email turned on. Set it to `false` when you email the customer your own: Cubby then does not email its receipt for this payment, including when a direct-debit payment settles later. `true` cannot turn on an email the facility has turned off. The text message still follows the facility's settings

### Response Parameters

* `leaseId` - the ID of the created lease; `null` if the payment was declined
* `paymentTransactionId` - the ID of the payment transaction. This is the same identifier that [Make Payment](#make-payment) and [Payments Search](#payments-search) return as `paymentId`, so a checkout result can be correlated against either of those endpoints
* `paymentSuccess` - whether the move-in payment succeeded. When `false`, the lease was rolled back. For direct-debit methods (`ACH`, `ACSS`) this means the debit was accepted for processing; it can still be returned later
* `paymentFailureInfo` - present only when the payment failed; contains a short `reason` and a fuller `explanation` of the decline. It is not used to report payment-method-save or AutoPay problems
* `paymentMethodId` - the ID of the saved payment method, or `null` when the payment method was not saved to the customer as a reusable payment method. The payment method is saved only when `enableAutoPay` is `true`, so this is always `null` when AutoPay was not requested. When AutoPay was requested and the payment succeeded, a `null` value means the charge went through but the payment method could not be stored (so AutoPay was not enabled). When non-null, it can be reused for subsequent payments (e.g. [Make Payment](#make-payment)) or AutoPay for this customer
* `autoPayEnabled` - whether AutoPay was enabled for the lease. Only `true` when `enableAutoPay` was requested and the payment method was saved successfully

### Cancel Lease

`POST /v1/leases/cancel-lease`

> Request Body — leases/cancel-lease

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK"
}
```

Cancels a lease which has not yet started (i.e. the move-in date is in the future)

### Required Properties
* `leaseId` - the ID of the lease to cancel

### Schedule Move Out

`POST /v1/leases/schedule-move-out`

> Request Body — leases/schedule-move-out

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "moveOutDate": "2026-04-01",
  "noticeGivenDate": "2026-02-24",
  "moveOutReason": "NO_NEED",
  "customReason": null,
  "moveOutTime": "MORNING",
  "disableAutoPay": true
}
```

Schedules a move-out for a lease

### Required Properties
* `leaseId` - the ID of the lease to schedule the move-out for
* `moveOutDate` - the date the tenant will move out (YYYY-MM-DD)
* `noticeGivenDate` - the date the tenant gave notice (YYYY-MM-DD)
* `moveOutReason` - the reason for moving out; one of `NONE`, `CANT_AFFORD`, `NO_NEED`, `MOVING`, `CONSOLIDATING`,
  `BAD_EXPERIENCE`, `AUCTION`, or `OTHER`
* `moveOutTime` - the preferred time of day for the move-out; one of `MORNING`, `LUNCHTIME`, `AFTERNOON`, `EVENING`,
  or `ANYTIME`
* `disableAutoPay` - a boolean indicating whether to disable auto-pay for the lease. When `true` and the lease
  requires AutoPay (`autoPayRequired`), this also lifts that requirement

### Optional Properties
* `customReason` - a custom reason for the move-out (required if `moveOutReason` is `OTHER`)

A lease can have only one scheduled move-out. Scheduling another one is rejected with a `400`; change the existing
one with [Update Scheduled Move Out](#update-scheduled-move-out).

### Update Scheduled Move Out

`POST /v1/leases/update-scheduled-move-out`

> Request Body — leases/update-scheduled-move-out

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "moveOutDate": "2026-05-01",
  "moveOutTime": "AFTERNOON"
}
```

Changes the scheduled move-out of a lease.

Every property except `leaseId` is optional and independent: a property you omit is left as it is, so sending a
whole move-out back unchanged is safe, and so is sending only the one field you mean to change. `moveOutDate`,
`noticeGivenDate`, `moveOutReason` and `moveOutTime` cannot be cleared, because a scheduled move-out cannot exist
without them — an explicit `null` for any of them is rejected with a `400`.

### Required Properties
* `leaseId` - the ID of the lease whose scheduled move-out to change. A lease with no scheduled move-out is rejected
  with a `400`, and so is a lease that has already moved out

### Optional Properties
* `moveOutDate` - the date the tenant will move out (YYYY-MM-DD). A date you change cannot be in the past, read in
  the facility's own timezone; a date already in the past may be sent back as it is
* `noticeGivenDate` - the date the tenant gave notice (YYYY-MM-DD)
* `moveOutReason` - the reason for moving out; one of `NONE`, `CANT_AFFORD`, `NO_NEED`, `MOVING`, `CONSOLIDATING`,
  `BAD_EXPERIENCE`, `AUCTION`, or `OTHER`. Changing it to anything other than `OTHER` clears `customReason`
* `customReason` - a custom reason for the move-out. Required while `moveOutReason` is `OTHER`: changing the reason
  to `OTHER` without one, or clearing it with `null` while the reason is `OTHER`, is rejected with a `400`. It is
  ignored for any other reason
* `moveOutTime` - the preferred time of day for the move-out; one of `MORNING`, `LUNCHTIME`, `AFTERNOON`, `EVENING`,
  or `ANYTIME`
* `disableAutoPay` - send `true` to disable auto-pay for the lease. If the lease requires AutoPay
  (`autoPayRequired`), this also lifts that requirement. `false` leaves auto-pay as it is; use
  [Enable AutoPay](#enable-autopay) to turn it back on

### Get Payment Link

`POST /v1/leases/get-payment-link`

> Request Body — leases/get-payment-link

```json-doc
{
  "leaseIds": ["lease_V4w64pjUwVK", "lease_GfNkzV4itfk"]
}
```

> Response Body — leases/get-payment-link

```json-doc
{
  "status": 200,
  "data": {
    "paymentLink": "https://pay.example.com/1?token=abc123"
  }
}
```

Generates a payment link which can be sent to the tenant to make a payment for one or more leases

Every lease must be active; a lease that has not started yet counts as active. If any lease in `leaseIds` has ended,
the request is rejected with a `400` and an error that lists the ended leases, such as
`Lease is not active: lease_GfNkzV4itfk`.

### Required Properties
* `leaseIds` - an array of lease IDs to include in the payment link


### Get Documents Link

`POST /v1/leases/get-documents-link`

> Request Body — leases/get-documents-link

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK"
}
```

> Response Body — leases/get-documents-link

```json-doc
{
  "status": 200,
  "data": {
    "documentsLink": "https://portal.example.com/leases/lease_1/documents?token=abc123"
  }
}
```

Generates a link which can be sent to the tenant to view, manage, and sign documents for a lease. The link opens the
customer's own document page; to list a lease's documents and download their files, use
[Get Documents](#get-documents).

The lease must be active; a lease that has not started yet counts as active. A lease that has ended is rejected with
a `400` and error `Lease is not active.`

### Required Properties
* `leaseId` - the ID of the lease to generate a documents link for


### Get Documents

`POST /v1/leases/get-documents`

> Request Body — leases/get-documents

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK"
}
```

> Response Body — leases/get-documents

```json-doc
{
  "status": 200,
  "data": {
    "documents": [
      {
        "name": "Rental Agreement",
        "type": "LEASE_AGREEMENT",
        "status": "APPROVED",
        "archived": false,
        "createdAt": "2024-03-01T12:00:00.000000Z",
        "downloadUrl": "https://storage.googleapis.com/...",
        "addenda": [
          {
            "name": "Tenant Protection Addendum",
            "type": "ADDENDUM",
            "status": "APPROVED",
            "archived": false,
            "createdAt": "2024-03-01T12:00:00.000000Z",
            "downloadUrl": "https://storage.googleapis.com/...",
            "addenda": []
          }
        ]
      },
      {
        "name": "Gate Access Terms",
        "type": "OTHER",
        "status": "SIGNATURE_NEEDED",
        "archived": false,
        "createdAt": "2024-03-05T09:30:00.000000Z",
        "downloadUrl": null,
        "addenda": []
      }
    ]
  }
}
```

Lists the documents of a lease, oldest first, including archived documents and documents still waiting for the
customer's signature. The images of the customer's ID (front and back) belong to the customer rather than the lease
and are not listed. To send the customer a link where they can view and sign their documents, use
[Get Documents Link](#get-documents-link).

### Required Properties
* `leaseId` - the ID of the lease

### Response Properties
* `documents` - the lease's documents:
  * `name` - the document's name
  * `type` - `LEASE_AGREEMENT`, `COVERAGE`, `AUTO_PAY`, `MILITARY_ID`, `VEHICLE`, `VEHICLE_INSURANCE`, `ADDENDUM` or
    `OTHER`
  * `status` - `SIGNATURE_NEEDED`, `PENDING_APPROVAL`, `APPROVED` or `REJECTED`, as in
    [Leases Get Compliances](#leases-get-compliances)
  * `archived` - whether the facility archived the document
  * `createdAt` - when the document was added to the lease or, for a signed document, when it was stored
  * `downloadUrl` - a link to download the document's file, valid for 15 minutes; request the documents again for a
    new link. `null` while the document has no file yet, such as one waiting for the customer's signature, and for an
    API key without the [Personal Information](#personal-information) role
  * `addenda` - the addenda signed together with the document, in the same shape

### Document Lifecycle

A document sent to the customer for e-signature goes through these states:

| Step | `status` | `downloadUrl` |
|------|----------|---------------|
| The facility sends the document to the customer | `SIGNATURE_NEEDED` | `null` |
| The customer signs it | `PENDING_APPROVAL` | `null` |
| The facility approves it, and the signed file is stored | `APPROVED` | a link |
| The facility rejects it | `REJECTED` | `null` |

The signed file is stored only when the facility approves the document. Until then, `PENDING_APPROVAL` with a `null`
`downloadUrl` means the customer has signed and the facility has not reviewed the document yet. A facility can approve
lease agreements, coverage documents and documents that come with a recurring fee on the lease automatically, together
with the addenda signed with them. Then they go from `SIGNATURE_NEEDED` to `APPROVED` directly. Other documents always
wait for the facility.

A copy the facility uploads, such as one signed on paper, is `APPROVED` with a `downloadUrl` at once. A document the
customer uploads, such as proof of vehicle insurance, has a `downloadUrl` while it is `PENDING_APPROVAL`. When the
facility asks for a signature again, such as after a rejection, the new request is a separate entry.

An addendum is signed together with the document it is attached to, such as the lease agreement or a coverage
document, and has that document's status. It is listed in that document's `addenda`. A document signed on its own is a
`documents` entry of type `OTHER`. Find a document by `name`. Several entries can share a name, such as a rejected
request and the new one; the newest by `createdAt` is the current one.

To follow a document:

* Call Get Documents once for the lease to see where the document is: in the `addenda` of which document, or on its
  own.
* Watch its status with [Leases Get Compliances](#leases-get-compliances), which takes many leases in one request. For
  a document of type `LEASE_AGREEMENT` or `COVERAGE`, or an addendum attached to one, read the `documents` entry of
  that type. For any other document, or an addendum attached to one, read the `otherDocuments` entries with its
  `name`. No notification is sent when a status changes.
* When an entry turns `APPROVED`, call Get Documents again, take the newest entry with the document's `name`, download
  the file straight away, and keep the file, not the link.


### Make Payment

`POST /v1/leases/make-payment`

> Request Body — leases/make-payment

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "paymentMethodId": "pm_V4w64pjUwVK",
  "amount": 1500
}
```

> Response Body — leases/make-payment

```json-doc
{
  "status": 200,
  "data": {
    "payment": {
      "paymentId": "payment_V4w64pjUwVK",
      "createdAt": "2024-03-01T12:00:00",
      "amount": 1500,
      "customerId": "cust_BqaN6zApXCH",
      "methodType": "CREDIT_CARD",
      "status": "SUCCEEDED",
      "reason": "Approved",
      "explanation": null
    }
  }
}
```

> Request Body — leases/make-payment (card not stored)

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "payment": {
    "methodType": "CREDIT_CARD",
    "token": "pm_1QaZ2bCdEfGhIjKl",
    "cardBrand": "VISA",
    "cardExpiration": "12/28",
    "cardLastFour": "4242",
    "cardHolder": "Jane Doe",
    "address": {
      "address": "2055 Earnest Mountain",
      "city": "Johnston",
      "state": "Minnesota",
      "country": "USA",
      "zip": "15219"
    }
  },
  "amount": 1500
}
```

Makes a payment for a lease, using either a saved payment method or a card or bank account tokenized for this payment only. If the amount paid is more than the amount due, the overpayment will be transferred to the prepaid balance of the lease.

When a saved payment method is a credit card and the facility has credit-card processing fees configured in its payment settings, the fee is deducted from `amount` — the card is charged exactly `amount`, and the remainder is applied to the lease. To fully settle a balance in this case, charge the fee-inclusive `total` returned by [Preview Charges](#preview-charges) for the same `paymentMethodId`. Facilities without credit-card fees configured are unaffected.

### Required Properties
* `leaseId` - the ID of the lease to make a payment for
* exactly one of:
  * `paymentMethodId` - the ID of a saved payment method to use
  * `payment` - a card or bank account to charge once without storing it as a payment method. It takes the same properties as `payment` on [Checkout](#checkout), apart from `amount`: `methodType`, `token`, `address`, and the card, ACH or ACSS details `methodType` requires. See [Paying with a card not stored in Cubby](#paying-with-a-card-not-stored-in-cubby)
* `amount` - the amount in cents to charge the payment method. For saved credit cards at facilities with processing fees configured, the fee is included in (deducted from) this amount.

### Optional Properties
* `sendReceiptEmail` - a boolean, defaults to `true`. When `true` or omitted, Cubby emails its receipt if the facility has that email turned on. Set it to `false` when you email the customer your own: Cubby then does not email its receipt for this payment, including when a direct-debit payment settles later. `true` cannot turn on an email the facility has turned off. The text message still follows the facility's settings

### Response Parameters

The response wraps a single `payment` object:

* `paymentId` - the Cubby payment identifier. The same identifier that [Checkout](#checkout) returns as `paymentTransactionId` and [Payments Search](#payments-search) returns as `paymentId`
* `createdAt` - when the payment was created
* `amount` - the amount charged, in cents
* `customerId` - the ID of the customer the payment is for
* `methodType` - the type of payment method used
* `status` - the outcome: `SUCCEEDED`, `DECLINED`, `FAILED`, or `PENDING`. Statuses a payment reaches later — refunded, disputed, returned — appear on [Payments Search](#payments-search), not here
* `reason` - a short status label, always populated: `Approved` on success, otherwise the decline reason (`Insufficient funds`) or a fallback such as `Declined` or `Pending`. A non-`null` `reason` does not mean the payment failed — read `status`
* `explanation` - a fuller description of `reason` where there is one, `null` otherwise, including on success

### Paying with a card not stored in Cubby

A payment made with `payment` is charged once and is not stored as a payment method in Cubby: it does not appear in [Payment Methods Search](#payment-methods-search), and it cannot be used for AutoPay or charged again. To save a card, or to enroll it in AutoPay, use [Create Payment Method](#create-payment-method) and pay with its `paymentMethodId`.

Outside Cubby, the card is handled as follows. On a Stripe facility, the payment is made under the customer's record in Stripe, but Cubby does not ask Stripe to save the card for later charges; a bank debit (`ACH`, `ACSS`) is authorized for this payment only. On a Payabli facility, the Basis Theory token you created stays in Basis Theory until it is deleted.

Cubby charges exactly `amount` and applies all of it to the lease. No credit-card processing fee is charged, whatever the card's funding and the facility's payment settings. Show the customer the `total` from [Preview Charges](#preview-charges) without a `paymentMethodId`, and do not add a surcharge of your own.

### A declined payment is still a 200

A decline is a completed request, not a failed one: the response is a `200` carrying a `payment` object like
any other. Read `status`, not the HTTP code — `SUCCEEDED` means the money moved, `DECLINED` or `FAILED` means
it did not, with `reason` and `explanation` describing why.

`PENDING` is neither. The gateway gave no usable answer, typically a timeout, and the outcome is not yet
known. Cubby may already have applied the payment to the lease, so do not retry it — that risks charging the
customer twice — and do not show it as a decline. Re-check with [Payments Search](#payments-search) until it
resolves.

A non-`2xx` response is different again: the request itself was rejected and no payment was attempted. An
unknown `leaseId` or `paymentMethodId`, a payment method belonging to a different customer, a request
with both or neither of `paymentMethodId` and `payment`, a `payment.methodType` the facility does not
accept, and a non-positive `amount` are all rejected this way. So is an `amount` under one unit of the facility
currency (`100` cents): Cubby refuses it with a `400` and error code `8104` before the processor sees it. Nothing is
charged. An `amount` of exactly `100` is accepted. The balance stays on the lease, and AutoPay skips a bill whose
balance is under the minimum.

Two restrictions that also apply in the tenant portal reject a payment with a `400` before anything is charged,
whether it uses `paymentMethodId` or `payment`. Staff can still take the payment in Cubby.

* The customer is blocked from paying online with the `methodType` of the saved payment method or of `payment`. The
  error is `Online payments with this payment method are blocked for this customer. Staff can still take the payment.`
* The lease is in an active lien or auction, and its lease configuration restricts tenant payments after the lien or
  auction stage starts. The error is `Online payments are unavailable due to an active lien or auction process.
  Please contact the facility for assistance.`

### Add Charge

`POST /v1/leases/add-charge`

> Request Body — leases/add-charge

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "amount": 2500,
  "reason": "Rental lock not returned",
  "taxCategory": "FEE_TAXABLE"
}
```

> Response Body — leases/add-charge

```json-doc
{
  "status": 200,
  "data": {
    "amount": 2500,
    "tax": 225,
    "total": 2725,
    "totalDue": 12725
  }
}
```

Posts a one-time fee to the lease's ledger, owed at once. It shows on [Ledger Search](#ledger-search) with
`category` `FEE` and `reason` as its `description`. The lease's `credit` balance from [Issue Credit](#issue-credit)
does not pay it. To take it off, use [Waive Charge](#waive-charge), which needs the
[Credits and Waives](#credits-and-waives) role.

For a fee billed every period, use [Add Upsell](#add-upsell).

To collect a fee with a payment, add it first, then call [Preview Charges](#preview-charges) and send its `total` as
the `amount` of [Make Payment](#make-payment). If the payment is declined, the fee stays on
the lease; waive it if it should not be owed.

A request that times out may still have posted the fee. Before you retry, check the lease's charges with
[Ledger Search](#ledger-search).

### Required Properties
* `leaseId` - the ID of the lease to charge
* `amount` - the amount to charge before tax, in cents
* `reason` - why the fee is charged, at most 255 characters
* `taxCategory` - `FEE_TAXABLE` or `FEE_NON_TAXABLE`

### Response Parameters
* `amount` - the amount charged before tax, in cents
* `tax` - the tax charged with it, in cents
* `total` - `amount` plus `tax`, in cents
* `totalDue` - the lease's `totalDue` after the charge, in cents, as [Ledger Search](#ledger-search) reports it

### Error Conditions
* `400` - a required property is missing, `amount` is not positive, `reason` is longer than 255 characters, or
  `taxCategory` is not `FEE_TAXABLE` or `FEE_NON_TAXABLE`
* `403` - the API key does not hold the [Manager](#manager) role for the lease's facility, or `leaseId` is unknown

### Add Upsell

`POST /v1/leases/add-upsell`

> Request Body — leases/add-upsell

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "feeId": "fee_3kLmN2pQrSt",
  "immediate": true
}
```

Adds an upsell to an existing lease, as staff do on the lease in Cubby. From then on it is billed with the rent every
period, and it shows in the lease's `recurringFee` expansion of [Leases Search](#leases-search). As at move-in, a
task to set up the service is created for staff if the operator turned this on for the upsell, and its terms are attached to the lease
for signature when it has any.

If `immediate` is true, the lease is charged now for the rest of the current period, prorated unless the operator
charges the upsell in full. If `immediate` is false, the first charge is on the lease's `nextChargeDate` ([Leases Search](#leases-search)).

### Required Properties
* `leaseId` - the ID of the lease
* `feeId` - the ID of an upsell, from [Get Upsells](#get-upsells) for the lease
* `immediate` - whether to charge for the current period now

### Error Conditions
* `400` - the lease is not active, or the fee is not an active upsell for the lease's unit, or is already on the
  lease
* `403` - the API key does not hold the [Manager](#manager) role for the lease's facility, or `leaseId` is unknown

### Remove Upsell

`POST /v1/leases/remove-upsell`

> Request Body — leases/remove-upsell

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "feeId": "fee_3kLmN2pQrSt"
}
```

Takes an upsell off a lease, as staff do on the lease in Cubby. It is no longer billed from the lease's
`nextChargeDate`. Charges already posted for it stay on the ledger; waive one with [Waive Charge](#waive-charge),
which needs the [Credits and Waives](#credits-and-waives) role, if it should not be owed. A task to stop the service
is created for staff if the operator turned this on, and its terms are withdrawn if the customer has not signed them
yet and no other fee on the lease uses them.

Only upsells can be removed: recurring fees the operator applies to every lease, or that only staff add, cannot. An
upsell the operator no longer offers can still be removed from a lease that has it.

### Required Properties
* `leaseId` - the ID of the lease
* `feeId` - the ID of the upsell, as in the lease's `recurringFee` expansion of [Leases Search](#leases-search)

### Error Conditions
* `400` - the lease is not active, or the fee is not on the lease or is not an upsell
* `403` - the API key does not hold the [Manager](#manager) role for the lease's facility, or `leaseId` is unknown

### Waive Charge

`POST /v1/leases/waive-charge`

> Request Body — leases/waive-charge

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "bookEntryId": "be_JfNkzV4itfk",
  "expectedWaivableAmount": 10000,
  "amount": 2500,
  "reason": "Service recovery: gate out of order"
}
```

> Response Body — leases/waive-charge

```json-doc
{
  "status": 200,
  "data": {
    "waivedAmount": 2500,
    "waivedTax": 225,
    "totalWaived": 2725,
    "totalDue": 8175
  }
}
```

Waives all or part of one charge on a lease. The waive is applied immediately: there is no approval step in Cubby,
because holding the [Credits and Waives](#credits-and-waives) role is the approval. Cubby still records the waive
as an approved request, with your `reason`, where staff review waives.

A waive is booked against the charge's own period and category and reduces what the customer owes now. If the
lease was paid up, so that the waive leaves it owing less than nothing, the excess moves to its prepaid balance.
`RENT`, `FEE`, `DAMAGE`, `COVERAGE` and `DEPOSIT` charges can be waived, and their tax is waived in proportion. Taxes
and waives cannot be waived directly; a charge that cannot be waived has a `waivableAmount` of `0`.

To waive a charge:

1. Call [Ledger Search](#ledger-search) with the lease's `leaseId` and the `waivableAmounts` expansion. Each charge
   carries a `waivableAmount`: how much of it, before tax, can still be waived.
2. Send that `waivableAmount` back as `expectedWaivableAmount`, with the charge's `bookEntryId`.

If the charge has been waived since you read it, by you or anyone else, the request is rejected with error code
`8101` and nothing is waived. This makes a retry safe: if a request timed out but was applied, the retry carries the
old `waivableAmount` and is refused, so the charge is not waived twice. After an `8101`, search the ledger again
and decide whether a waive is still needed.

### Required Properties
* `leaseId` - the ID of the lease the charge belongs to
* `bookEntryId` - the ID of the charge, from [Ledger Search](#ledger-search)
* `expectedWaivableAmount` - the charge's `waivableAmount`, in cents, as returned by [Ledger Search](#ledger-search)
* `reason` - why the charge is waived, at most 255 characters. Shown to staff in Cubby

### Optional Properties
* `amount` - the amount to waive, in cents. When omitted, everything still waivable is waived, with its tax.
  It cannot exceed `expectedWaivableAmount`
* `taxInclusive` - when `true`, `amount` includes the tax waived with it, so the customer's balance drops by exactly
  `amount`. Defaults to `false`, where `amount` is before tax. Ignored when `amount` is omitted. `amount` still
  cannot exceed `expectedWaivableAmount`, which is before tax, so a tax-inclusive waive can take off at most the
  pre-tax amount: to waive a whole charge with its tax, omit `amount`. A rare amount that no pre-tax amount produces
  exactly is rejected with a suggested alternative

### Response Parameters
* `waivedAmount` - the amount waived before tax, in cents
* `waivedTax` - the tax waived with it, in cents
* `totalWaived` - `waivedAmount` plus `waivedTax`, in cents
* `totalDue` - the lease's `totalDue` after the waive, in cents, as [Ledger Search](#ledger-search) reports it

### Error Conditions
* `400` with code `8101` - the charge's waivable amount is no longer `expectedWaivableAmount`
* `400` - the charge cannot be waived, has already been waived in full, `amount` exceeds what is waivable, or
  `reason` is longer than 255 characters
* `403` - the API key does not hold the [Credits and Waives](#credits-and-waives) role for the lease's facility
* `404` - `bookEntryId` is unknown or belongs to another lease

### Issue Credit

`POST /v1/leases/issue-credit`

> Request Body — leases/issue-credit

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "amount": 1500,
  "expectedCreditBalance": 0,
  "reason": "Retention offer"
}
```

> Response Body — leases/issue-credit

```json-doc
{
  "status": 200,
  "data": {
    "creditBalance": 1500
  }
}
```

Adds a credit to a lease. The credit is applied immediately: there is no approval step in Cubby, because holding
the [Credits and Waives](#credits-and-waives) role is the approval.

A credit does not reduce what the customer owes now. It is held on the lease, as `credit` in the
[Ledger Search](#ledger-search) balances, and Cubby uses it to pay the lease's next recurring charges as they post:
rent first, then coverage, then automated fees such as late fees. A charge a manager adds by hand does not use it. To reduce a charge the customer already owes, use [Waive Charge](#waive-charge)
instead. A credit belongs to one lease: a customer with several leases is credited lease by lease, and each credit
is used on its own lease's charge dates.

To issue a credit:

1. Call [Ledger Search](#ledger-search) with the lease's `leaseId` and read `balances.credit`.
2. Send that value back as `expectedCreditBalance`, with the `amount` to add.

If the lease's credit balance has changed since you read it, the request is rejected with error code `8101` and no
credit is issued. This catches most retries of a request that timed out but was applied: the retry carries the old
balance and is refused. It cannot catch one case. If a charge posts and uses up the credit before you retry, the
balance can be back to the value you read, and the retry is applied as a second credit. Before retrying a request
whose outcome you don't know, check [Ledger Search](#ledger-search) for charges posted since you read the balance,
since one of them may have used your credit. After an `8101`, search the ledger again and decide whether a credit is
still needed.

The facility must have credits enabled, as new facilities do.

### Required Properties
* `leaseId` - the ID of the lease to credit
* `amount` - the amount to add, in cents. Must be positive
* `expectedCreditBalance` - the lease's `credit` balance, in cents, as returned by [Ledger Search](#ledger-search)
* `reason` - why the credit is issued, at most 255 characters. Shown to staff in Cubby

### Response Parameters
* `creditBalance` - the lease's credit balance after the credit, in cents

### Error Conditions
* `400` with code `8101` - the lease's credit balance is no longer `expectedCreditBalance`
* `400` - `amount` is not positive, `reason` is longer than 255 characters, or credits are not enabled at the
  facility
* `403` - the API key does not hold the [Credits and Waives](#credits-and-waives) role for the lease's facility

### Write Off Balance

`POST /v1/leases/write-off-balance`

> Request Body — leases/write-off-balance

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "amount": 12345,
  "reason": "Bad debt, sent to collections",
  "bypassApproval": true
}
```

> Response Body — leases/write-off-balance

```json-doc
{
  "status": 200,
  "data": {
    "status": "APPLIED",
    "amount": 12345
  }
}
```

Writes off the whole outstanding balance of a moved-out lease. A lease that is still active cannot be written off,
and only the whole balance can be written off, never part of it.

With `bypassApproval` `true`, the balance is written off at once and Cubby records an approved write-off request with
your `reason`, where staff review write-offs. With `false`, the request waits in Cubby's approval queue and nothing is
written off until staff approve it in Cubby. The API does not report what happens to it after that; read the lease's
balance from [Ledger Search](#ledger-search) to see whether it was written off.

To write off a balance:

1. Call [Ledger Search](#ledger-search) with the lease's `leaseId` and read `balances.totalDue`.
2. Send that value as `amount`.

If the balance has changed since you read it, the request is rejected with error code `8101` and nothing is written
off. If a write-off of the lease is already waiting for approval, the request is rejected with error code `8102`. A
retry of a request that timed out is therefore safe: if the first request was applied, the balance is now `0` and the
retry gets `8101`; if it was queued, the retry gets `8102`.

### Required Properties
* `leaseId` - the ID of the moved-out lease
* `amount` - the lease's whole balance, in cents: `balances.totalDue` from [Ledger Search](#ledger-search)
* `reason` - why the balance is written off, at most 255 characters. Shown to staff in Cubby
* `bypassApproval` - `true` to write off the balance at once, `false` to send the request to Cubby's approval queue

### Response Parameters
* `status` - `APPLIED` when the balance was written off, `PENDING_APPROVAL` when the request waits for approval
* `amount` - the amount written off or waiting for approval, in cents

### Error Conditions
* `400` with code `8101` - the lease's balance is no longer `amount`
* `400` with code `8102` - a write-off of the lease is already waiting for approval
* `400` - the lease is still active, or `reason` is longer than 255 characters
* `403` - the API key does not hold the [Credits and Waives](#credits-and-waives) role for the lease's facility

### Refund Balance

`POST /v1/leases/refund-balance`

> Request Body — leases/refund-balance

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "amount": 4000,
  "reason": "Overpaid at move-out",
  "bypassApproval": true,
  "checkNumber": "10234",
  "address": {
    "address": "100 Main Street",
    "city": "New York",
    "state": "NY",
    "zip": "10025",
    "country": "US"
  }
}
```

> Response Body — leases/refund-balance

```json-doc
{
  "status": 200,
  "data": {
    "status": "APPLIED",
    "amount": 4000
  }
}
```

Refunds the whole prepaid balance of a moved-out lease by check: money the customer paid that no charge has used.
A lease that is still active cannot be refunded this way, and only the whole prepaid balance can be refunded. To
return a payment to the way it was paid, use [Refund Payment](#refund-payment) instead.

With `bypassApproval` `true`, you have already issued the check: send its `checkNumber`, and Cubby takes the amount
off the lease at once and records an approved balance refund request with your `reason` and the check number. With
`false`, the request waits in Cubby's approval queue, and staff enter the check number when they approve it.

To refund a balance:

1. Call [Leases Search](#leases-search) with the lease's `leaseId` and read `prepaidBalance`.
2. Send that value as `amount`.

If the prepaid balance has changed since you read it, the request is rejected with error code `8101` and nothing is
refunded. If a balance refund of the lease is already waiting for approval, the request is rejected with error code
`8102`.

### Required Properties
* `leaseId` - the ID of the moved-out lease
* `amount` - the lease's whole prepaid balance, in cents: `prepaidBalance` from [Leases Search](#leases-search)
* `reason` - why the balance is refunded, at most 255 characters. Shown to staff in Cubby
* `bypassApproval` - `true` to refund the balance at once, `false` to send the request to Cubby's approval queue

### Optional Properties
* `checkNumber` - the number of the check you issued, at most 255 characters. Required when `bypassApproval` is
  `true`, and ignored when it is `false`
* `address` - where the check is mailed. Shown to staff in Cubby

### Response Parameters
* `status` - `APPLIED` when the balance was refunded, `PENDING_APPROVAL` when the request waits for approval
* `amount` - the amount refunded or waiting for approval, in cents

### Error Conditions
* `400` with code `8101` - the lease's prepaid balance is no longer `amount`
* `400` with code `8102` - a balance refund of the lease is already waiting for approval
* `400` - the lease is still active, `checkNumber` is missing while `bypassApproval` is `true`, or `reason` is longer
  than 255 characters
* `403` - the API key does not hold the [Credits and Waives](#credits-and-waives) role for the lease's facility

### Enable AutoPay

`POST /v1/leases/enable-auto-pay`

> Request Body — leases/enable-auto-pay

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "paymentMethodId": "pm_V4w64pjUwVK"
}
```

Enables AutoPay for a lease using a saved payment method.  With AutoPay enabled, the tenant will be automatically charged for the amount due on the next charge date of the lease, and on subsequent charge dates until AutoPay is disabled.

### Required Properties
* `leaseId` - the ID of the lease to enable AutoPay for
* `paymentMethodId` - the ID of the payment method to use for AutoPay. It must belong to the customer on the lease
  and be held at the payment provider the lease's facility currently uses — a method the facility cannot charge is
  rejected with a `400`

### Disable AutoPay

`POST /v1/leases/disable-auto-pay`

> Request Body — leases/disable-auto-pay

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK"
}
```

Disables AutoPay for a lease. If the lease requires AutoPay, this also lifts that
requirement, so the tenant can manage AutoPay again.

## Payment Methods

- [Payment Methods Search](#payment-methods-search)
- [Generating a Payment Token](#generating-a-payment-token)
- [Create Payment Method](#create-payment-method)
- [Delete Payment Method](#delete-payment-method)

### Payment Methods Search

`POST /v1/payment-methods/search`

> Request Body — payment-methods/search

```json-doc
{
  "where": {
    "customerId": "cust_BqaN6zApXCH"
  }
}
```

> Response Body — payment-methods/search

```json-doc
{
  "status": 200,
  "data": {
    "paymentMethods": [
      {
        "paymentMethodId": "pm_V4w64pjUwVK",
        "type": "CREDIT_CARD | ACH | ACSS",
        "paymentServiceProvider": "STRIPE | PAYABLI | DEMO",
        "cardBrand": "VISA | MASTERCARD | AMERICAN_EXPRESS | DISCOVER | DINERS_CLUB | JCB | MAESTRO | UNIONPAY | MIR | ELO | HIPER | HIPERCARD | FORBRUGSFORENINGEN | VISA_ELECTRON | UNKNOWN",
        "cardLastFour": "1234",
        "cardExpiration": "03/24",
        "achAccountLastFour": "1234",
        "achAccountType": "CHECKING | SAVINGS",
        "achAccountHolder": "Bebe Flatley",
        "acssAccountHolderType": "PERSONAL | BUSINESS",
        "acssAccountHolder": "Bebe Flatley",
        "acssAccountLastFour": "0001"
      }
    ]
  }
}
```

Search for saved payment methods by customer. Every saved method is returned, including methods held at a
payment provider the customer's facilities no longer use — read `paymentServiceProvider` to tell them apart, and
only charge a method at a facility running on the same provider.

### Required Properties
* `customerId` - the ID of the customer

### Response Properties
* `paymentServiceProvider` - the payment gateway holding this method's token. A method can only be charged at a
  facility running on the same provider; [Make Payment](#make-payment) rejects a mismatch with a `400`

### Generating a Payment Token

Before creating a payment method in Cubby, you must first generate a single-use token through
your organization's payment gateway. The token is then passed to the
[Create Payment Method](#create-payment-method) endpoint below as the `token` property, or to
[Checkout](#checkout) and [Make Payment](#make-payment) as `payment.token`.

Cubby supports two payment gateways — **Stripe** and **Payabli** — configured per facility. A
given facility uses exactly one of them. To determine which gateway a facility uses, call the
[Facilities Search](#facilities-search) endpoint and read the `paymentServiceProvider` field
(`STRIPE` or `PAYABLI`) on the facility. Cubby provides the corresponding publishable key. Follow
the flow for that facility's gateway below; the resulting token is sent to the Cubby API in
exactly the same way regardless of gateway.

Each gateway tokenizes credit cards and bank accounts differently, so follow the flow below that
matches both the facility's gateway and the `methodType` you are collecting.

#### Stripe

Use this flow for facilities whose `paymentServiceProvider` is `STRIPE`. Your Stripe publishable
key (`STRIPE_PK`) will be provided by Cubby.

Begin by loading the Stripe.js library on the page where you collect card details.

> Step 1a: Load Stripe.js

```html
<script src="https://js.stripe.com/clover/stripe.js"></script>
```

With the library loaded, create a Stripe instance with your publishable key and an Elements group
in `setup` mode with manual payment-method creation. This renders the card input fields your
customer will fill in.

> Step 1b: Initialize Stripe Elements

```js
const stripe = Stripe(STRIPE_PK);
const stripeElements = stripe.elements({
    loader: 'auto',
    mode: 'setup',
    currency: 'usd',
    payment_method_types: ['card'],
    paymentMethodCreation: 'manual',
});
```

Once the customer has entered their card details, submit the Elements form and create a payment
method, supplying the cardholder's billing details. The resulting `paymentMethod.id` is the token
you will pass to the Cubby API.

> Step 2: Create a Stripe payment method

```js
await stripeElements.submit();
const { paymentMethod, error } = await stripe.createPaymentMethod({
    elements: stripeElements,
    params: {
        billing_details: {
            name: 'Bebe Flatley',
            email: 'bebe.flatley@example.com',
            phone: '+15943590263',
            address: {
                country: 'US',
                postal_code: '15219',
                state: null,
                city: null,
                line1: null,
                line2: null,
            },
        },
    },
});
```

##### Bank accounts (`ACH`)

For a US bank account, initialize Elements exactly as above but with
`payment_method_types: ['us_bank_account']`, and render the bank-account input instead of the card
input. Collect the account holder's name alongside it.

> Step 2 (ACH): Create a Stripe payment method from a bank account

```js
await stripeElements.submit();
const { paymentMethod, error } = await stripe.createPaymentMethod({
    elements: stripeElements,
    params: {
        billing_details: {
            name: 'Bebe Flatley',
        },
    },
});
```

The resulting `paymentMethod.id` is the token. Read the last four digits from
`paymentMethod.us_bank_account.last4` for the `achAccountLastFour` property.

##### Bank accounts (`ACSS`)

Canadian pre-authorized debit does not use Elements. Collect the account, transit and institution
numbers yourself and pass them directly to `createPaymentMethod`. An email address is required by
Stripe for the pre-authorized debit agreement.

> Step 2 (ACSS): Create a Stripe payment method from a Canadian bank account

```js
const { paymentMethod, error } = await stripe.createPaymentMethod({
    type: 'acss_debit',
    billing_details: {
        name: 'Bebe Flatley',
        email: 'bebe.flatley@example.com',
    },
    acss_debit: {
        account_number: '000123456789',
        transit_number: '11000',
        institution_number: '000',
    },
});
```

The resulting `paymentMethod.id` is the token.

#### Payabli

Use this flow for facilities whose `paymentServiceProvider` is `PAYABLI`. Payabli card capture is
powered by [Basis Theory](https://developers.basistheory.com/) web elements; install the
`@basis-theory/web-elements` package to begin.

First, add a container element to your page. Basis Theory will mount its secure card input into
this element.

> Step 1a: Add a mount point

```html
<div id="card-element"></div>
```

Initialize Basis Theory with the publishable key (`BT_PK`) and environment (`test` or
`production`) provided by Cubby, then create a `card` element and mount it into the container you
just added.

> Step 1b: Initialize Basis Theory

```js
import { basistheory } from '@basis-theory/web-elements';

const bt = await basistheory(BT_PK, { environment: 'test' });
const cardElement = bt.createElement('card', {
    autoComplete: {
        number: 'on',
        expirationDate: 'on',
        csc: 'on',
    },
});
cardElement.mount('#card-element');
```

Once the customer has entered their card details, create a token from the card element.
The resulting `token.id` is the token you will pass to the Cubby API. Do not use
`bt.tokenIntents.create` — token intents are not accepted by the Cubby API and will fail
when the payment is processed.

> Step 2: Create a Basis Theory token

```js
const token = await bt.tokens.create({
    type: 'card',
    data: cardElement,
});
```

##### Bank accounts (`ACH`)

For a US bank account, create two `text` elements — one for the routing number and one for the
account number — and mount them the same way as the card element. Tokenize both together as a
`bank` token.

> Step 2 (ACH): Create a Basis Theory bank token

```js
const token = await bt.tokens.create({
    type: 'bank',
    data: {
        routing_number: routingNumberElement,
        account_number: accountNumberElement,
    },
});
```

The resulting `token.id` is the token. As with cards, do not use `bt.tokenIntents.create`.

`ACSS` is not available on Payabli facilities — Canadian pre-authorized debit requires a
Stripe-backed facility, and a request for it is rejected with a 400 error.

#### Send the token to Cubby

Use the token produced by your gateway — Stripe's `paymentMethod.id` or Basis Theory's `token.id`
— as the `token` value in the [Create Payment Method](#create-payment-method) endpoint below, or
as `payment.token` when paying move-in charges through [Checkout](#checkout) or paying with a card not
stored in Cubby through [Make Payment](#make-payment).

### Create Payment Method

`POST /v1/payment-methods/create`

> Request Body — payment-methods/create

```json-doc
{
    "token": "pm_card_visa",
    "methodType": "CREDIT_CARD",
    "cardBrand": "VISA",
    "cardExpiration": "03/24",
    "cardLastFour": "1234",
    "cardHolder": "Bebe Flatley",
    "cardFundingType": "CREDIT",
    "customerId": "cust_BqaN6zApXCH",
    "facilityId": "fac_C7bSZyPT6fp",
    "contact": {
        "address": "2055 Earnest Mountain",
        "address2": "Apt. 805",
        "city": "Johnston",
        "state": "Minnesota",
        "country": "USA",
        "zip": "15219",
        "email": "bebe.flatley@example.com",
        "phone": "+15943590263"
    }
}
```

> Response Body — payment-methods/create

```json-doc
{
  "status": 200,
  "data": {
    "paymentMethodId": "pm_V4w64pjUwVK"
  }
}
```

Creates a new payment method for a customer using a token generated by the payment gateway.

The caller must ensure the payment method has been successfully validated and authorized by the payment gateway before submission.
Unvalidated payment methods may be rejected by the payment gateway when used for a transaction.

### Required Properties
* `methodType` - the type of payment method, which can be `CREDIT_CARD`, `ACH` or `ACSS`
* `token` - the token generated by the payment gateway
* `customerId` - the ID of the customer
* `address` - the billing address associated with the payment method:
  * `address` - the street address
  * `address2` - the second line of the street address
  * `city` - the city
  * `state` - the state
  * `country` - the country
  * `zip` - the zip code
  * `email` - the email address
  * `phone` - the phone number
* If `methodType` is `CREDIT_CARD`, the following properties are also required:
  * `cardBrand` - the brand of the credit card, which can be one of the following:
    * `VISA`
    * `MASTERCARD`
    * `AMERICAN_EXPRESS`
    * `DISCOVER`
    * `DINERS_CLUB`
    * `JCB`
    * `MAESTRO`
    * `UNIONPAY`
    * `MIR`
    * `ELO`
    * `HIPER`
    * `HIPERCARD`
    * `FORBRUGSFORENINGEN`
    * `VISA_ELECTRON`
    * `UNKNOWN`
    * `cardExpiration` - the expiration date of the credit card in MM/YY format
    * `cardLastFour` - the last four digits of the credit card
    * `cardHolder` - the name of the cardholder
* If `methodType` is `ACH`, the following properties are also required:
  * `achAccountType` - the type of ACH account, which can be `CHECKING` or `SAVINGS`
  * `achAccountHolder` - the name of the account holder
  * `achAccountLastFour` - the last four digits of the ACH account
* If `methodType` is `ACSS`, the following properties are also required:
  * `acssAccountHolderType` - the type of ACSS account holder, which can be `PERSONAL` or `BUSINESS`
  * `acssAccountHolder` - the name of the account holder
  * `acssAccountLastFour` - the last four digits of the ACSS account

### Optional Properties

* `cardFundingType` - when `methodType` is `CREDIT_CARD`, how the card is funded, which can be `CREDIT`, `DEBIT`, `PREPAID` or `UNKNOWN`. Send the funding type your payment gateway reports for the card. When omitted, the card is saved as `UNKNOWN`. Credit-card processing fees are charged only on cards saved as `CREDIT`, so a card saved without a funding type is not charged the fee, even at a facility that has processing fees configured.
* `facilityId` - the facility the customer will use the payment method at. On a Stripe facility, the card check
  the bank sees when the card is saved, a $0 authorization, then shows the facility's name instead of Cubby's.
  Cubby also uses it to attribute the payment provider's fees for saving the method to that facility, so a client
  that is invoiced per facility must send it. The facility must belong to the customer's organization, and the API
  key must hold the permission to manage payment methods at that facility; otherwise the request is rejected with a
  `403` and nothing is sent to the payment gateway. A card saved without `facilityId` can still be charged at any of
  the customer's facilities. Bank accounts (`ACH`, `ACSS`) are always verified under Cubby's name.

### Delete Payment Method

`POST /v1/payment-methods/delete`

> Request Body — payment-methods/delete

```json-doc
{
  "paymentMethodId": "pm_V4w64pjUwVK"
}
```

> Response Body — payment-methods/delete

```json-doc
{
  "status": 200
}
```

Removes a saved payment method from its customer in Cubby, including the customer's only one. Leases that paid with it through AutoPay are taken off AutoPay. The card stays with the payment provider: on a Stripe facility it remains attached to the customer in Stripe.

A lease whose AutoPay is required by the facility keeps its payment method: deleting it is rejected with a `400`
and the error `Set another card for AutoPay first`. Enroll the lease with another payment method through
[Enable AutoPay](#enable-autopay) first.

### Required Properties
* `paymentMethodId` - the ID of the payment method to delete

## Products

- [Products Search](#products-search)

### Products Search

`POST /v1/products/search`

> Request Body — products/search

```json-doc
{
  "where": {
    "facilityId": "fac_C7bSZyPT6fp"
  }
}
```

> Response Body — products/search

```json-doc
{
  "status": 200,
  "data": {
    "products": [
      {
        "productId": "prod_8XyZab9CdEf",
        "name": "Disc Lock 70mm",
        "category": "Locks",
        "unitPrice": 1376,
        "tracked": true,
        "quantity": 12,
        "channelAvailability": "ALL"
      },
      {
        "productId": "prod_3kLmN2pQrSt",
        "name": "Box - 1.5 Cube (16x12x12)",
        "category": "Boxes",
        "unitPrice": 449,
        "tracked": false,
        "quantity": null,
        "channelAvailability": "CUBBY_ONLY"
      }
    ]
  }
}
```

Returns the merchandise a facility sells: every active product assigned to the facility with a price
above zero, with the price the facility charges for it. A product priced at zero is not listed,
because it cannot be sold through checkout. Use the `productId` values in the `products` property of
[Get Move-In Charges](#get-move-in-charges) and [Checkout](#checkout) to sell merchandise with a
lease.

`unitPrice` is the facility's own retail price for the product when one is configured, otherwise the
product's default price, in cents and before tax. It is the price at the time of the call and is not
reserved.

`quantity` is informational. For a product whose stock the facility tracks it is the current stock
on hand and may be zero or negative, because Cubby accepts sales regardless of stock. A product
stocked in fractions, such as gallons, can have up to two decimals, such as `2.75`; whole stock is a
whole number, such as `3`. Products that do not track stock return `null`. The API neither hides nor
blocks out-of-stock products; whether to offer them is the integrator's decision.

`channelAvailability` is where the operator sells the product. `ALL` means every channel, including your
website. `CUBBY_ONLY` means the operator sells it through Cubby only, so a website should not offer it.
Products Search returns every product either way, and Get Move-In Charges and Checkout do not check it:
filtering is the integrator's decision. It is `null` when the organization does not use channel
availability.

### Required Properties
* `facilityId` - limits results to the products sold at a particular facility. Omitting it, or naming a facility the key cannot access, is rejected with a `403`.

### Response Parameters
* `productId` - the ID of the product
* `name` - the product name
* `category` - the product category configured by the operator, or `null`
* `unitPrice` - the price of one unit at this facility, in cents, before tax
* `tracked` - whether the facility tracks stock for this product
* `quantity` - the current stock of a tracked product, with up to two decimals; `null` when `tracked` is `false`
* `channelAvailability` - `ALL` or `CUBBY_ONLY`, the channels the operator sells the product through; `null` when the organization does not use channel availability

## Ledgers

- [Ledger Search](#ledger-search)

### Ledger Search
`POST /v1/ledgers/search`

> Request Body — ledgers/search

```json-doc
{
  "where": {
    // one of:
    "leaseId": "lease_V4w64pjUwVK"
    // "facilityId": "fac_C7bSZyPT6fp"
  }
}
```

> Response Body — ledgers/search

```json-doc
{
  "status": 200,
  "data": {
    "ledgers": [
      {
        "leaseId": "lease_V4w64pjUwVK",
        "balances": {
          "totalDue": 1500,
          "deposit": 20000,
          "prepaid": 0,
          "credit": 0
        },
        "bookEntries": [
          {
            "bookEntryId": "be_JfNkzV4itfk",
            "type": "CHARGE",
            "entryTime": "2024-08-26T07:30:50.689691",
            "amount": 2500,
            "amountPaid": 2500,
            "paymentTime": "2024-08-26T07:30:50.826992",
            "details": {
              "category": "FEE",
              "description": "Move-in Fee",
              "waive": false
            }
          },
          {
            "bookEntryId": "be_Q7wLr3TzXbd",
            "type": "CHARGE",
            "entryTime": "2024-08-26T07:30:50.689691",
            "amount": 20000,
            "amountPaid": 20000,
            "paymentTime": "2024-08-26T07:30:50.826992",
            "details": {
              "category": "DEPOSIT",
              "waive": false
            }
          },
          {
            "bookEntryId": "be_M2hVc8KpNsy",
            "type": "CHARGE",
            "entryTime": "2024-08-26T07:30:50.689691",
            "amount": 10000,
            "amountPaid": 10000,
            "paymentTime": "2024-08-26T07:30:50.826992",
            "details": {
              "category": "RENT",
              "accruesOn": "2024-01-01",
              "accruesThrough": "2024-01-31",
              "waive": false
            }
          },
          {
            "bookEntryId": "be_T9dGx4RjWqa",
            "type": "CHARGE",
            "entryTime": "2024-08-26T07:30:50.689691",
            "amount": 450,
            "amountPaid": 450,
            "paymentTime": "2024-08-26T07:30:50.826992",
            "details": {
              "category": "TAX_STATE",
              "accruesOn": "2024-01-01",
              "accruesThrough": "2024-01-31",
              "description": "4.5%",
              "waive": false
            }
          },
          {
            "bookEntryId": "be_H5nBz6FmPvt",
            "type": "CHARGE",
            "entryTime": "2024-08-26T07:30:50.689691",
            "amount": 50,
            "amountPaid": 50,
            "paymentTime": "2024-08-26T07:30:50.826992",
            "details": {
              "category": "TAX_LOCAL",
              "accruesOn": "2024-01-01",
              "accruesThrough": "2024-01-31",
              "description": "0.5%",
              "waive": false
            }
          },
          {
            "bookEntryId": "be_W3kSj7CyLrg",
            "type": "PAYMENT",
            "entryTime": "2024-08-26T07:30:50.826992",
            "amount": -33000,
            "details": {
              "method": "CASH"
            }
          },
          {
            "bookEntryId": "be_D8pXq2VhTnc",
            "type": "CHARGE",
            "entryTime": "2024-08-26T07:30:51.983019",
            "amount": 30000,
            "amountPaid": 30000,
            "paymentTime": "2024-08-26T07:30:51.983019",
            "details": {
              "category": "PREPAID",
              "waive": false
            }
          },
          {
            "bookEntryId": "be_Z4rMf9GbKws",
            "type": "PAYMENT",
            "entryTime": "2024-08-26T07:30:51.983019",
            "amount": -30000,
            "details": {
              "method": "CASH"
            }
          },
          {
            "bookEntryId": "be_N6tJy5HdQxv",
            "type": "CHARGE",
            "entryTime": "2024-08-26T07:30:52.327646",
            "amount": 1500,
            "amountPaid": 0,
            "details": {
              "category": "FEE",
              "description": "Manual Fee",
              "waive": false
            }
          },
          {
            "bookEntryId": "be_C2vPk8LzRmf",
            "type": "PAYMENT",
            "entryTime": "2024-08-26T07:30:52.431402",
            "amount": 30000,
            "details": {
              "method": "CASH"
            }
          },
          {
            "bookEntryId": "be_X7gWn3BqSjh",
            "type": "PAYMENT",
            "entryTime": "2024-08-26T07:30:52.43866",
            "amount": -30000,
            "details": {
              "method": "PREPAID"
            }
          },
          {
            "bookEntryId": "be_RMhnGWgFSnp",
            "type": "CHARGE",
            "entryTime": "2024-08-26T07:30:53.063417",
            "amount": 5000,
            "amountPaid": 0,
            "details": {
              "category": "FEE",
              "description": "Test fee",
              "waive": false
            }
          },
          {
            "bookEntryId": "be_K7egMpsjeEs",
            "type": "CHARGE",
            "entryTime": "2024-08-26T07:30:54.70939",
            "amount": -5000,
            "amountPaid": 0,
            "details": {
              "category": "FEE",
              "description": "Test fee",
              "waive": true
            }
          }
        ]
      }
    ]
  }
}
```

Returns the ledger of a lease, or of every lease at a facility: what the customer was charged, paid and was credited.

### Required Properties

Exactly one of the following must be provided. Sending neither, or both, is rejected with a `403`.

* `leaseId` - the ID of the lease to retrieve the ledger for
* `facilityId` - the ID of the facility to retrieve the ledger for

### Expansions
* `waivableAmounts` - adds `waivableAmount` to every `CHARGE` entry, for [Waive Charge](#waive-charge). Requires
  `leaseId`; a search by `facilityId` with this expansion is rejected with a `400`

### Balances
* `totalDue` - what the customer owes on the lease, in cents
* `deposit` - the deposit held, in cents
* `prepaid` - the prepaid balance, in cents: money paid ahead of charges
* `credit` - the credit balance, in cents: credit issued to the lease and not yet used on a charge. Send it as
  `expectedCreditBalance` to [Issue Credit](#issue-credit)

### Book entry structure
* `bookEntryId` - the ID of the book entry
* `type` - the type of the entry, which can be `CHARGE`, `PAYMENT`, `TRANSFER`, or `WRITE_OFF`
* `entryTime` - the date and time the entry was made
* `amount` - the amount of the entry in cents: positive when it adds to what the customer owes, such as a charge or
  a refunded payment, and negative when it reduces it, such as a payment, a discount or a waive
* `amountPaid` - on `CHARGE` and `TRANSFER` entries: how much of the entry has been paid, in cents. A `PAYMENT` entry that
  refunds a balance, such as prepaid money, can have it too. Omitted when Cubby cannot match the lease's payments to its
  charges
* `paymentTime` - the date and time an entry with `amountPaid` was fully paid. Omitted until then
* `waivableAmount` - only with the `waivableAmounts` expansion, on `CHARGE` entries: how much of the charge, before
  tax, can still be waived, in cents. `0` for a charge that cannot be waived or has been waived in full. Send it as
  `expectedWaivableAmount` to [Waive Charge](#waive-charge)
* `details` - an object containing additional details about the entry:
  * for `CHARGE` entries:
    * `category` - the category of the charge, which can be `RENT`, `COVERAGE`, `FEE`, `RETAIL_SALE`, `DISCOUNT`, `TAX_STATE`, `TAX_LOCAL`, `DAMAGE`, `AUCTION`, `PREPAID`, `CREDIT`, `DEPOSIT` or `UNKNOWN`
    * `accruesOn` - the first day of the period the charge covers
    * `accruesThrough` - the last day of the period the charge covers
    * `coverageLevelId` - for `COVERAGE` charges, the ID of the coverage level
    * `description` - a description of the charge
    * `waive` - a boolean indicating if the charge is a waive
  * for `PAYMENT` entries:
    * `method` - the payment method used for the payment, which can be `PREPAID`, `CREDIT`, `DEPOSIT`, `CREDIT_CARD`, `OFFLINE_CARD`, `CASH`, `ACH`, `ACSS`, `CHECK`, `E_TRANSFER`, `MONEY_ORDER`, `ONLINE_BANKING`, `VENMO`, `PAYPAL`, `ZELLE`, `CASH_APP`, `EXTERNAL`
    * `cardType` - the type of card used for the payment
    * `cardLastFour` - the last 4 digits of the card used for the payment
    * `checkNumber` - the check number used for the payment
  * for `TRANSFER` entries:
    * `source` - the source of the transfer, which can be `LEASE_BALANCE`, `IMPORTED_BALANCE` or `IMPORTED_DEPOSIT`
  * for `WRITE_OFF` entries:
    * `explanation` - the reason for the write-off 

## Coverage

- [Add private policy info](#add-private-policy-info)
- [Remove private policy info](#remove-private-policy-info)
- [Download Private Policy](#download-private-policy)
- [Approve Private Policy](#approve-private-policy)
- [Reject Private Policy](#reject-private-policy)
- [Coverage plans](#coverage-plans)
- [Coverage Policies Search](#coverage-policies-search)
- [Coverage Enroll](#coverage-enroll)
- [Coverage Policy Unenroll](#coverage-policy-unenroll)
- [Cancel Coverage Change](#cancel-coverage-change)

### Add private policy info

`POST /v1/coverage/add-private-policy`

> Request Body — coverage/add-private-policy

```json-doc
{
  "leaseId": "lease_<ID>",
  "policyNumber": "123456",
  "expirationDate": "2024-06-19"
}
```

Sets the private policy number and expiration date of a lease, replacing any already set.

### Required Properties
* `leaseId` - the ID of the lease to set the private policy info for
* `policyNumber` - the policy number for the private coverage policy
* `expirationDate` - the expiration date for the private coverage policy

### Error Conditions
* `expirationDate` must not be in the past

### Remove private policy info

`POST /v1/coverage/remove-private-policy`

> Request Body — coverage/remove-private-policy

```json-doc
{
  "leaseId": "lease_<ID>"
}
```

Removes the private policy number and expiration date of a lease. The private policy document and the lease's
coverage are unchanged.

### Download Private Policy

`POST /v1/coverage/download-private-policy`

> Request Body — coverage/download-private-policy

```json-doc
{
  "leaseId": "lease_<ID>"
}
```

> Response Headers
```
Content-Type: application/pdf
Content-Disposition: attachment; filename="private_policy.pdf"
```
> Response Body — coverage/download-private-policy

The private policy document as a binary stream, with the file's own `Content-Type`, such as `application/pdf` or
`image/png`.

### Required Properties
* `leaseId` - the ID of the lease whose private policy document to download

### Error Conditions
* The lease must not be on a coverage plan
* The lease must have a private policy document

### Approve Private Policy

`POST /v1/coverage/approve-private-policy`

> Request Body — coverage/approve-private-policy

```json-doc
{
  "leaseId": "lease_<ID>"
}
```

Approves the lease's private policy document, as approving it in Cubby does. The lease's coverage is unchanged.

### Required Properties
* `leaseId` - the ID of the lease whose private policy document to approve

### Error Conditions
* The lease must not be on a coverage plan
* The lease must have a private policy document

### Reject Private Policy

`POST /v1/coverage/reject-private-policy`

> Request Body — coverage/reject-private-policy

```json-doc
{
  "leaseId": "lease_<ID>"
}
```

Rejects the lease's private policy document, as rejecting it in Cubby does. The document, policy number and
expiration date stay on the lease, and its coverage is unchanged.

### Required Properties
* `leaseId` - the ID of the lease whose private policy document to reject

### Error Conditions
* The lease must not be on a coverage plan
* The lease must have a private policy document

### Coverage plans
`POST /v1/coverage-levels/search`

> Request Body — coverage-levels/search

```json-doc
{
  "where": {
    // one of:
    "pricingGroupId": "pg_4a2da7d271a"
    // "facilityId": "fac_C7bSZyPT6fp", // Deprecated. Use pricingGroupId
  },
  "expansions": [ "coverageProgram" ]
}
```

> Response Body — coverage-levels/search

```json-doc
{
  "status": 200,
  "data": {
    "coverageLevels": [
      {
        "coverageLevelId": "covlevel_<ID>",
        "coverageProgramId": "covprogram_<ID>",
        "provider": "SAFELEASE", // Deprecated. Use provider from the coverageProgram expansion
        "policyNumber": "123456",  // Deprecated. Use policyNumber from the coverageProgram expansion 
        "active": true | false,
        "default": true | false,
        "coverageAmount": 100000,
        "premiumAmount": 1500,
        "pricingGroupIds": ["pg_4a2da7d271a", "pg_9f13ab77c22"]
      },
      { /* ... */ }
    ],
    "coveragePrograms": [
      {
        "coverageProgramId": "covprogram_<ID>",
        "provider": "SAFELEASE",
        "policyNumber": "123456",
        "coverageOptions": {
          "allowTenantOwnInsurance": true,
          "hideTenantOwnInsuranceOnStorefront": false,
          "allowWaiveInsurance": true,
          "hideWaiveInsuranceOnStorefront": false
        }
      }
    ]
  }
}
```

Search for coverage levels by pricing group. Coverage is configured per pricing group, so
each coverage level is returned once with `pricingGroupIds` listing every pricing group it applies to.
Filtering by `facilityId` is deprecated but still supported; it returns the union of coverage levels
across all of the facility's pricing groups.

Each coverage level belongs to a coverage program, identified by `coverageProgramId`. Request the
`coverageProgram` expansion to also receive the program object(s) — returned as the `coveragePrograms`
array — which carry the program-wide `coverageOptions`.

### Required Properties

One of the following must be provided. Sending neither is rejected with a `403`. When both are sent, `pricingGroupId`
is used.

* `pricingGroupId` - limits results to coverage levels of a particular pricing group
* `facilityId` - **Deprecated.** Use `pricingGroupId`. Limits results to coverage levels across all pricing groups in a particular facility

### Response Properties
* `pricingGroupIds` - the pricing groups this coverage level is available in
* `premiumAmount` - the premium in cents, per one billing cycle of the facility the coverage is sold at. See
  [Billing Cycles](#billing-cycles)

### Optional Properties
* `expansions` - an array of strings which can be used to include additional data in the response; the only supported
  value for this endpoint is `coverageProgram`

### Response Parameters
* `coverageProgramId` - the ID of the coverage program this level belongs to; use it to associate a level with an
  entry in the `coveragePrograms` expansion
* `default` - whether this coverage level is the program's default (the level preselected on Cubby storefronts)
* `provider` / `policyNumber` - the coverage provider and policy number. These are attributes of the coverage program
  and are duplicated onto each level for convenience so they remain available when the `coverageProgram` expansion is
  not requested. The `coverageProgram` object is the source of truth; the level-level copies may be removed in a
  future major version.

### Expansions
* `coverageProgram` - returns the distinct coverage program(s) for the matched levels as the `coveragePrograms` array.
  Join each level to its program via `coverageProgramId`. Each program entry carries:
  * `coverageProgramId` - the program ID (join key with `coverageLevel.coverageProgramId`)
  * `provider` - the coverage provider
  * `policyNumber` - the program's policy number
  * `coverageOptions` - the program's additional options governing the coverage step:
    * `allowTenantOwnInsurance` - tenants may use their own insurance coverage (with proof of insurance)
    * `hideTenantOwnInsuranceOnStorefront` - hide the own-insurance option from online booking
    * `allowWaiveInsurance` - tenants may opt out of coverage
    * `hideWaiveInsuranceOnStorefront` - hide the opt-out option from online booking


### Coverage Policies Search
`POST /v1/coverage/search`

> Request Body — coverage/search

```json-doc
{
  "where": {
    // one of:
    "facilityId": "fac_C7bSZyPT6fp",
    // "leaseId": "lease_V4w64pjUwVK"
    "activeOnOrAfter": "2024-03-01",
    "activeOnOrBefore": "2024-10-31"
  }
}
```

> Response Body — coverage/search

```json-doc
{
  "status": 200,
  "data": {
    "coverages": [
      {
        "leaseId": "lease_V4w64pjUwVK",
        "facilityId": "fac_C7bSZyPT6fp",
        "startDate": "2024-05-01",
        "endDate": "2024-07-01",
        "coverageAmount": 100000,
        "premiumAmount": 1500
      },
      {/* ... */}
    ]
  }
}
```

### Required Properties

Exactly one of the following must be provided. Sending neither, or both, is rejected with a `403`.

* `facilityId` - limits results to policies in a particular facility 
* `leaseId` - limit results to policies for a particular lease

### Optional Properties
* `activeOnOrAfter` - limits results to policies which are active on or after a specific date
* `activeOnOrBefore` - limits results to policies which are active on or before a specific date

### Coverage Enroll
`POST /v1/coverage/enroll`

> Request Body — coverage/enroll

```json-doc
{
  "leaseId": "lease_<ID>",
  "coverageLevelId": "covlevel_<ID>",
  "immediate": true | false
}
```

> Response Body — coverage/enroll

```json-doc
{
  "status": 200,
  "data": {
    "result": "CHANGED"
  }
}
```

If `immediate` is true, immediately enrolls a lease at the specified coverage level. Charges to the next rent date are
automatically prorated. Any coverage which is already paid for is cancelled, with the unused portion credited to the
account.

If `immediate` is false, changes will take effect on the next rent date.

### Response Properties
* `result` - what the call did:
  * `CHANGED` - the lease was enrolled
  * `UNCHANGED` - the lease was already on this coverage level; nothing was charged
  * `SCHEDULED` - the enrollment takes effect on the next rent date

### Error Conditions
* Only active leases can be enrolled
* Only leases where `coverageAutoenrollable` is `true` can be enrolled
* A lease with a scheduled coverage change can't be enrolled. Cancel the change first with
  [Cancel Coverage Change](#cancel-coverage-change)


### Coverage Policy Unenroll
`POST /v1/coverage/unenroll`

> Request Body — coverage/unenroll

```json-doc
{
  "leaseId": "lease_<ID>",
  "immediate": true | false
}
```

> Response Body — coverage/unenroll

```json-doc
{
  "status": 200,
  "data": {
    "result": "CHANGED"
  }
}
```

Moves a lease off its coverage plan: to `PRIVATE_POLICY` when the facility's coverage program allows the customer's own
insurance, otherwise to `NONE`.

If `immediate` is true, immediately unenrolls a lease from coverage. Any coverage which is already paid for is cancelled, 
with the unused portion credited to the account.

If `immediate` is false, changes will take effect on the next rent date.

### Response Properties
* `result` - `CHANGED`, `UNCHANGED` (the lease already had that coverage type) or `SCHEDULED`

### Error Conditions
* Only active leases can be unenrolled
* The coverage program must allow the customer's own insurance or no coverage
* A lease with a scheduled coverage change can't be unenrolled. Cancel the change first with
  [Cancel Coverage Change](#cancel-coverage-change)

### Cancel Coverage Change
`POST /v1/coverage/cancel-coverage-change`

> Request Body — coverage/cancel-coverage-change

```json-doc
{
  "leaseId": "lease_<ID>"
}
```

Cancels the lease's scheduled coverage change, shown as `coverageChange` in [Leases Search](#leases-search). The lease
keeps its current coverage.

### Required Properties
* `leaseId` - the ID of the lease whose scheduled coverage change to cancel

### Error Conditions
* The lease must have a scheduled coverage change


## Payments

- [Payments Search](#payments-search)
- [Refund Payment](#refund-payment)

### Payments Search

`POST /v1/payments/search`

> Request Body — payments/search

```json-doc
{
  "where": {
    // one of:
    "facilityId": "fac_C7bSZyPT6fp",
    // "customerId": "cust_BqaN6zApXCH"
    // "leaseId": "lease_9wKq3vTn2Bd"
    "paymentDateOnOrAfter": "2024-03-01",
    "paymentDateOnOrBefore": "2024-03-31"
  }
}
```

> Response Body — payments/search

```json-doc
{
  "status": 200,
  "data": {
    "payments": [
      {
        "paymentId": "payment_V4w64pjUwVK",
        "createdAt": "2024-03-01T12:00:00",
        "amount": 1500,
        "customerId": "cust_BqaN6zApXCH",
        "methodType": "CREDIT_CARD" | "ACH" | "ACSS" | "CASH" | "CASH_APP" | "CHECK" | "E_TRANSFER" | "MONEY_ORDER" | "OFFLINE_CARD" | "ONLINE_BANKING" | "PAYPAL" | "VENMO" | "ZELLE",
        "status": "SUCCEEDED" | "DECLINED" | "FAILED" | "REFUND_INITIATED" | "REFUNDED" | "DISPUTED" | "DIRECT_DEBIT_RETURN" | "PENDING",
        "reason": "Insufficient funds",
        "explanation": "The account did not have sufficient funds to cover the transaction amount."
      },
      {/* ... */}
    ]
  }
}
```

Returns the payments of a facility, a customer or a lease.

`paymentId` is the same identifier that [Checkout](#checkout) returns as `paymentTransactionId` and that
[Make Payment](#make-payment) returns as `paymentId`, so a payment taken through either of those endpoints can
be looked up here.

### Required Properties

Exactly one of the following must be provided. Sending none, or more than one, is rejected with a `403`.

* `facilityId` - the ID of the facility that took the payments
* `customerId` - the ID of the customer who paid
* `leaseId` - the ID of the lease the payments were for

### Optional Properties
* `paymentDateOnOrAfter` - limits results to payments made on or after this date
* `paymentDateOnOrBefore` - limits results to payments made on or before this date

### What each search returns

| Search by | Returns | Dates |
|---|---|---|
| `facilityId` | Every payment taken at the facility, including merchandise and auction payments | Send both. If either is missing, you get the month up to today |
| `customerId` | The customer's full payment history at every facility your API key can access, including merchandise and auction payments | Ignored |
| `leaseId` | Payments and payment attempts for the lease | Optional, and each works on its own |

Dates are in the facility's time zone and match when the payment was made. Results are newest first.

A refund is not a separate result. It changes the `status` of the original payment, which keeps its original date.

### One payment can pay for multiple leases

A customer renting several units can pay for them all in one payment, and a search by any of those leases returns it.
`amount` is always the full payment, so adding it up across a customer's leases counts the payment more than once. To see
how much went to one lease, read the `PAYMENT` entries in its ledger with [Ledger Search](#ledger-search).

### Response Parameters
* `paymentId` - the ID of the payment
* `createdAt` - the date and time the payment was made, in the facility's time zone
* `amount` - the original amount of the payment, in cents
* `customerId` - the ID of the customer who paid
* `methodType` - how the customer paid
* `status` - the state of the payment, as described below
* `reason` - a short label for the status, such as why a payment was declined
* `explanation` - more detail on `reason`, when there is any

### Not every payment is money received

`amount` never changes, so adding up `amount` without checking `status` overstates what was paid:

* `SUCCEEDED` - the payment was approved
* `PENDING` - the payment has not been approved yet
* `DECLINED` - the payment was refused, and nothing is posted to the lease's ledger
* `FAILED` - the payment could not be processed, or staff marked it as failed, such as a bounced check
* `DIRECT_DEBIT_RETURN` - the bank returned an ACH or ACSS payment
* `DISPUTED` - the cardholder disputed the payment
* `REFUND_INITIATED` - a refund was sent and has not settled yet
* `REFUNDED` - all or part of the payment was refunded

When a payment that is already on the lease's ledger fails, is returned, disputed or refunded, a second `PAYMENT`
entry takes the money back. For a refund, that entry shows how much was refunded. See [Ledger Search](#ledger-search).

### Refund Payment

`POST /v1/payments/refund`

> Request Body — payments/refund

```json-doc
{
  "paymentId": "payment_V4w64pjUwVK",
  "amount": 2500,
  "reason": "Charged twice",
  "bypassApproval": true,
  // Required when the payment paid several leases
  "leaseAmounts": [
    { "leaseId": "lease_V4w64pjUwVK", "amount": 1500 },
    { "leaseId": "lease_9wKq3vTn2Bd", "amount": 1000 }
  ]
}
```

> Response Body — payments/refund

```json-doc
{
  "status": 200,
  "data": {
    "status": "APPLIED",
    "paymentStatus": "REFUNDED"
  }
}
```

Refunds all or part of a lease payment to the way it was paid. The refunded amount is added back to what each lease
owes. To pay out prepaid money left on a moved-out lease, use [Refund Balance](#refund-balance) instead.

With `bypassApproval` `true`, the refund is sent to the payment provider at once and Cubby records an approved
payment refund request with your `reason`. With `false`, the request waits in Cubby's approval queue and nothing is
refunded until staff approve it in Cubby.

A payment can be refunded only once, in full or in part: after a partial refund, the rest cannot be refunded. A bank
(ACH) payment must be refunded in full. Only lease payments can be refunded through the API: a payment that includes
merchandise, or pays for an auction, can only be refunded from the Cubby app.

A customer renting several units can pay for them in one payment, as described under
[Payments Search](#payments-search). To refund such a payment, say how much of the refund goes to each lease in
`leaseAmounts`: list every lease the payment paid, with amounts that add up to `amount`. Send `0` for a lease that
gets no refund. Each lease's amount cannot exceed what the payment applied to that lease, which
[Ledger Search](#ledger-search) shows as a `PAYMENT` entry.
For a payment that paid one lease, `leaseAmounts` can be omitted.

A card or bank refund that the payment provider does not settle at once is reported with `paymentStatus`
`REFUND_INITIATED`. It becomes `REFUNDED` in [Payments Search](#payments-search) once the provider settles it.
A partial refund is also reported as `REFUNDED`. If the provider refuses the refund, or the call to it fails, nothing
is refunded and the request is rejected with error code `8103`. You can retry it.

If the payment has already been refunded, or a refund of it is already waiting for approval, the request is rejected
with error code `8102`. A retry of a request that timed out is therefore safe.

### Required Properties
* `paymentId` - the ID of the payment, from [Payments Search](#payments-search)
* `amount` - the amount to refund, in cents. It cannot exceed the payment's `amount`
* `reason` - why the payment is refunded, at most 250 characters. Shown to staff in Cubby
* `bypassApproval` - `true` to refund the payment at once, `false` to send the request to Cubby's approval queue

### Optional Properties
* `leaseAmounts` - how the refund is split across the leases the payment paid. Required when it paid several
  * `leaseId` - the ID of a lease the payment paid
  * `amount` - the part of the refund for that lease, in cents

### Response Parameters
* `status` - `APPLIED` when the refund was sent, `PENDING_APPROVAL` when the request waits for approval
* `paymentStatus` - the payment's status after the request, as [Payments Search](#payments-search) reports it.
  It stays `SUCCEEDED` while the request waits for approval

### Error Conditions
* `400` with code `8102` - the payment has already been refunded, or a refund of it is already waiting for approval
* `400` with code `8103` - when `bypassApproval` is `true`: the payment provider refused or failed the refund, so
  nothing was refunded
* `400` - the payment did not succeed, is not a lease payment, is an ACH payment and `amount` is not its full
  amount, `leaseAmounts` is missing or does not match the leases the payment paid, or `reason` is longer than 250
  characters
* `400` - when `bypassApproval` is `true`: the payment is a card or bank payment imported from another system,
  which can't be refunded in Cubby, or the payment's facility is disabled
* `403` - the API key does not hold the [Credits and Waives](#credits-and-waives) role for the payment's facility

## Auctions

- [Auctions Search](#auctions-search)
- [Auction Create](#auction-create)
- [Start lien process](#start-lien-process)
- [Cancel lien process](#cancel-lien-process)
- [Settle auction](#settle-auction)
- [Complete auction](#complete-auction)

### Auctions Search
`POST /v1/auctions/search`

> Request Body — auctions/search

```json-doc
{
  "where": {
    // one of:
    "facilityId": "fac_C7bSZyPT6fp"
    // "auctionId": "auction_V4w64pjUwVK"
  },
  "expansions": [ "winningBidders", "leases", "units" ]
}
```

> Response Body — auctions/search

```json-doc
{
  "status": 200,
  "data": {
    "auctions": [
      {
        "auctionId": "auction_V4w64pjUwVK",
        "auctionTime": "2024-03-01T12:00:00",
        "advertisementDeadline": "2024-02-01T12:00:00",
        "leaseConfigurationId": "leaseconfig_4a2da7d271a",
        "auctionedLeases": [
          {
            "leaseId": "lease_V4w64pjUwVK",
            "unitId": "unit_GfNkzV4itfk",
            "lienStartDate": "2024-03-01",
            "lienEndDate": "2024-03-20",
            "status": "LISTED" | "NO_BIDS" | "SOLD" | "PAYMENT_RECEIVED" | "COMPLETE" | "CANCELLED",
            "winningBidderId": "cust_BqaN6zApXCH",
            "bidAmount": 10000,
            "remainingBid": 9000,
            "depositAmount": 5000,
            "cancellationReason": "LEASE_PAID" | "MANUAL" | "RESCHEDULED",
            "cancellationReasonNote": "Active duty",
            "cancelledBy": "user_HAfrnWiVEzm"
          }
        ]
      },
      {/* ... */}
    ],
    "winningBidders": [
      {
        "customerId": "cust_BqaN6zApXCH",
        "name": "John Smith",
        "firstName": "John",
        "lastName": "Smith",
        "contact": {
          "address": "2055 Earnest Mountain",
          "address2": "Apt. 805",
          "city": "Johnston",
          "state": "Minnesota",
          "country": "USA",
          "zip": "15219",
          "email": "john.smith@example.org",
          "phone": "+15943590263"
        }
      }
    ],
    "leases": [
      {/* ... */}
    ],
    "units": [
      {/* ... */}
    ]
  }
}
```

Search for auctions by facility or auction ID

### Required Properties

Exactly one of the following must be provided. Sending neither, or both, is rejected with a `403`.

* `facilityId` - limits results to auctions in a particular facility
* `auctionId` - limits results to a specific auction

Supported expansions:
* `winningBidders` - includes information about the winning bidders for each auctioned lease
* `leases` - includes information about the leases being auctioned
* `units` - includes information about the units being auctioned

### Response Parameters
* `auctionId` - the ID of the auction
* `auctionTime` - the date and time of the auction
* `advertisementDeadline` - the deadline for publishing ad for the auction
* `leaseConfigurationId` - the ID of the lease configuration associated with the auction
* `auctionedLeases` - an array of leases which are being auctioned
  * `leaseId` - the ID of the lease
  * `lienStartDate` - the date the lien started; `null` for a lien imported from another system
  * `status` - the status of the auction, which can be one of the following:
    - `LISTED` - the lease is listed for auction
    - `NO_BIDS` - the lease did not receive any bids
    - `SOLD` - the lease was sold
    - `PAYMENT_RECEIVED` - the winning bidder has successfully paid
    - `COMPLETE` - the auction is complete
    - `CANCELLED` - the auction process was cancelled
  * `winningBidderId` - the ID of the winning bidder (which is a ID of a `customer` entity)
  * `bidAmount` - the amount of the winning bid
  * `remainingBid` - the part of the winning bid the facility collects when an online auction platform kept its fee.
    Omitted when the facility collects the whole bid
  * `depositAmount` - the amount of the deposit charged to the winning bidder
  * `lienEndDate` - the date the lien was cancelled, in the facility's time zone. Set only when `status` is `CANCELLED`
  * `cancellationReason` - why the lien was cancelled. Set only when `status` is `CANCELLED`, and omitted when
    unknown:
    - `MANUAL` - a user cancelled the lien, or an API key cancelled it with `POST /v1/auctions/cancel-lien`
    - `LEASE_PAID` - the lease's balance was cleared by a payment, waiver, credit or other balance adjustment
    - `RESCHEDULED` - the lease was moved to another auction
  * `cancellationReasonNote` - the note entered when the lien was cancelled, or the reason given for moving the lease
    to another auction. Omitted when there is none
  * `cancelledBy` - the ID of the user or API key that cancelled the lien. Set only when `cancellationReason` is
    `MANUAL` or `RESCHEDULED`

### Auction Create

`POST /v1/auctions/create`

> Request Body — auctions/create

```json-doc
{
  "facilityId": "fac_C7bSZyPT6fp",
  "auctionTime": "2024-03-01T12:00:00",
  "leaseConfigurationId": "leaseconfig_4a2da7d271a"
}
```

> Response Body — auctions/create

```json-doc
{
  "status": 200,
  "data": {
    "auctionId": "auction_V4w64pjUwVK"
  }
}
```

Creates a new auction for a facility

### Required Properties
* `facilityId` - the ID of the facility to create the auction for
* `auctionTime` - the date and time of the auction
* `leaseConfigurationId` - the ID of the lease configuration to use for the auction

### Start lien process

`POST /v1/auctions/start-lien`

> Request Body — auctions/start-lien

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "auctionId": "auction_V4w64pjUwVK",
  "sendEmailAndSms": true | false,
  "sendToAlternativeContacts": true | false
}
```

Starts the lien process for a lease, which may include sending lien notices to the tenant and alternative contacts

### Required Properties
* `leaseId` - the ID of the lease to start the lien process for
* `auctionId` - the ID of the auction to include the lease in

### Optional Properties
* `sendEmailAndSms` - a boolean indicating if email and SMS notices should be sent, defaults to `false`
* `sendToAlternativeContacts` - a boolean indicating if alternative contacts should be notified, defaults to `false`

### Cancel lien process

`POST /v1/auctions/cancel-lien`

> Request Body — auctions/cancel-lien

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "note": "Active duty"
}
```

Cancels the lien process for a lease which is in lien process but has not yet been settled and/or paid for

### Optional Properties
* `note` - the note shown with the cancelled lien, at most 1024 characters. Returned as `cancellationReasonNote` by
  [Auctions Search](#auctions-search)

### Settle auction

`POST /v1/auctions/settle`

> Request Body — auctions/settle (sold to an existing customer)

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "outcome": "SOLD",
  "bidAmount": 40000,
  "winningBidderId": "cust_BqaN6zApXCH",
  "remainingBid": 36000,
  "taxExempt": false,
  "deposit": {
    "collect": true
  }
}
```

> Request Body — auctions/settle (sold to a new customer)

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "outcome": "SOLD",
  "bidAmount": 40000,
  "winningBidder": {
    "name": "John Smith",
    "contact": {
      "address": "2055 Earnest Mountain",
      "address2": "Apt. 805",
      "city": "Johnston",
      "state": "Minnesota",
      "country": "USA",
      "zip": "15219",
      "email": "john.smith@example.org",
      "phone": "+15943590263"
    }
  }
}
```

> Request Body — auctions/settle (unsold)

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "outcome": "UNSOLD"
}
```

> Response Body — auctions/settle

```json-doc
{
  "status": 200,
  "data": {
    "auctionedLease": {
      "leaseId": "lease_V4w64pjUwVK",
      "unitId": "unit_GfNkzV4itfk",
      "lienStartDate": "2024-03-01",
      "status": "SOLD",
      "winningBidderId": "cust_BqaN6zApXCH",
      "bidAmount": 40000,
      "remainingBid": 36000,
      "depositAmount": 7500
    },
    "bid": {
      "subtotal": 36000,
      "tax": 2200
    },
    "deposit": {
      "subtotal": 7500,
      "tax": 0
    },
    "subtotal": 43500,
    "balance": 45700
  }
}
```

Records the outcome of the auction for a lease. `UNSOLD` records that the unit received no bids and moves the
auctioned lease to `NO_BIDS`. `SOLD` records the winning bidder and bid, moves the auctioned lease to `SOLD`, and
charges the winning bidder the bid, its sales tax unless `taxExempt` is `true`, and the cleaning deposit. The deposit
amount is the auction deposit set on the auction's lease configuration. When that amount is zero, no deposit is
charged. The response carries the `balance` the bidder owes.

Settling does not record a payment. The balance is collected in Cubby, which moves the auctioned lease to
`PAYMENT_RECEIVED`. When the balance is zero, the auctioned lease moves to `PAYMENT_RECEIVED` straight away.

The auction must have taken place. A request made before the day of the auction is rejected with a `400`, as is one
for a lease that is not in the lien process, whose lien process was cancelled, or whose auction was already settled.

### Required Properties

* `leaseId` - the ID of the auctioned lease
* `outcome` - `SOLD` or `UNSOLD`

For `SOLD`:

* `bidAmount` - the winning bid, in cents. Must be greater than zero
* the winning bidder, as exactly one of the following. Sending neither, or both, is rejected with a `400`.
  * `winningBidderId` - the ID of an existing customer of the organization, as returned in `winningBidderId` by
    [Auctions Search](#auctions-search)
  * `winningBidder` - a new customer to create, with a `name` and an optional `contact` object in the shape of the
    customer `contact` returned by [Customers Search](#customers-search)

For `UNSOLD`, none of `bidAmount`, `winningBidderId`, `winningBidder` or the properties below may be supplied.

### Optional Properties

* `remainingBid` - for a unit sold on an online auction platform that kept its fee: the part of the bid the facility
  collects, in cents. Must be greater than zero and less than `bidAmount`
* `taxExempt` - a boolean indicating whether the bidder is exempt from sales tax on the bid, defaults to `false`
* `deposit` - the cleaning deposit terms
  * `collect` - a boolean indicating whether the cleaning deposit should be charged to the bidder, defaults to `true`

### Response Parameters

* `auctionedLease` - the auctioned lease, in the shape returned by [Auctions Search](#auctions-search)
* `bid` - for `SOLD`, the charge for the bid. Omitted for `UNSOLD`
  * `subtotal` - the bid, or `remainingBid` when set, before tax, in cents
  * `tax` - the sales tax on the bid, in cents: every state and local tax that applies, added together. Tax is
    computed on the full `bidAmount`, also when `remainingBid` is set
* `deposit` - for `SOLD`, the charge for the cleaning deposit, in the same shape as `bid`. Both amounts are `0` when
  no deposit was charged. Omitted for `UNSOLD`
* `subtotal` - for `SOLD`, `bid.subtotal` plus `deposit.subtotal`, in cents. Omitted for `UNSOLD`
* `balance` - for `SOLD`, the total the bidder owes, in cents: `subtotal` plus `bid.tax` and `deposit.tax`. Omitted
  for `UNSOLD`

### Complete auction

`POST /v1/auctions/complete`

> Request Body — auctions/complete

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "depositAction": "REFUND" | "RETAIN"
}
```

> Response Body — auctions/complete

```json-doc
{
  "status": 200,
  "data": {
    "auctionedLease": {
      "leaseId": "lease_V4w64pjUwVK",
      "unitId": "unit_GfNkzV4itfk",
      "lienStartDate": "2024-03-01",
      "status": "COMPLETE",
      "winningBidderId": "cust_BqaN6zApXCH",
      "bidAmount": 40000,
      "depositAmount": 7500
    },
    "depositRefund": {
      "paymentId": "payment_6c4fc9f493c",
      "createdAt": "2024-03-08T12:00:00",
      "amount": 7500,
      "customerId": "cust_BqaN6zApXCH",
      "methodType": "CHECK",
      "status": "SUCCEEDED",
      "reason": "Approved",
      "explanation": null
    }
  }
}
```

Closes a paid sale once the unit has been cleared out, and settles the cleaning deposit: `REFUND` returns it to the
winning bidder, and `RETAIN` keeps it as facility income. The auctioned lease moves from `PAYMENT_RECEIVED` to
`COMPLETE`.

The sale must be paid. An auctioned lease in `SOLD` is rejected with a `403`: record the payment in Cubby first. Any
other status except `PAYMENT_RECEIVED` is rejected with a `400`.

A refund is returned the way the deposit was paid, and the auction completes in the same call. A card or bank refund
that the payment provider does not settle at once returns `depositRefund.status` `PENDING`; it settles by itself, and
if the payment provider declines it later, the deposit stays held for the winner, not kept as facility income, until
it is refunded again from the Cubby app. A
refund the payment provider declines at once returns a `400` and leaves the auction in `PAYMENT_RECEIVED`.

While a refund of the bid or the deposit made outside this endpoint is pending, a call is rejected with a `400`,
whether it asks to refund or to retain.

### Required Properties

* `leaseId` - the ID of the auctioned lease
* `depositAction` - what to do with the cleaning deposit: `REFUND` or `RETAIN`. Required when a deposit was charged, and
  ignored otherwise

### Response Parameters

* `auctionedLease` - the auctioned lease, in the shape returned by [Auctions Search](#auctions-search)
* `depositRefund` - the refund of the cleaning deposit, in the shape returned by [Payments Search](#payments-search).
  `null` when the deposit was retained or none was charged

## Delinquency Exemptions

- [Delinquency Exemptions Search](#delinquency-exemptions-search)
- [Delinquency Exemptions Create](#delinquency-exemptions-create)
- [Delinquency Exemptions Update](#delinquency-exemptions-update)
- [Delinquency Exemptions Cancel](#delinquency-exemptions-cancel)

A delinquency exemption pauses some or all of the automated delinquency actions on a lease until an end date. It is
the same exemption staff manage from the dashboard. A lease has at most one active exemption at a time. An exemption
ends automatically after its end date. When it ends, the lease returns to the normal delinquency flow from the next
daily run.

An exemption does not undo actions that were applied before it, such as fees already charged or a lien already
started. The exception is `pauseOverlock`, which lifts an overlock or gate lockout that is already in place.

### Delinquency Exemptions Search

`POST /v1/delinquency-exemptions/search`

> Request Body — delinquency-exemptions/search

```json-doc
{
  "where": {
    // one of:
    "leaseId": "lease_V4w64pjUwVK"
    // "customerId": "cust_BqaN6zApXCH"
    // "facilityId": "fac_C7bSZyPT6fp"
  }
}
```

> Response Body — delinquency-exemptions/search

```json-doc
{
  "status": 200,
  "data": {
    "delinquencyExemptions": [
      {
        "leaseId": "lease_V4w64pjUwVK",
        "customerId": "cust_BqaN6zApXCH",
        "facilityId": "fac_C7bSZyPT6fp",
        "reason": "OTHER",
        "otherReason": "Stripe Migration",
        "endDate": "2026-10-31",
        "pauseDelinquencyFees": true,
        "pauseOverlock": true,
        "pauseLienEligibility": true,
        "pauseCollectionsMessages": true,
        "createdBy": "user_4a2da7d271a",
        "createdAt": "2026-09-23T12:00:00.000000Z",
        "updatedAt": "2026-09-23T12:00:00.000000Z"
      },
      {/* ... */}
    ]
  }
}
```

Returns the active delinquency exemptions for a lease, a customer, or a facility. Only active exemptions are
returned. An exemption that has ended or has been removed is not returned.

### Required Properties

Exactly one of the following must be provided. Sending none, or more than one, is rejected with a `403`.

* `leaseId` - returns the active exemption of a specific lease, or an empty list if the lease has none
* `customerId` - returns the active exemptions of every lease the customer holds, in the facilities your API key
  can access
* `facilityId` - returns the active exemptions of every lease in a specific facility

### Response Properties
* `leaseId` - the ID of the exempted lease
* `customerId` - the ID of the lease's customer
* `facilityId` - the ID of the lease's facility
* `reason` - one of `BANKRUPTCY`, `DECEASED`, `MILITARY_SERVICE`, `PAYMENT_ARRANGEMENT`, or `OTHER`
* `otherReason` - the description of the reason, when `reason` is `OTHER`
* `endDate` - the last day of the exemption (YYYY-MM-DD), in the facility's timezone
* `pauseDelinquencyFees` - late fees and other automated delinquency fees are not charged
* `pauseOverlock` - the unit is not overlocked and gate access is not restricted
* `pauseLienEligibility` - the lease does not become eligible for lien
* `pauseCollectionsMessages` - automated collections messages are not sent to the customer
* `note` - the free text kept with the exemption, or `null` if it has none. Staff see it in the Cubby app
* `createdBy` - the ID of the user who created the exemption
* `createdAt` / `updatedAt` - when the exemption was created and last changed, as ISO-8601 UTC timestamps

### Delinquency Exemptions Create

`POST /v1/delinquency-exemptions/create`

> Request Body — delinquency-exemptions/create

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "reason": "OTHER",
  "otherReason": "Stripe Migration",
  "endDate": "2026-10-31",
  "pauseDelinquencyFees": true,
  "pauseOverlock": true,
  "pauseLienEligibility": true,
  "pauseCollectionsMessages": true,
  "note": "Paused for the Stripe migration"
}
```

> Response Body — delinquency-exemptions/create

```json-doc
{
  "status": 200,
  "data": {
    "delinquencyExemption": {
      "leaseId": "lease_V4w64pjUwVK",
      /* ... the same object Delinquency Exemptions Search returns ... */
    }
  }
}
```

Creates a delinquency exemption on a lease and returns it. The exemption is recorded in the lease's activity log as
created by your API key's user.

A lease can hold only one active exemption. A create for a lease that already has one is rejected with a `400` and
does not replace it. To change an exemption, use
[Delinquency Exemptions Update](#delinquency-exemptions-update), which reads back the note as well.

### Required Properties
* `leaseId` - the ID of the lease to exempt
* `reason` - one of `BANKRUPTCY`, `DECEASED`, `MILITARY_SERVICE`, `PAYMENT_ARRANGEMENT`, or `OTHER`
* `endDate` - the last day of the exemption (YYYY-MM-DD). It must be after today, in the facility's timezone
* `pauseDelinquencyFees`, `pauseOverlock`, `pauseLienEligibility`, `pauseCollectionsMessages` - booleans that
  select which automated actions to pause. See
  [Delinquency Exemptions Search](#delinquency-exemptions-search) for what each one does. At least one must be
  `true`

### Optional Properties
* `otherReason` - a description of the reason. Required when `reason` is `OTHER`
* `note` - free text kept with the exemption, shown to staff in the Cubby app

### Delinquency Exemptions Update

`POST /v1/delinquency-exemptions/update`

> Request Body — delinquency-exemptions/update

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK",
  "endDate": "2026-11-30",
  "pauseLienEligibility": false
}
```

> Response Body — delinquency-exemptions/update

```json-doc
{
  "status": 200,
  "data": {
    "delinquencyExemption": {
      "leaseId": "lease_V4w64pjUwVK",
      /* ... the same object Delinquency Exemptions Search returns ... */
    }
  }
}
```

Changes the active delinquency exemption of a lease and returns it. The change is recorded in the lease's activity
log as edited by your API key's user.

Every property except `leaseId` is optional and independent: a property you omit is left as it is, so sending a
whole exemption back unchanged is safe, and so is sending only the one field you mean to change. `otherReason` and
`note` are cleared by sending them as `null`. The remaining properties cannot be cleared, because an exemption
cannot exist without them — an explicit `null` for any of them is rejected with a `400`.

Changing `pauseOverlock` takes effect at once. Turning it on releases an overlock and a gate lockout the lease
already has; turning it off re-applies both immediately if the lease is still overdue. The other three resume from
the next daily run. Changing `endDate` to a later date extends the exemption; there is no limit on how far.

A file attached to the exemption's note from the dashboard is left untouched, and cannot be added or removed
through this API. Clearing a note that carries one is rejected with a `400`.

### Required Properties
* `leaseId` - the ID of the lease whose exemption to change. A lease with no active exemption is rejected with a
  `400`

### Optional Properties
* `reason` - one of `BANKRUPTCY`, `DECEASED`, `MILITARY_SERVICE`, `PAYMENT_ARRANGEMENT`, or `OTHER`
* `otherReason` - a description of the reason. Required when `reason` is `OTHER`, so clearing it while the reason
  is `OTHER` is rejected with a `400`
* `endDate` - the last day of the exemption (YYYY-MM-DD). It must be after today, in the facility's timezone, so an
  exemption cannot be ended by moving its date into the past — use
  [Delinquency Exemptions Cancel](#delinquency-exemptions-cancel) for that
* `pauseDelinquencyFees`, `pauseOverlock`, `pauseLienEligibility`, `pauseCollectionsMessages` - booleans that
  select which automated actions to pause. At least one must end up `true`
* `note` - free text kept with the exemption, shown to staff in the Cubby app. Setting it replaces the note's
  text, and `null`, `""` and whitespace all clear it. Only the user who wrote a note can change or clear it, so
  changing a note written by a member of staff is rejected with a `400`. Sending the note back unchanged, or
  omitting it, is always accepted, so the other properties of such an exemption can still be changed

### Delinquency Exemptions Cancel

`POST /v1/delinquency-exemptions/cancel`

> Request Body — delinquency-exemptions/cancel

```json-doc
{
  "leaseId": "lease_V4w64pjUwVK"
}
```

Cancels the active delinquency exemption of a lease before its end date, and returns the lease to the normal
delinquency flow. For example, use this when a tenant re-enrolls in AutoPay before the exemption ends.

The exemption is kept in the lease's history and recorded in its activity log as deleted by your API key's user. It
is no longer returned by [Delinquency Exemptions Search](#delinquency-exemptions-search). If the exemption paused
overlock, the lease is checked at once and is overlocked or locked out of the gate again if it is still overdue.
Other automated actions resume from the next daily run.

### Required Properties
* `leaseId` - the ID of the lease whose exemption to cancel. A lease with no active exemption is rejected with a
  `400`

## Notes

- [Notes Search](#notes-search)
- [Notes Create](#notes-create)

### Notes Search

`POST /v1/notes/search`

> Request Body — notes/search

```json-doc
{
  "where": {
    // one of:
    "leaseId": "lease_V4w64pjUwVK"
    // "customerId": "cust_BqaN6zApXCH"
    // "leadId": "lead_4a2da7d271a"
    // "unitId": "unit_GfNkzV4itfk"
    // "pricingGroupId": "pg_4a2da7d271a"
  }
}
```
> Response Body — notes/search

```json-doc
{
  "status": 200,
  "data": {
    "notes": [
      {
        "text": "Customer requested a larger unit",
        "createdAt": "2024-03-01T12:00:00.000000Z",
        "createdBy": "user_4a2da7d271a"
      }
    ]
  }
}
```

Search for notes related to leases, customers, leads, units, or pricing groups.

### Required Properties

Exactly one of the following must be provided. Sending none, or more than one, is rejected with a `403`.

* `leaseId` - limits results to notes for a specific lease
* `customerId` - limits results to notes for a specific customer
* `leadId` - limits results to notes for a specific lead
* `unitId` - limits results to notes for a specific unit
* `pricingGroupId` - limits results to notes for a specific pricing group

### Response Properties
* `text` - the text of the note
* `createdAt` - the date and time the note was created, as an ISO-8601 UTC timestamp (e.g. `2024-03-01T12:00:00.000000Z`)
* `createdBy` - the ID of the user who created the note

### Notes Create

`POST /v1/notes/create`

> Request Body — notes/create (note on a lease)

```json-doc
{
  "text": "Customer requested a larger unit",
  "leaseId": "lease_V4w64pjUwVK"
}
```

> Request Body — notes/create (note on a customer)

```json-doc
{
  "text": "Prefers to be contacted by email",
  "customerId": "cust_BqaN6zApXCH"
}
```

Creates a new note related to a lease, customer, lead, unit, or pricing group.

### Required Properties
* `text` - the text of the note
* the record to attach the note to, as exactly one of the following. Sending none, or more than one, is rejected with
  a `403`.
  * `leaseId` - the ID of a lease
  * `customerId` - the ID of a customer
  * `leadId` - the ID of a lead
  * `unitId` - the ID of a unit
  * `pricingGroupId` - the ID of a pricing group


## Tasks

- [Tasks Search](#tasks-search)
- [Tasks Create](#tasks-create)
- [Tasks Update](#tasks-update)

### Tasks Search

`POST /v1/tasks/search`

> Request Body — tasks/search

```json-doc
{
  "where": {
    // one of:
    "taskId": "task_V4w64pjUwVK",
    // "organizationId": "org_4a2da7d271a"
    // "facilityId": "fac_C7bSZyPT6fp"
    // "unitId": "unit_GfNkzV4itfk"
    // "customerId": "cust_BqaN6zApXCH"
    "status": "OPEN",
    "due": true,
    "updatedAfter": "2026-03-01T00:00:00Z",
    "updatedBefore": "2026-04-01T00:00:00Z"
  },
  "expansions": ["facility", "unit", "tenant"]
}
```

> Response Body — tasks/search

```json-doc
{
  "status": 200,
  "data": {
    "tasks": [
      {
        "id": "task_V4w64pjUwVK",
        "title": "Inspect unit for damage",
        "description": "Check for water damage after recent storm",
        "dueDate": "2026-03-01",
        "status": "OPEN",
        "facilityId": "fac_C7bSZyPT6fp",
        "customerId": "cust_BqaN6zApXCH",
        "unitId": "unit_GfNkzV4itfk",
        "createdAt": "2026-02-14T09:31:07Z",
        "updatedAt": "2026-02-20T16:04:55Z"
      },
      {/* ... */}
    ],
    "facilities": [
      {/* ... */}
    ],
    "units": [
      {/* ... */}
    ],
    "customers": [
      {/* ... */}
    ]
  }
}
```

Search for tasks by ID, facility, organization, unit, or customer, optionally narrowed by status, due date, or
when the task last changed

### Required Properties

Exactly one of the following must be provided. Sending none, or more than one, is rejected with a `403`.

* `taskId` - returns the single task with this ID
* `organizationId` - limits results to tasks in a specific organization
* `facilityId` - limits results to tasks in a specific facility
* `unitId` - limits results to tasks for a specific unit
* `customerId` - limits results to tasks for a specific customer

### Optional Properties
* `status` - filters tasks by status; one of `OPEN`, `COMPLETED`, or `ARCHIVED`
* `due` - when `true`, filters to tasks whose due date has arrived, read in each task's facility timezone — so
  tasks due today are included alongside overdue ones
* `updatedAfter` / `updatedBefore` - strict UTC timestamp bounds on `updatedAt`, intended as incremental-sync
  cursors; see [Date and Time](#date-and-time)
* `expansions` - an array of strings which can be used to include additional data in the response; supported for this
  endpoint are `facility`, `unit`, and `tenant`

### Tasks Create

`POST /v1/tasks/create`

> Request Body — tasks/create

```json-doc
{
  "facilityId": "fac_C7bSZyPT6fp",
  "title": "Inspect unit for damage",
  "description": "Check for water damage after recent storm",
  "dueDate": "2026-03-01",
  "customerId": "cust_BqaN6zApXCH",
  "assignedManagerIds": ["user_4a2da7d271a"]
}
```

> Response Body — tasks/create

```json-doc
{
  "status": 200,
  "data": {
    "taskId": "task_V4w64pjUwVK"
  }
}
```

Creates a new task at the specified facility and returns its `taskId`, for use with
[Tasks Update](#tasks-update) or the `taskId` scope on [Tasks Search](#tasks-search)

### Required Properties
* `facilityId` - the ID of the facility to create the task in
* `title` - the title of the task

### Optional Properties
* `description` - a description of the task
* `dueDate` - the due date of the task (YYYY-MM-DD). Cannot be in the past, read in the facility's own timezone
* `customerId` - the ID of the customer to associate the task with
* `unitId` - the ID of the unit to associate the task with; a task carries a customer or a unit, not both
* `assignedManagerIds` - an array of manager IDs to assign the task to, using the `managerId` values from
  [Managers Search](#managers-search). Each manager needs `Task` in their `manage` permissions for the task's
  facility, or the request is rejected with a `400` and no task is created. An ID that does not match a manager is
  skipped without an error, so the task can be created with fewer assignees than were sent; an ID without the
  `user_` prefix is rejected with a `400`. Assigned managers are notified as when a task is assigned in the
  Cubby app. Assignees cannot yet be changed through [Tasks Update](#tasks-update) or read back through
  [Tasks Search](#tasks-search)

### Tasks Update

`POST /v1/tasks/update`

> Request Body — tasks/update

```json-doc
{
  "taskId": "task_V4w64pjUwVK",
  "title": "Inspect unit for damage",
  "description": "Check for water damage after recent storm",
  "dueDate": "2026-03-01",
  "customerId": "cust_BqaN6zApXCH",
  "unitId": null,
  "status": "COMPLETED"
}
```

Updates an existing task

Every property except `taskId` is optional and independent: a property you omit is left as it is, and a property
sent as `null` is cleared. Sending a whole open task back unchanged is therefore safe. `title` and `status` cannot
be cleared — an explicit `null` for either is ignored — and `dueDate` cannot be cleared on a task that repeats.

A task stays at the facility it was created in. Its assignees, attachments, team assignments and repeat settings
are managed in the Cubby app and are preserved by this endpoint.

### Required Properties
* `taskId` - the ID of the task to update

### Optional Properties
* `title` - the title of the task
* `description` - a description of the task
* `dueDate` - the due date of the task (YYYY-MM-DD). A date you change cannot be in the past, read in the
  facility's own timezone; a date already in the past may be left as it is. A task that repeats must keep a due
  date, so clearing it on one is rejected with a `400`
* `customerId` - the ID of the customer to associate the task with. Setting it clears `unitId`
* `unitId` - the ID of the unit to associate the task with. Setting it clears `customerId`. Sending both a
  customer and a unit in one request is rejected with a `400`
* `status` - `OPEN`, `COMPLETED` or `ARCHIVED`. See [Task Status](#task-status)

### Task Status

A task is `OPEN` when it is created. Only an `OPEN` task can be completed or archived, so moving one terminal
status straight to the other is rejected with a `400`; set it back to `OPEN` first. Sending the status a task
already has is accepted and does nothing.

Only an `OPEN` task can be edited, so a request that carries any property other than `taskId` and `status` is
rejected with a `400` once a task has been completed or archived — including one that sends those properties back
unchanged. A single request may both edit a task and change its status.

Some tasks are set to repeat. Completing one of those opens its next occurrence as a new task, so a search after a
completion can return a task the client never created.

## Reports

- [General Ledger Cash Based Report](#general-ledger-cash-based-report)
- [General Ledger Accrual Based Report](#general-ledger-accrual-based-report)
- [Aged Receivables Report](#aged-receivables-report)
- [Rent Roll Report](#rent-roll-report)
- [Merchant Services Disbursements Report](#merchant-services-disbursements-report)

### General Ledger Cash Based Report

`POST /v1/reports/general-ledger/cash`

> Request Body — reports/general-ledger/cash

```json-doc
{
  "where": {
    "facilityId": "fac_C7bSZyPT6fp",
    "startDate": "2024-01-01",
    "reportRelativeDuration": "M"
  }
}
```

> Response Body — reports/general-ledger/cash

```json-doc
{
  "status": 200,
  "data": {
    "entries": [
      {
        "id": "je_F7N3jm5F1MU.be_BRGbhSRYecW",
        "journalEntryId": "je_F7N3jm5F1MU",
        "paymentTime": "2025-08-22T04:43:02.56492",
        "entryTime": "2025-08-22T04:45:45.725995",
        "amount": 10000,
        "direction": "CREDIT",
        "account": "PREPAID_RENT",
        "mappedGlAccount": "Prepaid",
        "details": {
          "customerId": "cust_FH1Hw36xoLd",
          "customerName": "John Smith",
          "leaseId": "lease_V4w64pjUwVK",
          "unitName": "A-100",
          "pricingGroupId": "pg_LnKY1qJHmc6"
        }
      },
      {
        "id": "je_F7N3jm5F1MU.be_CmkcJ6Gq16a",
        "journalEntryId": "je_F7N3jm5F1MU",
        "paymentTime": "2025-08-22T04:43:02.56492",
        "entryTime": "2025-08-22T04:45:45.715093",
        "amount": 10000,
        "direction": "DEBIT",
        "account": "DEPOSIT",
        "mappedGlAccount": "Deposit",
        "details": {
          "description": "Security Deposit",
          "customerId": "cust_FH1Hw36xoLd",
          "customerName": "John Smith",
          "leaseId": "lease_V4w64pjUwVK",
          "unitName": "A-100",
          "pricingGroupId": "pg_LnKY1qJHmc6"
        }
      },
      {
        "id": "je_F7N3jm5F1MU.be_FAK3KdKWWqw",
        "journalEntryId": "je_F7N3jm5F1MU",
        "paymentTime": "2025-08-22T04:43:02.56492",
        "entryTime": "2025-08-22T04:43:02.588516",
        "amount": 25031,
        "direction": "DEBIT",
        "account": "CREDIT_CARD_PAYMENTS",
        "mappedGlAccount": "Credit Card",
        "details": {
          "cardType": "visa",
          "cardLastFour": "1111",
          "customerId": "cust_FH1Hw36xoLd",
          "customerName": "John Smith",
          "leaseId": "lease_V4w64pjUwVK",
          "unitName": "A-100",
          "pricingGroupId": "pg_LnKY1qJHmc6"
        }
      },
      {
        "id": "je_F7N3jm5F1MU.be_LDPdoUPucz8",
        "journalEntryId": "je_F7N3jm5F1MU",
        "paymentTime": "2025-08-22T04:43:02.56492",
        "entryTime": "2025-08-22T04:42:27.975048",
        "amount": 14100,
        "direction": "CREDIT",
        "account": "RENT",
        "mappedGlAccount": "Rent",
        "details": {
          "customerId": "cust_FH1Hw36xoLd",
          "customerName": "John Smith",
          "leaseId": "lease_V4w64pjUwVK",
          "unitName": "A-100",
          "pricingGroupId": "pg_LnKY1qJHmc6"
        }
      },
      {
        "id": "je_F7N3jm5F1MU.be_VPKcAEmitNk",
        "journalEntryId": "je_F7N3jm5F1MU",
        "paymentTime": "2025-08-22T04:43:02.56492",
        "entryTime": "2025-08-22T04:42:27.975048",
        "amount": 282,
        "direction": "CREDIT",
        "account": "TAX_STATE",
        "mappedGlAccount": "State Tax",
        "details": {
          "description": "2%",
          "customerId": "cust_FH1Hw36xoLd",
          "customerName": "John Smith",
          "leaseId": "lease_V4w64pjUwVK",
          "unitName": "A-100",
          "pricingGroupId": "pg_LnKY1qJHmc6"
        }
      },
      {
        "id": "je_F7N3jm5F1MU.be_WLEM365sWGg",
        "journalEntryId": "je_F7N3jm5F1MU",
        "paymentTime": "2025-08-22T04:43:02.56492",
        "entryTime": "2025-08-22T04:42:27.975048",
        "amount": 649,
        "direction": "CREDIT",
        "account": "TAX_LOCAL",
        "mappedGlAccount": "Local Tax",
        "details": {
          "description": "4.6%",
          "customerId": "cust_FH1Hw36xoLd",
          "customerName": "John Smith",
          "leaseId": "lease_V4w64pjUwVK",
          "unitName": "A-100",
          "pricingGroupId": "pg_LnKY1qJHmc6"
        }
      },
      {
        "id": "je_F7N3jm5F1MU.be_NM4tPTmWjcK",
        "journalEntryId": "je_F7N3jm5F1MU",
        "paymentTime": "2025-08-22T04:43:02.56492",
        "entryTime": "2025-08-22T04:42:27.975048",
        "amount": 10000,
        "direction": "CREDIT",
        "account": "DEPOSIT",
        "mappedGlAccount": "Deposit",
        "details": {
          "customerId": "cust_FH1Hw36xoLd",
          "customerName": "John Smith",
          "leaseId": "lease_V4w64pjUwVK",
          "unitName": "A-100",
          "pricingGroupId": "pg_LnKY1qJHmc6"
        }
      }
    ]
  }
}
```

Generates a cash basis general ledger report for a facility over a specified time period.

### Required Properties
* `facilityId` - the ID of the facility to generate the report for
* `startDate` - the start date for the report in `YYYY-MM-DD` format
* `reportRelativeDuration` - the duration of the report relative to the start date.  Valid values are:
  * `D` - one day
  * `M` - one month

### Response Parameters

Every payment and refund in the period has one line for the money itself, such as `CREDIT_CARD_PAYMENTS`, and one line
for each charge it was applied to. These lines share the payment's `journalEntryId`.

When the report cannot match a payment to a charge, the payment still has two lines, but the second one has no `account`
and has the same `id` as the first.

Each line contains the following fields:

* `id` - the ID of the line
* `journalEntryId` - the ID of the journal entry that recorded the payment
* `paymentTime` - the date and time the payment was made
* `entryTime` - the date and time the charge on the line was recorded, which can be before the period. On the line for
  the money itself, when the payment was recorded
* `amount` - the amount of the line, in cents
* `direction` - whether the amount is a `DEBIT` or a `CREDIT`
* `account` - the account the line is posted to. One of the following:
  * Payments and refunds, by payment method:
    * `CREDIT_CARD_PAYMENTS` - card payments processed through Cubby
    * `OFFLINE_CARD_PAYMENTS` - card payments processed outside Cubby
    * `CASH_PAYMENTS` - cash
    * `ACH_PAYMENTS` - direct debit from a US bank account
    * `ACSS_PAYMENTS` - direct debit from a Canadian bank account
    * `CHECK_PAYMENTS` - checks
    * `MONEYORDER_PAYMENTS` - money orders
    * `VENMO_PAYMENTS` - Venmo
    * `PAYPAL_PAYMENTS` - PayPal
    * `ZELLE_PAYMENTS` - Zelle
    * `CASH_APP_PAYMENTS` - Cash App
    * `E_TRANSFER_PAYMENTS` - e-Transfer
    * `ONLINE_BANKING_PAYMENTS` - online banking
    * `EXTERNAL_ACCOUNT` - a lease balance refunded to the customer by check
  * Liabilities:
    * `PREPAID_RENT` - money received before the charges it covers
    * `DEPOSIT` - deposits held, such as security deposits and auction cleaning deposits
    * `TAX_STATE` - state tax on charges
    * `TAX_LOCAL` - local tax on charges
  * Income:
    * `RENT` - rent
    * `INSURANCE` - insurance, less any insurance waived
    * `FEES` - fees
    * `DAMAGE` - damage charges
    * `RETAIL_SALES` - merchandise sales
    * `MANAGER_SPECIAL_SALES` - Manager Special sales: one-off sales recorded in the Cubby app, such as abandoned goods or surplus equipment
    * `AUCTION` - winning bids from unit auctions, less the amount applied to the former tenant's balance
    * `RETAINED_DEPOSIT` - deposits kept instead of refunded
  * Reductions of income:
    * `DISCOUNTS` - discounts on charges
    * `WAIVED_RENT` - rent waived
    * `WAIVED_FEES` - fees waived
    * `WAIVED_DAMAGE` - damage charges waived
  * Expenses:
    * `EXTERNAL_AUCTION` - the fee a third-party platform kept from an auction sale
    * `EXTERNAL_MANAGER_SPECIAL` - the fee a third-party platform kept from a Manager Special sale
  * Balances imported from a previous system:
    * `OLD_SYSTEM` - the offset to imported unpaid and prepaid balances
    * `OLD_SYSTEM_DEPOSIT` - the offset to imported deposits
  * Transfers and credits:
    * `ACCOUNT_RECEIVABLE` - a balance transferred between leases
    * `GIVEN_CREDITS` - a credit applied directly to a customer's balance
* `mappedGlAccount` - the name of the GL account that the operator mapped `account` to. Without a mapping, Cubby's own name for the account
* `mappedGlAccountNumber` - the number of the GL account that the operator mapped `account` to. Omitted without a mapping
* `details` - additional details:
  * `description` - what the line is for, such as `Security Deposit`
  * `customerId` - the ID of the customer
  * `customerName` - the name of the customer
  * `leaseId` - the ID of the lease the line is booked to. Omitted when the line is not booked to a lease, such as an auction or merchandise sale entry
  * `unitName` - the name of the unit
  * `cardType` - the type of card used, only on the line for the money itself
  * `cardLastFour` - the last four digits of the card used, only on the line for the money itself
  * `checkNumber` - the number of the check, only on the line for the money itself
  * `pricingGroupId` - the ID of the unit's pricing group
  * `coverageLevelId` - for insurance charges, the ID of the coverage level
  * `feeId` - for fee charges, the ID of the fee

### General Ledger Accrual Based Report

`POST /v1/reports/general-ledger/accrual`

> Request Body — reports/general-ledger/accrual

```json-doc
{
  "where": {
    "facilityId": "fac_C7bSZyPT6fp",
    "startDate": "2024-01-01",
    "reportRelativeDuration": "M"
  }
}
```

> Response Body — reports/general-ledger/accrual

```json-doc
{
  "status": 200,
  "data": {
    "entries": [
      {
        "id": "be_NBN5vzcHBv5",
        "journalEntryId": "je_Md6kbRese5r",
        "entryTime": "2024-01-01T00:00:00",
        "facilityId": "fac_C7bSZyPT6fp",
        "facilityName": "Test Facility",
        "customerId": "cust_JZQa2bFkpvW",
        "customerName": "John Smith",
        "leaseId": "lease_GfNkzV4itfk",
        "unitId": "unit_G77Ba9sR8Cr",
        "unitName": "IPFN723",
        "account": "FEES",
        "deferred": false,
        "mappedGlAccount": "",
        "mappedGlAccountNumber": "",
        "taxExempt": false,
        "taxCategory": "FEE_NON_TAXABLE",
        "explanation": "Move-In Fee $25.0",
        "debit": 0,
        "credit": 2500
      },
      {
        "id": "be_PSwhQQa9UVC",
        "journalEntryId": "je_Md6kbRese5r",
        "entryTime": "2024-01-01T00:00:00",
        "facilityId": "fac_C7bSZyPT6fp",
        "facilityName": "Test Facility",
        "customerId": "cust_JZQa2bFkpvW",
        "customerName": "John Smith",
        "leaseId": "lease_GfNkzV4itfk",
        "unitId": "unit_G77Ba9sR8Cr",
        "unitName": "IPFN723",
        "account": "ACCOUNT_RECEIVABLE",
        "deferred": false,
        "mappedGlAccount": "",
        "mappedGlAccountNumber": "",
        "taxExempt": false,
        "taxCategory": "FEE_NON_TAXABLE",
        "explanation": "Move-In Fee $25.0",
        "debit": 2500,
        "credit": 0
      },
      {
        "id": "be_Pjn1cAekzuA",
        "journalEntryId": "je_Md6kbRese5r",
        "entryTime": "2024-01-01T00:00:00",
        "facilityId": "fac_C7bSZyPT6fp",
        "facilityName": "Test Facility",
        "customerId": "cust_JZQa2bFkpvW",
        "customerName": "John Smith",
        "leaseId": "lease_GfNkzV4itfk",
        "unitId": "unit_G77Ba9sR8Cr",
        "unitName": "IPFN723",
        "account": "DEPOSIT",
        "deferred": false,
        "mappedGlAccount": "",
        "mappedGlAccountNumber": "",
        "taxExempt": false,
        "taxCategory": "DEPOSIT",
        "explanation": "Security Deposit",
        "debit": 0,
        "credit": 20000
      },
      {
        "id": "be_Rqop5WxWs4L",
        "journalEntryId": "je_Md6kbRese5r",
        "entryTime": "2024-01-01T00:00:00",
        "facilityId": "fac_C7bSZyPT6fp",
        "facilityName": "Test Facility",
        "customerId": "cust_JZQa2bFkpvW",
        "customerName": "John Smith",
        "leaseId": "lease_GfNkzV4itfk",
        "unitId": "unit_G77Ba9sR8Cr",
        "unitName": "IPFN723",
        "account": "ACCOUNT_RECEIVABLE",
        "deferred": false,
        "mappedGlAccount": "",
        "mappedGlAccountNumber": "",
        "taxExempt": false,
        "taxCategory": "DEPOSIT",
        "explanation": "Security Deposit",
        "debit": 20000,
        "credit": 0
      },
      {
        "id": "be_FWuEeHyLSz6",
        "journalEntryId": "je_Md6kbRese5r",
        "entryTime": "2024-01-01T00:00:00",
        "facilityId": "fac_C7bSZyPT6fp",
        "facilityName": "Test Facility",
        "customerId": "cust_JZQa2bFkpvW",
        "customerName": "John Smith",
        "leaseId": "lease_GfNkzV4itfk",
        "unitId": "unit_G77Ba9sR8Cr",
        "unitName": "IPFN723",
        "accruesOn": "2024-01-01",
        "accruesThrough": "2024-01-31",
        "account": "RENT",
        "deferred": false,
        "mappedGlAccount": "",
        "mappedGlAccountNumber": "",
        "taxExempt": false,
        "taxCategory": "RENT_ENCLOSED_STORAGE",
        "explanation": "Rent",
        "debit": 0,
        "credit": 12500
      },
      {
        "id": "be_AkGodRDQcfo",
        "journalEntryId": "je_Md6kbRese5r",
        "entryTime": "2024-01-01T00:00:00",
        "facilityId": "fac_C7bSZyPT6fp",
        "facilityName": "Test Facility",
        "customerId": "cust_JZQa2bFkpvW",
        "customerName": "John Smith",
        "leaseId": "lease_GfNkzV4itfk",
        "unitId": "unit_G77Ba9sR8Cr",
        "unitName": "IPFN723",
        "accruesOn": "2024-01-01",
        "accruesThrough": "2024-01-31",
        "account": "ACCOUNT_RECEIVABLE",
        "deferred": false,
        "mappedGlAccount": "",
        "mappedGlAccountNumber": "",
        "taxExempt": false,
        "taxCategory": "RENT_ENCLOSED_STORAGE",
        "explanation": "Rent",
        "debit": 12500,
        "credit": 0
      },
      {
        "id": "be_GHQvBnczPcK",
        "journalEntryId": "je_Md6kbRese5r",
        "entryTime": "2024-01-01T00:00:00",
        "facilityId": "fac_C7bSZyPT6fp",
        "facilityName": "Test Facility",
        "customerId": "cust_JZQa2bFkpvW",
        "customerName": "John Smith",
        "leaseId": "lease_GfNkzV4itfk",
        "unitId": "unit_G77Ba9sR8Cr",
        "unitName": "IPFN723",
        "accruesOn": "2024-01-01",
        "accruesThrough": "2024-01-31",
        "account": "TAX_STATE",
        "deferred": false,
        "mappedGlAccount": "",
        "mappedGlAccountNumber": "",
        "taxExempt": false,
        "taxCategory": "RENT_ENCLOSED_STORAGE",
        "explanation": "4.5%",
        "debit": 0,
        "credit": 563
      },
      {
        "id": "be_NRD5PG38VXi",
        "journalEntryId": "je_Md6kbRese5r",
        "entryTime": "2024-01-01T00:00:00",
        "facilityId": "fac_C7bSZyPT6fp",
        "facilityName": "Test Facility",
        "customerId": "cust_JZQa2bFkpvW",
        "customerName": "John Smith",
        "leaseId": "lease_GfNkzV4itfk",
        "unitId": "unit_G77Ba9sR8Cr",
        "unitName": "IPFN723",
        "accruesOn": "2024-01-01",
        "accruesThrough": "2024-01-31",
        "account": "ACCOUNT_RECEIVABLE",
        "deferred": false,
        "mappedGlAccount": "",
        "mappedGlAccountNumber": "",
        "taxExempt": false,
        "taxCategory": "RENT_ENCLOSED_STORAGE",
        "explanation": "4.5%",
        "debit": 563,
        "credit": 0
      },
      {
        "id": "be_BZyw4u5k3Qi",
        "journalEntryId": "je_Md6kbRese5r",
        "entryTime": "2024-01-01T00:00:00",
        "facilityId": "fac_C7bSZyPT6fp",
        "facilityName": "Test Facility",
        "customerId": "cust_JZQa2bFkpvW",
        "customerName": "John Smith",
        "leaseId": "lease_GfNkzV4itfk",
        "unitId": "unit_G77Ba9sR8Cr",
        "unitName": "IPFN723",
        "accruesOn": "2024-01-01",
        "accruesThrough": "2024-01-31",
        "account": "TAX_LOCAL",
        "deferred": false,
        "mappedGlAccount": "",
        "mappedGlAccountNumber": "",
        "taxExempt": false,
        "taxCategory": "RENT_ENCLOSED_STORAGE",
        "explanation": "0.5%",
        "debit": 0,
        "credit": 63
      },
      {
        "id": "be_KF1TCs8NTPz",
        "journalEntryId": "je_Md6kbRese5r",
        "entryTime": "2024-01-01T00:00:00",
        "facilityId": "fac_C7bSZyPT6fp",
        "facilityName": "Test Facility",
        "customerId": "cust_JZQa2bFkpvW",
        "customerName": "John Smith",
        "leaseId": "lease_GfNkzV4itfk",
        "unitId": "unit_G77Ba9sR8Cr",
        "unitName": "IPFN723",
        "accruesOn": "2024-01-01",
        "accruesThrough": "2024-01-31",
        "account": "ACCOUNT_RECEIVABLE",
        "deferred": false,
        "mappedGlAccount": "",
        "mappedGlAccountNumber": "",
        "taxExempt": false,
        "taxCategory": "RENT_ENCLOSED_STORAGE",
        "explanation": "0.5%",
        "debit": 63,
        "credit": 0
      }
    ]
  }
}
```

Generates an accrual basis general ledger report for a facility over a specified time period.

### Required Properties

* `facilityId` - the ID of the facility to generate the report for
* `startDate` - the start date for the report in `YYYY-MM-DD` format
* `reportRelativeDuration` - the duration of the report relative to the start date.  Valid values are:
  * `D` - one day
  * `M` - one month

### Optional Properties

* `useDailyAccrualAllocation` - when `true`, rent, insurance and other charges that cover a service period are recognized evenly across each day of that period. The report recognizes the days up to the end of the report window, and returns the part for the days after it on a separate line with `deferred` set to `true`. The daily amounts of a charge add up exactly to the charge. This matches the "Use daily accrual allocation" option of the Accrual General Ledger report in the Cubby app. Defaults to `false`, which recognizes the whole charge on the first day of its service period.

### Response Parameters

The response contains an array of journal entry lines. Lines with the same `journalEntryId` belong to one journal entry.
Each line contains the following fields:

* `id` - the ID of the line. A deferred line shares it with the line that recognizes the rest of the charge
* `journalEntryId` - the ID of the journal entry
* `entryTime` - the date and time the journal entry was created
* `facilityId` - the ID of the facility
* `facilityName` - the name of the facility
* `customerId` - the ID of the customer
* `customerName` - the name of the customer
* `leaseId` - the ID of the lease the line is booked to. Omitted when the line is not booked to a lease, such as an auction or merchandise sale entry, or the payment method account side of a payment
* `unitId` - the ID of the unit
* `unitName` - the name of the unit
* `accruesOn` - the first day of the period the charge covers. Omitted when the charge covers no period, and on lines that reverse revenue deferred in an earlier period
* `accruesThrough` - the last day of the period the charge covers. Omitted in the same cases as `accruesOn`
* `account` - the account the line is posted to. One of the following:
  * Receivables:
    * `ACCOUNT_RECEIVABLE` - what customers owe
  * Payments and refunds, by payment method:
    * `CREDIT_CARD_PAYMENTS` - card payments processed through Cubby
    * `OFFLINE_CARD_PAYMENTS` - card payments processed outside Cubby
    * `CASH_PAYMENTS` - cash
    * `ACH_PAYMENTS` - direct debit from a US bank account
    * `ACSS_PAYMENTS` - direct debit from a Canadian bank account
    * `CHECK_PAYMENTS` - checks
    * `MONEYORDER_PAYMENTS` - money orders
    * `VENMO_PAYMENTS` - Venmo
    * `PAYPAL_PAYMENTS` - PayPal
    * `ZELLE_PAYMENTS` - Zelle
    * `CASH_APP_PAYMENTS` - Cash App
    * `E_TRANSFER_PAYMENTS` - e-Transfer
    * `ONLINE_BANKING_PAYMENTS` - online banking
    * `EXTERNAL_ACCOUNT` - a lease balance refunded to the customer by check
  * Liabilities:
    * `PREPAID_RENT` - money received before the charges it covers
    * `DEPOSIT` - deposits held, such as security deposits and auction cleaning deposits
    * `TAX_STATE` - state tax on charges
    * `TAX_LOCAL` - local tax on charges
  * Income:
    * `RENT` - rent
    * `INSURANCE` - insurance, less any insurance waived
    * `FEES` - fees
    * `DAMAGE` - damage charges
    * `RETAIL_SALES` - merchandise sales
    * `MANAGER_SPECIAL_SALES` - Manager Special sales: one-off sales recorded in the Cubby app, such as abandoned goods or surplus equipment
    * `AUCTION` - winning bids from unit auctions, less the amount applied to the former tenant's balance
    * `RETAINED_DEPOSIT` - deposits kept instead of refunded
  * Reductions of income:
    * `DISCOUNTS` - discounts on charges
    * `WAIVED_RENT` - rent waived
    * `WAIVED_FEES` - fees waived
    * `WAIVED_DAMAGE` - damage charges waived
  * Expenses:
    * `BAD_DEBT` - unpaid balances written off
    * `EXTERNAL_AUCTION` - the fee a third-party platform kept from an auction sale
    * `EXTERNAL_MANAGER_SPECIAL` - the fee a third-party platform kept from a Manager Special sale
  * Balances imported from a previous system:
    * `OLD_SYSTEM` - the offset to imported unpaid and prepaid balances
    * `OLD_SYSTEM_DEPOSIT` - the offset to imported deposits
  * Customer credits:
    * `GIVEN_CREDITS` - credits issued to customers, or applied directly to their balance
    * `CREDITS` - credits not used yet
    * `USED_CREDITS` - credits applied to charges. The same amount is also in the waived account for the charge, or in `INSURANCE` for insurance, so count it only once
* `deferred` - `true` when the line is the deferred part of `account`: revenue billed in or before the report window for days after it. When revenue deferred in an earlier period is recognized in the report window, the deferred line reverses it with the opposite `debit` or `credit`
* `mappedGlAccount` - the name of the GL account that the operator mapped `account` to. Empty without a mapping
* `mappedGlAccountNumber` - the number of the GL account that the operator mapped `account` to. Empty without a mapping
* `taxExempt` - `true` when the customer was marked as tax exempt for this charge
* `taxCategory` - the tax category of the charge. One of the following:
  * `RENT_ENCLOSED_STORAGE` - Rent for enclosed storage
  * `RENT_PARKING_SPACE` - Rent for parking space
  * `RENT_MOBILE_STORAGE` - Rent for mobile storage
  * `RENT_RESIDENTIAL` - Rent for residential unit
  * `INSURANCE` - Insurance
  * `FEE_TAXABLE` - Taxable fee
  * `FEE_NON_TAXABLE` - Non-taxable fee
  * `RETAIL_GENERAL` - General retail
  * `RETAIL_FOOD` - Food retail
  * `RETAIL_NON_TAXABLE` - Non-taxable retail
  * `DAMAGE` - Damage
  * `DEPOSIT` - Deposit
  * `AUCTION` - Auction
  * `EXTERNAL_AUCTION` - the fee a third-party platform kept from an auction sale
  * `EXTERNAL_MANAGER_SPECIAL` - the fee a third-party platform kept from a Manager Special sale
* `explanation` - what the line is for, such as `Move-In Fee $25.0`
* `debit` - the amount debited, in cents. `0` on a credit line
* `credit` - the amount credited, in cents. `0` on a debit line

### Aged Receivables Report

`POST /v1/reports/aged-receivables`

`throughDate` is optional and defaults to the facility's current date. When provided, aging buckets are computed as of the end of that date.

> Request Body — reports/aged-receivables

```json-doc
{
  "where": {
    "facilityIds": [
      "fac_C7bSZyPT6fp"
    ],
    "throughDate": "2024-08-31"
  },
  "expansions": [
    "charges"
  ]
}
```

> Response Body — reports/aged-receivables

```json-doc
{
  "status": 200,
  "data": {
    "entries": [
      {
        "facilityId": "fac_Qi19JvKQBgu",
        "facilityName": "Test Facility",
        "leaseId": "lease_XQ1zDzcYdfs",
        "unitId": "unit_GHrAvzbKK7K",
        "unitName": "SZEF563",
        "pricingGroupId": "pg_HtikzP9RB3Y",
        "pricingGroupName": "5x5 with AC",
        "customerId": "cust_P4Cecw1xuQE",
        "customerName": "John Smith",
        "totalAmount": 48752,
        "ranges": [
          {
            "range": "RANGE_0_30",
            "amount": 13126
          },
          {
            "range": "RANGE_30_60",
            "amount": 35626
          },
          {
            "range": "RANGE_60_90",
            "amount": 0
          },
          {
            "range": "RANGE_90_120",
            "amount": 0
          },
          {
            "range": "RANGE_120_PLUS",
            "amount": 0
          },
          {
            "range": "RANGE_UNKNOWN",
            "amount": 0
          }
        ],
        "charges": [
          {
            "id": "be_8kQm2XvTn4R",
            "journalEntryId": "je_Vd3pLs9QwYz",
            "entryTime": "2024-07-15T00:00:00",
            "accruesOn": "2024-07-15",
            "accruesThrough": "2024-08-14",
            "account": "RENT",
            "taxCategory": "RENT_ENCLOSED_STORAGE",
            "amount": 35000,
            "outstandingAmount": 32500,
            "range": "RANGE_30_60"
          },
          {
            "id": "be_Rt6nHc2KpWx",
            "journalEntryId": "je_Vd3pLs9QwYz",
            "entryTime": "2024-07-15T00:00:00",
            "accruesOn": "2024-07-15",
            "accruesThrough": "2024-08-14",
            "account": "TAX_STATE",
            "taxCategory": "RENT_ENCLOSED_STORAGE",
            "amount": 3126,
            "outstandingAmount": 3126,
            "range": "RANGE_30_60"
          },
          {
            "id": "be_Mw4tYb7NcQs",
            "journalEntryId": "je_Hp8xKr2VjLd",
            "entryTime": "2024-08-15T00:00:00",
            "accruesOn": "2024-08-15",
            "accruesThrough": "2024-09-14",
            "account": "RENT",
            "taxCategory": "RENT_ENCLOSED_STORAGE",
            "amount": 12000,
            "outstandingAmount": 12000,
            "range": "RANGE_0_30"
          },
          {
            "id": "be_Zs5qPf3GhTk",
            "journalEntryId": "je_Hp8xKr2VjLd",
            "entryTime": "2024-08-15T00:00:00",
            "accruesOn": "2024-08-15",
            "accruesThrough": "2024-09-14",
            "account": "TAX_STATE",
            "taxCategory": "RENT_ENCLOSED_STORAGE",
            "amount": 1126,
            "outstandingAmount": 1126,
            "range": "RANGE_0_30"
          }
        ]
      }
    ]
  }
}
```

Generates an aged receivables report for one or more facilities.

### Required Properties
* `facilityIds` - an array of facility IDs to generate the report for

### Optional Properties
* `throughDate` - the date to compute the aging buckets as of; defaults to the facility's current date
* `expansions` - an array of strings which can be used to include additional data in the response; the only supported
  value for this endpoint is `charges`

### Response Parameters

The response contains an array of aged receivable entries, one for each lease with an outstanding balance, each of which contains the following fields:

* `facilityId` - the ID of the facility
* `facilityName` - the name of the facility
* `leaseId` - the ID of the lease
* `unitId` - the ID of the unit
* `unitName` - the name of the unit
* `pricingGroupId` - the ID of the pricing group
* `pricingGroupName` - the name of the pricing group
* `customerId` - the ID of the customer
* `customerName` - the name of the customer
* `totalAmount` - the total outstanding balance for the lease in cents
* `ranges` - an array of objects representing the aged receivable ranges, each of which
  * `range` - the range of days past due, which can be one of the following:
    - `RANGE_0_30` - 0 to 30 days past due
    - `RANGE_30_60` - 30 to 60 days past due
    - `RANGE_60_90` - 60 to 90 days past due
    - `RANGE_90_120` - 90 to 120 days past due
    - `RANGE_120_PLUS` - more than 120 days past due
    - `RANGE_UNKNOWN` - unknown days past due
  * `amount` - the amount outstanding in that range in cents
* `charges` - returned only when the `charges` expansion is requested; an array of the unpaid charges that make up the
  lease's balance, ordered by `entryTime`. The `outstandingAmount` of all charges adds up to `totalAmount`, and that of
  the charges in a range adds up to that range's `amount`. Each charge contains:
  * `id` - the ID of the charge
  * `journalEntryId` - the ID of the journal entry the charge was posted in
  * `entryTime` - when the charge was posted; its age is counted from this date
  * `accruesOn` - the first day of the period the charge covers
  * `accruesThrough` - the last day of the period the charge covers
  * `account` - the type of charge, which includes:
    * charges: `RENT`, `FEES`, `INSURANCE`, `DAMAGE`, `DEPOSIT`, `RETAIL_SALES`, `TAX_STATE`, `TAX_LOCAL`
    * credits against charges: `DISCOUNTS`, `WAIVED_RENT`, `WAIVED_FEES`
    * balances imported from a previous system: `OLD_SYSTEM`, `OLD_SYSTEM_DEPOSIT`
    * balances transferred from another lease: `ACCOUNT_RECEIVABLE`
  * `taxCategory` - the tax category of the charge; same values as `taxCategory` in the
    [General Ledger Accrual Based Report](#general-ledger-accrual-based-report)
  * `feeId` - for fee charges, the ID of the fee
  * `coverageLevelId` - for insurance charges, the ID of the coverage level
  * `amount` - the original amount of the charge in cents; negative for a credit on the ledger, such as a discount
  * `outstandingAmount` - the part of the charge not yet covered by payments, in cents; negative for a credit that has
    not yet been applied, which reduces the lease's balance
  * `range` - the aging range the charge falls in, one of the `range` values above

When a lease's ledger cannot be broken down into individual charges, its balance is returned as a single charge with
only `outstandingAmount` and `range` (`RANGE_UNKNOWN`) set.


### Rent Roll Report

`POST /v1/reports/rent-roll`

> Request Body — reports/rent-roll

```json-doc
{
  "where": {
    "facilityIds": [
      "fac_C7bSZyPT6fp"
    ],
    "throughDate": "2024-08-31"
  }
}
```

> Response Body — reports/rent-roll

```json-doc
{
  "status": 200,
  "data": {
    "entries": [
      {
        "facilityId": "fac_Qi19JvKQBgu",
        "facilityName": "Test Facility",
        "status": "RENTED",
        "unitId": "unit_GHrAvzbKK7K",
        "unitName": "SZEF563",
        "pricingGroupId": "pg_HtikzP9RB3Y",
        "pricingGroupName": "5x5 with AC",
        "width": 5.0,
        "depth": 5.0,
        "height": 8.0,
        "standardRate": 5000,
        "targetRate": 5500,
        "customerId": "cust_P4Cecw1xuQE",
        "customerName": "John Smith",
        "companyName": "Acme Corp",
        "contact": {
          "address": "2055 Earnest Mountain",
          "address2": "Apt. 805",
          "city": "Johnston",
          "state": "Minnesota",
          "country": "USA",
          "zip": "15219",
          "email": "john.smith@example.org"
        },
        "totalDue": 7500,
        "deposit": 5000,
        "prepaid": 2000,
        "credit": 0,
        "monthlyRentalAmount": 6000,
        "effectiveRate": 5500,
        "rentVarianceAmount": -1000,
        "lastRentChangeDate": "2024-03-01",
        "rentChangeScheduledDate": "2024-09-01",
        "rentChangeNewRentAmount": 6500,
        "billingCycle": "MONTHLY",
        "moveInDate": "2024-01-15",
        "paidOnDate": "2024-07-15",
        "paidThroughDate": "2024-08-14",
        "billingDayOfMonth": 15,
        "taxExempt": false,
        "paid": true,
        "autoPayEnabled": true,
        "autoPayPaymentMethodId": "pm_1GqIC8HYgolSBA35XqL5a2M",
        "overlockNeeded": false,
        "overlockApplied": false
      }
    ]
  }
}
```

Generates a rent roll report for one or more facilities.

### Required Properties
* `facilityIds` - an array of facility IDs to generate the report for
* `throughDate` - the date through which to calculate rent due in `YYYY-MM-DD` format

### Response Parameters

The response contains an array of rent roll entries, one for each unit, each of which contains the following fields:

* `facilityId` - the ID of the facility
* `facilityName` - the name of the facility
* `status` - the status of the unit, which can be one of the following:
    - `RENTED` - the unit is currently rented
    - `SCHEDULED_MOVE_IN` - the unit has a scheduled move-in
    - `VACANT` - the unit is vacant
    - `UNAVAILABLE` - the unit is unavailable for rent
* `unitId` - the ID of the unit
* `unitName` - the name of the unit
* `pricingGroupId` - the ID of the pricing group
* `pricingGroupName` - the name of the pricing group
* `width` - the width of the unit in feet
* `depth` - the depth of the unit in feet
* `height` - the height of the unit in feet
* `standardRate` - the standard rental rate for the unit in cents, per one billing cycle of the facility
* `targetRate` - the target rate of the unit's pricing group in cents, per one billing cycle of the facility like
  `standardRate`. Omitted when the operator has set no target rate; use `standardRate` then
* `customerId` - the ID of the customer renting the unit
* `customerName` - the name of the customer renting the unit
* `companyName` - the company name of the customer renting the unit
* `contact` - the contact information for the customer renting the unit
* `totalDue` - the total amount due for the unit in cents
* `deposit` - the deposit amount for the unit in cents
* `prepaid` - the prepaid amount for the unit in cents
* `credit` - the credit balance available on the unit's lease in cents
* `monthlyRentalAmount` - the rent for the unit's lease in cents, per the lease's `billingCycle`. Unlike
  `monthlyRentalAmount` on [Leases Search](#leases-search), which is per facility cycle, it is already converted to the
  lease's cycle; the two differ only for a lease on a different cycle than its facility
* `effectiveRate` - the effective rate for the unit in cents: the net rent (rent less discounts and waived rent) charged for the current billing period
* `rentVarianceAmount` - the variance in rent for the unit in cents
* `lastRentChangeDate` - the date of the tenant's last completed rent change, or omitted if the rent has never changed
* `rentChangeScheduledDate` - the date the rent change is scheduled to take effect
* `rentChangeNewRentAmount` - the new rent amount after the change in cents, per the lease's `billingCycle`
* `billingCycle` - the billing cycle of the unit's lease, which can be one of the following:
    - `WEEKLY` - billed weekly
    - `BI_WEEKLY` - billed every two weeks
    - `DAYS_28` - billed every 28 days
    - `MONTHLY` - billed monthly
    - `QUARTERLY` - billed every three months
    - `BI_ANNUAL` - billed every six months
    - `ANNUAL` - billed yearly
* `moveInDate` - the move-in date for the unit
* `paidOnDate` - the date the unit was last paid on
* `paidThroughDate` - the date through which the unit is paid
* `billingDayOfMonth` - the day of the month the unit is billed on
* `taxExempt` - a boolean indicating if the unit is tax exempt
* `paid` - a boolean indicating if the unit is paid
* `autoPayEnabled` - a boolean indicating if auto-pay is enabled for the unit
* `overlockNeeded` - a boolean indicating if an overlock is needed for the unit
* `overlockApplied` - a boolean indicating if an overlock has been applied to the unit

Not applicable fields might be omitted or set to `null`.

### Merchant Services Disbursements Report

`POST /v1/reports/merchant-services-disbursements`

> Request Body — reports/merchant-services-disbursements

```json-doc
{
  "where": {
    "facilityIds": [
      "fac_C7bSZyPT6fp"
    ],
    "startDate": "2024-08-01",
    "reportRelativeDuration": "M"
  }
}
```

> Response Body — reports/merchant-services-disbursements

```json-doc
{
  "status": 200,
  "data": {
    "batches": [
      {
        "facilityId": "fac_C7bSZyPT6fp",
        "facilityName": "Test Facility",
        "paymentProvider": "STRIPE",
        "merchantId": "acct_1234567890",
        "batchDate": "2024-08-15",
        "batchNumber": "po_1ABC2DEF3GHI",
        "batchStatus": "paid",
        "methodType": "card",
        "amount": 1250
      }
    ],
    "transactions": [
      {
        "facilityId": "fac_C7bSZyPT6fp",
        "facilityName": "Test Facility",
        "paymentProvider": "STRIPE",
        "batchNumber": "po_1ABC2DEF3GHI",
        "batchDate": "2024-08-15",
        "paymentId": "payment_Ab3xK9mR2wq",
        "transactionId": "pi_3OxAbCdEfGhIjKlM",
        "date": "2024-08-14",
        "amount": 1250,
        "status": "APPROVED",
        "type": "SALE",
        "customerId": "cust_7dF2kL9pQx",
        "customerName": "John Smith",
        "methodType": "CREDIT_CARD",
        "cardBrand": "VISA",
        "lastFour": "1234"
      }
    ]
  }
}
```

Generates a merchant services disbursements report for one or more facilities over a specified time period. The report includes batch-level settlement summaries and individual transaction details from configured payment providers (Stripe, Payabli).

### Required Properties
* `facilityIds` - an array of facility IDs to generate the report for
* `startDate` - the start date for the report in `YYYY-MM-DD` format
* `reportRelativeDuration` - the duration of the report relative to the start date.  Valid values are:
  * `D` - one day
  * `M` - one month

### Response Parameters

The response contains two arrays: `batches` and `transactions`. Fields that are not applicable are omitted from the response.

#### Batches

Each batch entry represents a settlement batch from a payment provider:

* `facilityId` - the ID of the facility
* `facilityName` - the name of the facility
* `paymentProvider` - the payment provider: `STRIPE` or `PAYABLI`
* `merchantId` - the merchant account ID with the payment provider
* `batchDate` - the date of the batch in `YYYY-MM-DD` format
* `batchNumber` - the batch or payout identifier
* `batchStatus` - the status of the batch. Values depend on the payment provider:
  * **Stripe**: `paid`, `pending`, `in_transit`, `canceled`, `failed`
  * **Payabli**: `OPEN`, `CLOSED`, `TRANSFERRED`, `FUNDED`, `RESOLVED`, `HELD`
* `methodType` - the payment method type for the batch. Values depend on the payment provider:
  * **Stripe**: `card`, `fpx`, `bank_account`
  * **Payabli**: `card`, `ach`, `wallet`, `combine`
* `amount` - the total batch amount in cents

#### Transactions

Each transaction entry represents an individual payment within a batch:

* `facilityId` - the ID of the facility
* `facilityName` - the name of the facility
* `paymentProvider` - the payment provider: `STRIPE` or `PAYABLI`
* `batchNumber` - the batch or payout identifier this transaction belongs to
* `batchDate` - the date of the parent batch in `YYYY-MM-DD` format
* `paymentId` - the Cubby payment identifier. This is the same identifier that [Checkout](#checkout) returns as `paymentTransactionId` and that [Make Payment](#make-payment) and [Payments Search](#payments-search) return as `paymentId`. Absent on some rows — see [Rows without Cubby payment details](#rows-without-cubby-payment-details) below
* `transactionId` - the payment provider's transaction identifier
* `date` - the date of the transaction in `YYYY-MM-DD` format
* `amount` - the transaction amount in cents
* `payabliStatus` - *(Payabli only)* the transaction status as reported by Payabli: `AUTHORIZED`, `APPROVED`, `DECLINED_BY_PROCESSOR`, `DECLINED_BY_TECHNICAL_ERROR`, `VOIDED`, `FAILED`, `INITIATED`
* `status` - the transaction status in Cubby: `NEW`, `INITIATED`, `PENDING`, `APPROVED`, `DECLINED`, `ERROR`, `FAILED`, `VOIDED`, `CANCELING`, `VOIDING`, `APPROVING`, `AWAITING_CAPTURE`
* `type` - the type of transaction: `SALE`, `REFUND`, `FAILURE`
* `customerId` - the ID of the customer associated with the transaction
* `customerName` - the name of the customer associated with the transaction
* `methodType` - the payment method used: `CREDIT_CARD`, `ACH`, `ACSS`, etc. Every row is a gateway transaction, so the methods a facility takes outside a gateway do not appear here
* `cardBrand` - the card brand, if applicable: `VISA`, `MASTERCARD`, `AMERICAN_EXPRESS`, `DISCOVER`, `JCB`, `UNIONPAY`, etc.
* `lastFour` - the last four digits of the card or account number, if applicable

#### Rows without Cubby payment details

Rows come from Stripe and Payabli; Cubby's own details are attached by matching the provider's
`transactionId` against the payment Cubby recorded for it. When there is no match, the Cubby-sourced fields
drop as a group — `paymentId`, `status`, `customerId`, `methodType`, `cardBrand`, `lastFour` — and the
provider-sourced fields are unaffected. Unaffected is not the same as present: each still follows its own
rule, and `payabliStatus` only appears on Payabli rows. A matched row can also omit `customerId`, when the
payment is not linked to a customer.

This is expected rather than a lookup failure. It applies to:

* **refunds, disputes, and ACH returns** — Cubby records these as children of the original payment and only
  originals are matched, so a `REFUND` or `FAILURE` row never carries a `paymentId`. The original `SALE` row
  does, but only if it settled inside the period you requested.
* **transactions with no matching Cubby payment** — a charge taken on the same merchant account outside
  Cubby, for example.

Payments taken outside a gateway — cash, check, and money order — do not appear as rows at all. Use
[Payments Search](#payments-search) to reach those.

Treat a missing `paymentId` as "not applicable to this row" rather than "payment not found".

## Storefront

- [Storefront Facilities Search](#storefront-facilities-search)
- [Storefront Pricing Groups Search](#storefront-pricing-groups-search)

### Storefront Facilities Search

`POST /v1/storefront/facilities/search`

> Request Body — storefront/facilities/search

```json-doc
{
  "where": {
    // one of:
    "facilityId": "fac_C7bSZyPT6fp"
    // "organizationId": "org_4a2da7d271a"
  },
  "expansions": ["organization", "schedules"]
}
```

> Response Body — storefront/facilities/search

```json-doc
{
  "status": 200,
  "data": {
    "facilities": [
      {
        "facilityId": "fac_C7bSZyPT6fp",
        "organizationId": "org_4a2da7d271a",
        "name": "315 Anisha Estates",
        "description": "Climate-controlled self storage in downtown.",
        "slug": "anisha-estates",
        "apiKey": "b73c7e4d-81f2-49e3-bbca-9a6fbd321d56",
        "contact": {
          "address": "315 Anisha Estates",
          "address2": "",
          "city": "Thompsonview",
          "state": "Alaska",
          "country": "USA",
          "zip": "98748",
          "email": "",
          "phone": ""
        },
        "latitude": "37.774929",
        "longitude": "-122.419418",
        "schedules": [{/* ... */}]
      },
      {/* ... */}
    ],
    "organizations": [
      {
        "organizationId": "org_4a2da7d271a",
        "name": "Anisha Estates"
      },
      {/* ... */}
    ]
  }
}
```

Search for storefront-visible facilities by facility or organization

### Required Properties

Exactly one of the following must be provided. Sending neither, or both, is rejected with a `403`.

* `facilityId` - limits results to a specific facility
* `organizationId` - limits results to facilities in a specific organization

### Optional Properties
* `expansions` - an array of strings which can be used to include additional data in the response; supported for this
  endpoint are `organization` and `schedules`

### Storefront Pricing Groups Search

`POST /v1/storefront/pricing-groups/search`

> Request Body — storefront/pricing-groups/search

```json-doc
{
  "where": {
    // one of:
    "pricingGroupId": "pg_4a2da7d271a"
    // "facilityId": "fac_C7bSZyPT6fp"
  },
  "expansions": ["discounts"]
}
```

> Response Body — storefront/pricing-groups/search

```json-doc
{
  "status": 200,
  "data": {
    "pricingGroups": [
      {
        "pricingGroupId": "pg_4a2da7d271a",
        "name": "Standard",
        "description": "10x20 climate-controlled",
        "priceDescription": "$220/mo",
        "width": 10,
        "depth": 20,
        "height": 8,
        "price": 22000,
        "strikethroughPrice": 25000,
        "images": ["https://example.com/unit.jpg"],
        "features": ["Climate controlled", "Ground floor"],
        "discounts": ["discount_JgNkzV4itfk"],
        "parking": false,
        "vehicleStorage": false,
        "bookingOption": "RENT | RENT_OR_RESERVE | CALL_TO_RENT",
        "rentable": true,
        "displayedUnitsLeft": 2
      },
      {/* ... */}
    ],
    "discounts": [
      {
        "discountId": "discount_JgNkzV4itfk",
        "discountStrategyId": "dstrat_4a2da7d271a",
        "name": "First Month Free",
        "type": "PERPETUAL | PERIODIC | PAID_UPFRONT | ONE_TIME",
        "status": "PUBLISHED | ARCHIVED"
      },
      {/* ... */}
    ]
  }
}
```

Search for storefront-visible pricing groups by facility or pricing group ID

### Booking Options and Pricing

`bookingOption` describes how a unit type converts on the storefront:

* `RENT` - self-serve rental only
* `RENT_OR_RESERVE` - the unit type can be rented or reserved
* `CALL_TO_RENT` - the operator requires a phone conversation before renting

`bookingOption` describes intent only. It does not change which price fields this endpoint returns:
a `CALL_TO_RENT` unit type still reports its `price`, `strikethroughPrice`, `priceDescription` and
`discounts`, even though the Cubby storefront hides them and shows a phone number instead. Clients
that want to mirror the storefront's presentation should suppress the rate themselves when
`bookingOption` is `CALL_TO_RENT`.

The same holds for sold-out unit types: when the storefront is set to hide their prices, this
endpoint still reports them in full.

By default this endpoint returns only unit types a customer can rent now. When the operator turns on
**Show sold-out pricing groups** in the storefront builder, it also returns sold-out unit types, with
`rentable` set to `false`.

The Cubby storefront offers a waitlist form for a sold-out unit type instead of the rent and reserve
buttons. A `CALL_TO_RENT` unit type keeps its phone number, sold out or not. To record a waitlist sign-up
from your own site, create a lead with [Leads Create](#leads-create). Send `facilityId`, the customer
(`customerId` or a `customer` object), `source` set to `WAITLIST_FORM`, `pricingGroupId` and
`targetMoveInDate`. The lead triggers the same new-lead notification as a storefront sign-up.
[Leads Search](#leads-search) reports its `origin` as `API`.

### Required Properties

Exactly one of the following must be provided. Sending neither, or both, is rejected with a `403`.

* `pricingGroupId` - limits results to a specific pricing group
* `facilityId` - limits results to pricing groups in a particular facility

### Optional Properties
* `expansions` - an array of strings which can be used to include additional data in the response; supported for this
  endpoint are `discounts`

### Response Parameters
* `price` - the price in cents (integer). For a value-pricing unit type whose tiers show on the storefront, it starts
  from the cheapest tier on offer, not from the web rate
* `strikethroughPrice` - the original/comparison price in cents (integer)
* `width`, `depth`, `height` - unit dimensions
* `description` - the unit type's storefront description, omitted when it has none
* `images` - an array of image URLs
* `features` - an array of feature descriptions: the unit type's features that the storefront shows, in the storefront's order
* `discounts` - an array of discount IDs (expand with `discounts` expansion to get full discount objects). Expanded
  discount objects have the same shape as [Discounts Search](#discounts-search), without `pricingGroups`
* `parking` - a boolean indicating if this is a parking space
* `vehicleStorage` - a boolean indicating if this is vehicle storage
* `rentable` - `true` when a customer without a reservation can rent a unit of this type now. `false` when
  every free unit is taken or held by a reservation (reservations hold nothing back at a facility that
  allows overbooking). It is `false` exactly when `rentableUnits` is `0` on
  [Pricing Group Search](#pricing-group-search)
* `displayedUnitsLeft` - the remaining unit count to advertise, or omitted when there is no low-inventory message to show. It is always omitted for `CALL_TO_RENT` unit types

## Messages

- [Send SMS](#send-sms)
- [Send Email](#send-email)

### Send SMS

`POST /v1/messages/sms/send`

> Request Body — messages/sms/send

```json-doc
{
  "customerId": "cust_BqaN6zApXCH",
  "facilityId": "fac_C7bSZyPT6fp",
  "body": "Your payment is due tomorrow."
}
```

Sends an SMS message to a customer

### Required Properties
* `customerId` - the ID of the customer to send the message to
* `facilityId` - the ID of the facility to send the message from
* `body` - the body of the message to send (must be at most 320 characters)

### Send Email

`POST /v1/messages/email/send`

Sends an email message to a customer. Unlike the other endpoints in this API, this one is sent as `multipart/form-data` so that file attachments can be included alongside the JSON request.

The request must include the following parts:

| Part name | Content | Required |
|-----------|---------|----------|
| `request` | A JSON object with the fields described under **Required Properties** below. The part must be sent with `Content-Type: application/json`. | Yes |
| `attachments` | A file to attach to the email. Repeat the part name for multiple attachments. Maximum of **5 attachments**, each up to **5 MB**. | No |

An email can carry attachments up to 7 MB in total. When the attachments are larger than that, the largest
ones are not attached. Instead, the email body ends with a download link for each of them, labelled with the file
name. The links expire 7 days after the email is sent.

> Request Body — messages/email/send (`request` part)

```json-doc
{
  "customerId": "cust_BqaN6zApXCH",
  "facilityId": "fac_C7bSZyPT6fp",
  "subject": "Payment Due Reminder",
  "body": "<p>Your payment is due tomorrow.</p>"
}
```

> Example: send an email with no attachments

```shell
curl -X POST 'https://api.cubbystorage.com/v1/messages/email/send' \
  --header 'Authorization: Bearer b73c7e4d-81f2-49e3-bbca-9a6fbd321d56' \
  --form 'request={
      "customerId": "cust_BqaN6zApXCH",
      "facilityId": "fac_C7bSZyPT6fp",
      "subject": "Payment Due Reminder",
      "body": "<p>Your payment is due tomorrow.</p>"
    };type=application/json'
```

> Example: send an email with two attachments

```shell
curl -X POST 'https://api.cubbystorage.com/v1/messages/email/send' \
  --header 'Authorization: Bearer b73c7e4d-81f2-49e3-bbca-9a6fbd321d56' \
  --form 'request={
      "customerId": "cust_BqaN6zApXCH",
      "facilityId": "fac_C7bSZyPT6fp",
      "subject": "Payment Due Reminder",
      "body": "<p>Your payment is due tomorrow.</p>"
    };type=application/json' \
  --form 'attachments=@invoice.pdf' \
  --form 'attachments=@receipt.pdf'
```

### Required Properties

The following fields belong inside the JSON `request` part:

* `customerId` - the ID of the customer to send the message to
* `facilityId` - the ID of the facility to send the message from
* `subject` - the subject of the email (must be at most 255 characters)
* `body` - the body of the email to send (must be at most 256 KB (262,144 characters) long)

## Checkout

- [Checkout Component](#checkout-component)

### Checkout Component

The Cubby Checkout is an embeddable web component that provides a complete checkout flow
for your storefront. It can be embedded on any page by including the storefront components
script and placing the `<cubby-checkout>` element in your HTML.

### Setup

> Include the Script

```html
<script
    type="module"
    src="https://cdn.cubbystorage.com/components/latest"
    data-api-key="your-storefront-api-key">
</script>
```

Include the storefront components script on your page.  The API key is passed via the
`data-api-key` attribute on the script tag.  This is the same API key used for the
Storefront API endpoints above.

### Usage

> Basic Checkout

```html
<cubby-checkout
    pricing-groups="pg_4a2da7d271a">
</cubby-checkout>
```

> Pre-populated Customer Data

```html
<cubby-checkout
    pricing-groups="pg_4a2da7d271a"
    customer-name="Jane Smith"
    customer-email="jane@example.com"
    customer-phone="+15551234567">
</cubby-checkout>
```

Place the `<cubby-checkout>` element wherever the checkout flow should appear.  One of `pricing-groups`
or `unit-id` is required.  `pricing-groups` accepts a single pricing group ID as returned by
the Storefront Pricing Groups Search endpoint.  Only one pricing group is supported at this time.

Supplying `unit-id` rents that exact unit rather than one Cubby picks from the pricing group, which is what
a link from a unit-level listing needs.  The pricing group is derived from the unit, so `unit-id` on its own
is enough; supplying both is accepted as long as the unit belongs to that group.  The unit must still be
available when the customer checks out — if it has been rented in the meantime the checkout fails with
response code `7503` rather than quietly renting a different unit.

For a pricing group with value pricing approved, a named unit is charged the tier its ranking gives it, so
any `selectedValueTier` sent alongside `unit-id` is ignored.  The supported way to pick a `unit-id` is
`POST /v1/pricing-groups/find-unit-for-tier`: it returns a unit that is currently rentable and, on a
value-priced group, one charged the tier you asked for, so the price you advertise is the price the
customer is charged.

A unit's tier depends on which units are available, so it can change as its neighbours are rented or
returned.  Should it change between the price the customer was shown and their payment, the checkout fails
with response code `7501`, the same code as an expired quote: fetch a fresh price and let the customer
confirm the new total.

AutoPay at checkout follows the storefront's setting in the storefront builder: "Optional: Not selected",
"Optional: Preselected" or "Required".  On a storefront set to "Required", the checkout shows AutoPay as
required instead of a checkbox and saves the card for AutoPay before charging it, and a checkout sent
without AutoPay fails with response code `7504`.  A tenant who moves in this way can't turn AutoPay off in
the tenant portal; a manager, `POST /v1/leases/disable-auto-pay`, or a scheduled move-out with
`disableAutoPay` set to `true` can.

> Checkout for a Specific Unit

```html
<cubby-checkout unit-id="unit_9f31b6c04e2"></cubby-checkout>
```

### Attributes

| Attribute        | Type    | Required | Description                                      |
|------------------|---------|----------|--------------------------------------------------|
| pricing-groups   | string  | Yes\*    | The ID of the pricing group to display           |
| unit-id          | string  | Yes\*    | The ID of a specific unit to rent                |
| customer-name    | string  | No       | Pre-populates the customer name field            |
| customer-email   | string  | No       | Pre-populates the customer email field           |
| customer-phone   | string  | No       | Pre-populates the customer phone field           |

\* One of `pricing-groups` or `unit-id` must be supplied.

