# Namespace RPC Commands

This document describes the RPC commands available for managing namespaces in the Reddcoin identity system.

## Namespace Information Commands

### `getnamespacelist`

Lists all registered namespaces in the system.

**Parameters:** None

**Result:**
```json
[
  {
    "id": "namespace_identifier",
    "owner": "owner_address",
    "allow_numbers": true|false,
    "allow_hyphens": true|false,
    "allow_underscores": true|false,
    "min_length": n,
    "max_length": n,
    "renewal_period": n,
    "grace_period": n,
    "namespace_revenue_pct": n,
    "burn_pct": n,
    "node_pct": n,
    "dev_pct": n,
    "min_auction_duration": n,
    "max_auction_duration": n,
    "min_bid_increment": n,
    "last_updated": timestamp,
    "expiration": timestamp
  },
  ...
]
```

**Example usage:**
```
reddcoin-cli getnamespacelist
```

### `getnamespaceinfo`

Gets detailed information about a specific namespace.

**Parameters:**
1. `namespaceid` (string, required): The namespace identifier

**Result:**
```json
{
  "id": "namespace_identifier",
  "owner": "owner_address",
  "allow_numbers": true|false,
  "allow_hyphens": true|false,
  "allow_underscores": true|false,
  "min_length": n,
  "max_length": n,
  "renewal_period": n,
  "grace_period": n,
  "namespace_revenue_pct": n,
  "burn_pct": n,
  "node_pct": n,
  "dev_pct": n,
  "min_auction_duration": n,
  "max_auction_duration": n,
  "min_bid_increment": n,
  "last_updated": timestamp,
  "expiration": timestamp,
  "pricing_tiers": [
    {
      "min_length": n,
      "min_price": amount
    },
    ...
  ]
}
```

**Example usage:**
```
reddcoin-cli getnamespaceinfo "redd"
```

## Namespace Auction Commands

### `createnamespacesauction`

Create a namespace auction.

**Parameters:**
1. `namespaceid` (string, required): The namespace identifier (1-15 characters)
2. `reserve_price` (numeric, required): The minimum bid amount in RDD
3. `duration_days` (numeric, required): The auction duration in days (14-30)
4. `auction_type` (numeric, optional): The auction type (0=standard, 1=premium)
5. `account` (string, optional): The account to use for HD wallets
6. `address_type` (string, optional): The address type to use (legacy, p2sh-segwit, bech32)
7. `label` (string, optional): A label for the address (HD wallet)

**Result:**
```json
{
  "auction_id": "auction_identifier_hex",
  "namespace_id": "namespace_identifier",
  "start_time": timestamp,
  "end_time": timestamp,
  "reserve_price": amount,
  "auction_type": n,
  "creator_address": "creator_address"
}
```

**Example usage:**
```
reddcoin-cli createnamespacesauction "redd" 50000 14
reddcoin-cli createnamespacesauction "redd" 50000 14 0 "auctions"
```

### `bidonnamespacesauction`

Place a bid on a namespace auction.

**Parameters:**
1. `auction_id` (string, required): The auction identifier
2. `bid_amount` (numeric, required): The bid amount in RDD
3. `account` (string, optional): The account to use for HD wallets
4. `address_type` (string, optional): The address type to use (legacy, p2sh-segwit, bech32)
5. `label` (string, optional): A label for the address (HD wallet)

**Result:**
```json
{
  "bid_id": "bid_identifier_hex",
  "auction_id": "auction_identifier_hex",
  "bid_amount": amount,
  "deposit_amount": amount,
  "bid_time": timestamp,
  "bidder_address": "bidder_address"
}
```

**Example usage:**
```
reddcoin-cli bidonnamespacesauction "abcd1234" 100000
reddcoin-cli bidonnamespacesauction "abcd1234" 100000 "auctions"
```

### `finalizenamespacesauction`

Finalize a namespace auction.

**Parameters:**
1. `auction_id` (string, required): The auction identifier

**Result:**
```json
{
  "auction_id": "auction_identifier_hex",
  "namespace_id": "namespace_identifier",
  "winner": "winner_address",
  "final_price": amount,
  "state": 3
}
```

**Example usage:**
```
reddcoin-cli finalizenamespacesauction "abcd1234"
```

### `cancelnamespacesauction`

Cancel a namespace auction. Only the creator can cancel an auction, and only if there are no bids.

**Parameters:**
1. `auction_id` (string, required): The auction identifier
2. `account` (string, optional): The account to use for HD wallets
3. `address_type` (string, optional): The address type to use (legacy, p2sh-segwit, bech32)
4. `label` (string, optional): A label for the address (HD wallet)

**Result:**
```json
{
  "auction_id": "auction_identifier_hex",
  "namespace_id": "namespace_identifier",
  "state": 4
}
```

**Example usage:**
```
reddcoin-cli cancelnamespacesauction "abcd1234"
reddcoin-cli cancelnamespacesauction "abcd1234" "auctions"
```

### `getnamespaceauctionlist` / `getnamespacesauctions`

List all namespace auctions in the system.

**Parameters:**
1. `active_only` (boolean, optional, default=false): If true, only show active auctions

**Result:**
```json
[
  {
    "auction_id": "auction_identifier_hex",
    "namespace_id": "namespace_identifier",
    "creator": "creator_address",
    "start_time": timestamp,
    "end_time": timestamp,
    "reserve_price": amount,
    "current_bid": amount,
    "current_bidder": "bidder_address",
    "state": n,
    "type": n
  },
  ...
]
```

**Example usage:**
```
reddcoin-cli getnamespaceauctionlist
reddcoin-cli getnamespaceauctionlist true
reddcoin-cli getnamespacesauctions
reddcoin-cli getnamespacesauctions true
```

### `getnamespaceauctioninfo`

Get detailed information about a specific namespace auction.

**Parameters:**
1. `auction_id` (string, required): The auction identifier
2. `verbose` (boolean, optional, default=false): If true, include bid history

**Result:**
```json
{
  "auction_id": "auction_identifier_hex",
  "namespace_id": "namespace_identifier",
  "creator": "creator_address",
  "start_time": timestamp,
  "end_time": timestamp,
  "reserve_price": amount,
  "current_bid": amount,
  "current_bidder": "bidder_address",
  "deposit_amount": amount,
  "state": n,
  "type": n,
  "time_remaining": seconds,
  "bids": [
    {
      "bid_id": "bid_identifier_hex",
      "bidder": "bidder_address",
      "amount": amount,
      "time": timestamp,
      "is_winner": true|false
    },
    ...
  ]
}
```

**Example usage:**
```
reddcoin-cli getnamespaceauctioninfo "abcd1234"
reddcoin-cli getnamespaceauctioninfo "abcd1234" true
```

### `getnamespacesauctionbids`

Get all bids for a specific namespace auction.

**Parameters:**
1. `auction_id` (string, required): The auction identifier
2. `sort_by` (string, optional, default="time"): Sort order: 'time', 'amount'
3. `sort_dir` (string, optional, default="desc"): Sort direction: 'desc', 'asc'

**Result:**
```json
{
  "auction_id": "auction_identifier_hex",
  "namespace_id": "namespace_identifier",
  "total_bids": n,
  "highest_bid": amount,
  "bids": [
    {
      "bid_id": "bid_identifier_hex",
      "bidder": "bidder_address",
      "amount": amount,
      "deposit": amount,
      "time": timestamp,
      "is_winner": true|false,
      "refunded": true|false
    },
    ...
  ]
}
```

**Example usage:**
```
reddcoin-cli getnamespacesauctionbids "abcd1234"
reddcoin-cli getnamespacesauctionbids "abcd1234" "amount" "desc"
```

## Namespace Management Commands

### `configurenamespacess`

Update configuration parameters for a namespace. Only the namespace owner can perform this operation.

**Parameters:**
1. `namespaceid` (string, required): The namespace identifier
2. `config` (object, required): Configuration parameters
   - `allow_numbers` (boolean, optional): Whether numbers are allowed in user IDs
   - `allow_hyphens` (boolean, optional): Whether hyphens are allowed in user IDs
   - `allow_underscores` (boolean, optional): Whether underscores are allowed in user IDs
   - `min_length` (numeric, optional): Minimum user ID length (1-10)
   - `max_length` (numeric, optional): Maximum user ID length (5-64)
   - `renewal_period` (numeric, optional): Days until renewal required (180-730)
   - `grace_period` (numeric, optional): Days in grace period (14-60)
   - `namespace_revenue_pct` (numeric, optional): % of auctions going to namespace owner (5-10)
   - `burn_pct` (numeric, optional): % of auctions being burned (50-80)
   - `node_pct` (numeric, optional): % of auctions going to node operators (5-25)
   - `dev_pct` (numeric, optional): % of auctions going to development fund (5-15)
   - `min_auction_duration` (numeric, optional): Minimum auction duration in days (1-7)
   - `max_auction_duration` (numeric, optional): Maximum auction duration in days (3-14)
   - `min_bid_increment` (numeric, optional): Minimum bid increment percentage (1.0-10.0)
3. `pricing_tiers` (array, optional): Pricing tiers for different name lengths
   - `min_length` (numeric, required): Minimum length for this tier
   - `min_price` (numeric, required): Minimum price for names in this tier in RDD
4. `account` (string, optional): The account to use for HD wallets
5. `address_type` (string, optional): The address type to use (legacy, p2sh-segwit, bech32)
6. `label` (string, optional): A label for the address (HD wallet)

**Result:**
```json
{
  "id": "namespace_identifier",
  "owner": "owner_address",
  "allow_numbers": true|false,
  "allow_hyphens": true|false,
  "allow_underscores": true|false,
  "min_length": n,
  "max_length": n,
  "renewal_period": n,
  "grace_period": n,
  "namespace_revenue_pct": n,
  "burn_pct": n,
  "node_pct": n,
  "dev_pct": n,
  "min_auction_duration": n,
  "max_auction_duration": n,
  "min_bid_increment": n,
  "last_updated": timestamp,
  "expiration": timestamp,
  "pricing_tiers": [
    {
      "min_length": n,
      "min_price": amount
    },
    ...
  ]
}
```

**Example usage:**
```
reddcoin-cli configurenamespacess "redd" '{"allow_numbers":true,"min_length":3,"max_length":32}'
reddcoin-cli configurenamespacess "redd" '{"min_bid_increment":5.0}' '[{"min_length":1,"min_price":100000},{"min_length":3,"min_price":10000}]'
```

### `renewnamespace`

Renew an existing namespace to extend its expiration period. Only the namespace owner can renew.

**Parameters:**
1. `namespaceid` (string, required): The namespace identifier
2. `account` (string, optional): The account to use for HD wallets
3. `address_type` (string, optional): The address type to use (legacy, p2sh-segwit, bech32)
4. `label` (string, optional): A label for the address (HD wallet)

**Result:**
```json
{
  "id": "namespace_identifier",
  "owner": "owner_address",
  "previous_expiration": timestamp,
  "new_expiration": timestamp,
  "renewal_fee": amount
}
```

**Example usage:**
```
reddcoin-cli renewnamespace "redd"
reddcoin-cli renewnamespace "redd" "myaccount" "legacy" "My Label"
```

### `transfernamespace`

Transfer ownership of a namespace to another address.

**Parameters:**
1. `namespaceid` (string, required): The namespace identifier
2. `toaddress` (string, required): The destination address
3. `account` (string, optional): The account to use for HD wallets
4. `address_type` (string, optional): The address type to use (legacy, p2sh-segwit, bech32)
5. `label` (string, optional): A label for the address (HD wallet)

**Result:**
```json
{
  "id": "namespace_identifier",
  "previous_owner": "previous_owner_address",
  "new_owner": "new_owner_address",
  "transfer_time": timestamp
}
```

**Example usage:**
```
reddcoin-cli transfernamespace "redd" "rx1qw9lfdjhn37..."
reddcoin-cli transfernamespace "redd" "rx1qw9lfdjhn37..." "myaccount" "legacy" "My Label"
```
