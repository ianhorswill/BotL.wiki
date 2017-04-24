# The Exclusion Logic Database
Games have state, which means we need some way of keeping track of it that doesn't involve constantly adding new rules to the knowledge base. Enter the Exclusion Logic Database (or Eremic Logic, take your pick).

*Insert Section Talking About EL Here* 🥇 

## Writing the EL Database
Writing to the database is as easy as calls of `assert/1`.

Examples include:
- `assert(/ages/zaphod:42)`
- `assert(/ages/jurassic/late/oxfordian:pretty_good)`
- `assert(/ages/jurassic/late/tithonian:really_top_shelf)`

### Exclusive Asserts vs. Non-Exclusive Asserts
An assertion into an exclusive part of the database 