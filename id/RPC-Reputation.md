# Reputation RPC Commands

This document describes the RPC commands available for managing user reputation in the Reddcoin identity system.

## Reputation Information Commands

### `getuserreputation`

Get the reputation information for a specific ReddID user.

**Parameters:**
1. `reddid` (string, required): The ReddID to get reputation for
2. `detailed` (boolean, optional, default=false): If true, include detailed breakdown of reputation components

**Result:**
```json
{
  "reddid": "reddid",
  "overall_score": n,
  "last_calculated": timestamp,
  "longevity_score": n,
  "transaction_score": n,
  "engagement_score": n,
  "verification_score": n,
  "auction_score": n,
  "owner": "owner_address",
  "profile_summary": {
    "display_name": "display_name",
    "verification_status": n,
    "creation_time": timestamp,
    "active": true|false
  }
}
```

**Example usage:**
```
reddcoin-cli getuserreputation "alice"
reddcoin-cli getuserreputation "alice" true
```

### `getuserreputationhistory`

Get reputation history for a specific ReddID.

**Parameters:**
1. `reddid` (string, required): The ReddID to get reputation history for
2. `count` (numeric, optional, default=10): Number of historical entries to retrieve
3. `start_time` (numeric, optional, default=current time): Start time as Unix timestamp

**Result:**
```json
{
  "reddid": "reddid",
  "current_score": n,
  "history": [
    {
      "timestamp": timestamp,
      "overall_score": n,
      "longevity_score": n,
      "transaction_score": n,
      "engagement_score": n,
      "verification_score": n,
      "auction_score": n,
      "calculator_signatures": "signature_count"
    },
    ...
  ]
}
```

**Example usage:**
```
reddcoin-cli getuserreputationhistory "alice"
reddcoin-cli getuserreputationhistory "alice" 20
reddcoin-cli getuserreputationhistory "alice" 20 1703721600
```

## Reputation Calculation Commands

### `calculateuserreputation`

Calculate or recalculate reputation for a user based on their activity and profile.

**Parameters:**
1. `reddid` (string, required): The ReddID to calculate reputation for
2. `force` (boolean, optional, default=false): Force recalculation even if recently updated
3. `account` (string, optional): The account to use for HD wallets
4. `address_type` (string, optional): The address type to use (legacy, p2sh-segwit, bech32)
5. `label` (string, optional): A label for the address (HD wallet)

**Result:**
```json
{
  "reddid": "reddid",
  "overall_score": n,
  "previous_score": n,
  "longevity_score": n,
  "transaction_score": n,
  "engagement_score": n,
  "verification_score": n,
  "auction_score": n,
  "last_calculated": timestamp,
  "calculator_address": "calculator_address",
  "recalculated": true|false
}
```

**Example usage:**
```
reddcoin-cli calculateuserreputation "alice"
reddcoin-cli calculateuserreputation "alice" true
```

### `updateuserreputation`

Update reputation information for a user. Only authorized nodes can update reputation directly.

**Parameters:**
1. `reddid` (string, required): The ReddID to update reputation for
2. `reputation_data` (object, required): Reputation data to update
   - `overall_score` (numeric, optional): Overall reputation score (0-100)
   - `longevity_score` (numeric, optional): Score component for account age (0-100)
   - `transaction_score` (numeric, optional): Score component for transaction history (0-100)
   - `engagement_score` (numeric, optional): Score component for community engagement (0-100)
   - `verification_score` (numeric, optional): Score component for verification depth (0-100)
   - `auction_score` (numeric, optional): Score component for auction behavior (0-100)
3. `auth_address` (string, optional): Address of the authorized reputation calculator
4. `account` (string, optional): The account to use for HD wallets
5. `address_type` (string, optional): The address type to use (legacy, p2sh-segwit, bech32)
6. `label` (string, optional): A label for the address (HD wallet)

**Result:**
```json
{
  "reddid": "reddid",
  "overall_score": n,
  "previous_score": n,
  "last_calculated": timestamp,
  "auth_address": "auth_address",
  "updated": true
}
```

**Example usage:**
```
reddcoin-cli updateuserreputation "alice" '{"overall_score":75.5,"engagement_score":80.0}'
reddcoin-cli updateuserreputation "alice" '{"overall_score":75.5,"engagement_score":80.0}' "rX1qw9lfdjhn37..."
```
