# User ID RPC Commands

This document describes the RPC commands available for managing user IDs in the Reddcoin identity system.

## User ID Information Commands

### `getuseridlist`

List user IDs in a specific namespace.

**Parameters:**
1. `namespaceid` (string, required): The namespace identifier

**Result:**
```json
[
  {
    "name": "user_id_name",
    "namespace_id": "namespace_identifier",
    "owner": "owner_address",
    "registration_time": timestamp,
    "expiration_time": timestamp,
    "last_transaction": timestamp,
    "transaction_count": n
  },
  ...
]
```

**Example usage:**
```
reddcoin-cli getuseridlist "redd"
```

### `getuseridinfo`

Get detailed information about a specific user ID.

**Parameters:**
1. `name` (string, required): The user ID name
2. `namespaceid` (string, required): The namespace identifier

**Result:**
```json
{
  "name": "user_id_name",
  "namespace_id": "namespace_identifier",
  "owner": "owner_address",
  "registration_time": timestamp,
  "expiration_time": timestamp,
  "last_transaction": timestamp,
  "transaction_count": n
}
```

**Example usage:**
```
reddcoin-cli getuseridinfo "alice" "redd"
```

## User ID Auction Commands

### `createuseridauction`

Create a user ID auction within a namespace.

**Parameters:**
1. `name` (string, required): The user ID name
2. `namespaceid` (string, required): The namespace identifier
3. `reserve_price` (numeric, required): The minimum bid amount in RDD
4. `duration_days` (numeric, required): The auction duration in days
5. `auction_type` (numeric, optional): The auction type (0=standard, 1=premium)
6. `account` (string, optional): The account to use for HD wallets
7. `address_type` (string, optional): The address type to use (legacy, p2sh-segwit, bech32)
8. `label` (string, optional): A label for the address (HD wallet)

**Result:**
```json
{
  "auction_id": "auction_identifier_hex",
  "name": "user_id_name",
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
reddcoin-cli createuseridauction "alice" "redd" 5000 7
reddcoin-cli createuseridauction "alice" "redd" 5000 7 0 "auctions"
```

### `bidonuseridauction`

Place a bid on a user ID auction.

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
reddcoin-cli bidonuseridauction "abcd1234" 10000
reddcoin-cli bidonuseridauction "abcd1234" 10000 "auctions"
```

### `finalizeuseridauction`

Finalize a user ID auction.

**Parameters:**
1. `auction_id` (string, required): The auction identifier

**Result:**
```json
{
  "auction_id": "auction_identifier_hex",
  "name": "user_id_name",
  "namespace_id": "namespace_identifier",
  "winner": "winner_address",
  "final_price": amount,
  "state": 3
}
```

**Example usage:**
```
reddcoin-cli finalizeuseridauction "abcd1234"
```

### `canceluseridauction`

Cancel a user ID auction. Only the creator can cancel an auction, and only if there are no bids.

**Parameters:**
1. `auction_id` (string, required): The auction identifier
2. `account` (string, optional): The account to use for HD wallets
3. `address_type` (string, optional): The address type to use (legacy, p2sh-segwit, bech32)
4. `label` (string, optional): A label for the address (HD wallet)

**Result:**
```json
{
  "auction_id": "auction_identifier_hex",
  "name": "user_id_name",
  "namespace_id": "namespace_identifier",
  "state": 4
}
```

**Example usage:**
```
reddcoin-cli canceluseridauction "abcd1234"
reddcoin-cli canceluseridauction "abcd1234" "auctions"
```

### `getuserauctionlist` / `getuseridauctions`

List all user ID auctions in the system.

**Parameters:**
1. `namespaceid` (string, optional): Filter by namespace ID
2. `active_only` (boolean, optional, default=false): If true, only show active auctions

**Result:**
```json
[
  {
    "auction_id": "auction_identifier_hex",
    "name": "user_id_name",
    "namespace_id": "namespace_identifier",
    "creator": "creator_address",
    "start_time": timestamp,
    "end_time": timestamp,
    "reserve_price": amount,
    "current_bid": amount,
    "current_bidder": "bidder_address",
    "state": n,
    "type": n,
    "time_remaining": seconds
  },
  ...
]
```

**Example usage:**
```
reddcoin-cli getuserauctionlist
reddcoin-cli getuserauctionlist "redd"
reddcoin-cli getuserauctionlist "redd" true
reddcoin-cli getuseridauctions
reddcoin-cli getuseridauctions "redd"
reddcoin-cli getuseridauctions "redd" true
```

### `getuserauctioninfo`

Get detailed information about a specific user ID auction.

**Parameters:**
1. `auction_id` (string, required): The auction identifier
2. `verbose` (boolean, optional, default=false): If true, include bid history

**Result:**
```json
{
  "auction_id": "auction_identifier_hex",
  "name": "user_id_name",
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
  "namespace_info": {
    "id": "namespace_identifier",
    "owner": "owner_address",
    "min_length": n,
    "max_length": n,
    "renewal_period": n,
    "grace_period": n
  },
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
reddcoin-cli getuserauctioninfo "abcd1234"
reddcoin-cli getuserauctioninfo "abcd1234" true
```

### `getuseridauctionbids`

Get all bids for a specific user ID auction.

**Parameters:**
1. `auction_id` (string, required): The auction identifier
2. `sort_by` (string, optional, default="time"): Sort order: 'time', 'amount'
3. `sort_dir` (string, optional, default="desc"): Sort direction: 'desc', 'asc'

**Result:**
```json
{
  "auction_id": "auction_identifier_hex",
  "name": "user_id_name",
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
      "refunded": true|false,
      "bidder_reddid": "bidder_reddid"
    },
    ...
  ]
}
```

**Example usage:**
```
reddcoin-cli getuseridauctionbids "abcd1234"
reddcoin-cli getuseridauctionbids "abcd1234" "amount" "desc"
```

## User ID Management Commands

### `renewuserid`

Renew a user ID.

**Parameters:**
1. `name` (string, required): The user ID name
2. `namespaceid` (string, required): The namespace identifier
3. `account` (string, optional): The account to use for HD wallets
4. `address_type` (string, optional): The address type to use (legacy, p2sh-segwit, bech32)
5. `label` (string, optional): A label for the address (HD wallet)

**Result:**
```json
{
  "name": "user_id_name",
  "namespace_id": "namespace_identifier",
  "expiration_time": timestamp,
  "renewal_fee": amount
}
```

**Example usage:**
```
reddcoin-cli renewuserid "alice" "redd"
reddcoin-cli renewuserid "alice" "redd" "auctions"
```

### `transferuserid`

Transfer a user ID to another address.

**Parameters:**
1. `name` (string, required): The user ID name
2. `namespaceid` (string, required): The namespace identifier
3. `toaddress` (string, required): The destination address
4. `account` (string, optional): The account to use for HD wallets
5. `address_type` (string, optional): The address type to use (legacy, p2sh-segwit, bech32)
6. `label` (string, optional): A label for the address (HD wallet)

**Result:**
```json
{
  "name": "user_id_name",
  "namespace_id": "namespace_identifier",
  "previous_owner": "previous_owner_address",
  "new_owner": "new_owner_address"
}
```

**Example usage:**
```
reddcoin-cli transferuserid "alice" "redd" "address"
reddcoin-cli transferuserid "alice" "redd" "address" "auctions"
```
