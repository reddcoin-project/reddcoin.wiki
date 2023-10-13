# Resolving Wallet Issues

## On migrating from v3.10 blockchain to v4.22

### Unexpected Block Database Error Messages

if you receive any of the following error messages during the initial blockchain migration

```
: Corrupted block database detected.
Please restart with -reindex or -reindex-chainstate to recover.
```
or
```
: Error opening block database.
Please restart with -reindex or -reindex-chainstate to recover.
```
or

![MsgBox](https://github.com/reddcoin-project/reddcoin-0.22/assets/10765021/d1bc2700-9d77-4abd-817c-5d70a4b630eb)

Start your wallet first with 
```
reddcoind -reindex-chainstate
```
or
```
reddcoin-qt -reindex-chainstate
```