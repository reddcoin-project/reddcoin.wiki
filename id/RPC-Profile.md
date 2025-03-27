# Profile RPC Commands

This document describes the RPC commands available for managing user profiles and social connections in the Reddcoin identity system.

## User Connection Commands

### `getuserconnections`

Get all social connections for a specific ReddID.

**Parameters:**
1. `reddid` (string, required): The ReddID to get connections for
2. `connection_type` (numeric, optional): Filter by connection type (0=follow, 1=friend, 2=endorse, 3=block)
3. `direction` (string, optional, default="outgoing"): Connection direction to show: 'outgoing', 'incoming', or 'both'

**Result:**
```json
{
  "reddid": "reddid",
  "outgoing_connections": [
    {
      "to_reddid": "target_reddid",
      "connection_type": n,
      "type_name": "connection_type_string",
      "creation_time": timestamp,
      "last_interaction": timestamp,
      "visibility": n,
      "metadata": "additional_metadata"
    },
    ...
  ],
  "incoming_connections": [
    {
      "from_reddid": "source_reddid",
      "connection_type": n,
      "type_name": "connection_type_string",
      "creation_time": timestamp,
      "last_interaction": timestamp,
      "visibility": n
    },
    ...
  ]
}
```

**Example usage:**
```
reddcoin-cli getuserconnections "alice"
reddcoin-cli getuserconnections "alice" 1
reddcoin-cli getuserconnections "alice" null "both"
```

### `createuserconnection`

Create a new social connection between two users.

**Parameters:**
1. `from_reddid` (string, required): The source ReddID
2. `to_reddid` (string, required): The target ReddID
3. `connection_type` (numeric, required): Connection type (0=follow, 1=friend, 2=endorse, 3=block)
4. `visibility` (numeric, optional, default=0): Privacy setting (0=public, 1=friends, 2=private)
5. `metadata` (string, optional): Additional connection metadata
6. `account` (string, optional): The account to use for HD wallets
7. `address_type` (string, optional): The address type to use (legacy, p2sh-segwit, bech32)
8. `label` (string, optional): A label for the address (HD wallet)

**Result:**
```json
{
  "from_reddid": "source_reddid",
  "to_reddid": "target_reddid",
  "connection_type": n,
  "type_name": "connection_type_string",
  "creation_time": timestamp,
  "last_interaction": timestamp,
  "visibility": n,
  "metadata": "additional_metadata",
  "owner_address": "owner_address"
}string",
  "creation_time": timestamp,
  "visibility": n,
  "metadata": "additional_metadata",
  "owner_address": "owner_address"
}
```

**Example usage:**
```
reddcoin-cli createuserconnection "alice" "bob" 0
reddcoin-cli createuserconnection "alice" "bob" 1 0 "Friends since school"
```

### `updateuserconnection`

Update an existing social connection between two users.

**Parameters:**
1. `from_reddid` (string, required): The source ReddID
2. `to_reddid` (string, required): The target ReddID
3. `connection_type` (numeric, required): New connection type (0=follow, 1=friend, 2=endorse, 3=block)
4. `visibility` (numeric, optional): New privacy setting (0=public, 1=friends, 2=private)
5. `metadata` (string, optional): New additional connection metadata
6. `account` (string, optional): The account to use for HD wallets
7. `address_type` (string, optional): The address type to use (legacy, p2sh-segwit, bech32)
8. `label` (string, optional): A label for the address (HD wallet)

**Result:**
```json
{
  "from_reddid": "source_reddid",
  "to_reddid": "target_reddid",
  "connection_type": n,
  "type_name": "connection_type_