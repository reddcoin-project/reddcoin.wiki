# API Reference

The ReddID system exposes a comprehensive API for integration with external applications and services.

---

## Table of Contents

1. [Namespace API](#namespace-api)
    - [Namespace Management](#namespace-management)
    - [Namespace Auctions](#namespace-auctions)
    - [Namespace Configurations](#namespace-configurations)
2. [User ID API](#user-id-api)
    - [User ID Details](#user-id-details)
    - [User ID Auctions](#user-id-auctions) 
3. [Profile API](#profile-api)
    - [Profile Management](#profile-management)
    - [Social Connections](#social-connections)
4. [Validation API](#validation-api)
5. [Price Calculation API](#price-calculation-api)
6. [Error Handling](#error-handling)  
7. [API Usage Examples](#api-usage-examples)

---

## Namespace API

### Namespace Management

- **`getNamespaces()`**  
  *Returns a list of all registered namespaces.*

- **`getNamespaceInfo(namespaceId)`**  
  *Gets detailed information about a specific namespace.*

### Namespace Auctions

- **`createNamespaceAuction(namespaceId, creator, reservePrice, durationDays, type)`**  
  *Creates a new namespace auction.*

- **`bidOnNamespaceAuction(auctionId, bidder, bidAmount)`**  
  *Places a bid on a namespace auction.*

- **`finalizeNamespaceAuction(auctionId)`**  
  *Finalizes a namespace auction after it has ended.*

- **`cancelNamespaceAuction(auctionId, creator)`**  
  *Cancels a namespace auction (only available for auctions with no bids).*

### Namespace Configurations

- **`updateNamespaceConfig(namespaceId, config, owner)`**  
  *Updates configuration parameters for a namespace.*

- **`renewNamespace(namespaceId, owner, renewalDays)`**  
  *Renews a namespace to extend its expiration.*

- **`transferNamespace(namespaceId, from, to)`**  
  *Transfers ownership of a namespace to a new address.*

- **`getActiveNamespaceAuctions()`**  
  *Gets all currently active namespace auctions.*

---

## User ID API

### User ID Details

- **`getUserIDs(namespaceId)`**  
  *Gets all user IDs registered in a specific namespace.*

- **`getUserIDInfo(name, namespaceId)`**  
  *Gets detailed information about a specific user ID.*

### User ID Auctions

- **`createUserIDAuction(name, namespaceId, creator, reservePrice, durationDays, type)`**  
  *Creates a new user ID auction within a namespace.*

- **`bidOnUserIDAuction(auctionId, bidder, bidAmount)`**  
  *Places a bid on a user ID auction.*

- **`finalizeUserIDAuction(auctionId)`**  
  *Finalizes a user ID auction after it has ended.*

- **`cancelUserIDAuction(auctionId, creator)`**  
  *Cancels a user ID auction (only available for auctions with no bids).*

- **`renewUserID(name, namespaceId, owner)`**  
  *Renews a user ID to extend its expiration.*

- **`transferUserID(name, namespaceId, from, to)`**  
  *Transfers ownership of a user ID to a new address.*

- **`getActiveUserIDAuctions(namespaceId)`**  
  *Gets all currently active user ID auctions, optionally filtered by namespace.*

---

## Profile API

### Profile Management

- **`getProfile(reddId)`**  
  *Gets profile information for a ReddID.*

- **`updateProfile(reddId, profile, owner)`**  
  *Updates a ReddID profile with new information.*

### Social Connections

- **`createConnection(fromReddId, toReddId, type, visibility, owner)`**  
  *Creates a social connection between two ReddIDs.*

- **`getConnections(reddId)`**  
  *Gets all social connections for a ReddID.*

- **`getReputation(reddId)`**  
  *Gets the reputation information for a ReddID.*

- **`calculateReputation(reddId)`**  
  *Calculates or recalculates reputation for a ReddID.*

---

## Validation API

- **`validateReddID(reddId)`**  
  *Validates the format of a ReddID.*

- **`validateNamespace(namespaceId)`**  
  *Validates the format of a namespace ID.*

- **`validateUserID(name, namespaceId)`**  
  *Validates a user ID against the rules of its namespace.*

---

## Price Calculation API

- **`calculateMinPriceForNamespace(namespaceId)`**  
  *Calculates the minimum price for a namespace based on its length.*

- **`calculateMinPriceForUserID(name, namespaceId)`**  
  *Calculates the minimum price for a user ID based on namespace pricing tiers.*

- **`calculateRenewalFee(name, namespaceId)`**  
  *Calculates the renewal fee for a user ID.*

---

## Error Handling

All API methods return standard error codes and messages:

- **404**: Resource not found.  
- **400**: Invalid parameters.  
- **401**: Unauthorized (ownership verification failed).  
- **403**: Forbidden (operation not allowed in current state).  
- **500**: Internal error.  

---

## API Usage Examples

```javascript
// Create a namespace auction
const auctionId = await reddid.createNamespaceAuction(
  "example",        // namespace ID
  myAddress,        // creator address
  50000 * COIN,     // reserve price (50,000 RDD)
  14,               // duration in days
  AUCTION_STANDARD  // auction type
);

// Bid on a user ID auction
const success = await reddid.bidOnUserIDAuction(
  auctionId,        // auction ID
  myAddress,        // bidder address
  10000 * COIN      // bid amount (10,000 RDD)
);
```

---