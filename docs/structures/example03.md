# Example 03 Data Structures: Digital Currency System

## Overview

This document describes all data structures used in the digital currency chaincode example. The system implements a multi-tier currency management system with central banks, commercial banks, and companies.

## Core Data Structures

### CenterBank
```go
type CenterBank struct {
    Name        string
    TotalNumber int
    RestNumber  int
}
```

**Purpose**: Represents the central banking authority that issues digital currency.

**Fields**:
- `Name` (string): Name of the central bank
- `TotalNumber` (int): Total amount of currency issued by the central bank
- `RestNumber` (int): Remaining currency amount available for distribution

**Usage**:
- Created during chaincode initialization
- Used for currency issuance operations
- Tracks total currency supply in the system

**Key Pattern**: `"centerBank"`

**Example**:
```json
{
    "Name": "Federal Reserve",
    "TotalNumber": 1000000,
    "RestNumber": 750000
}
```

### Bank
```go
type Bank struct {
    Name        string
    TotalNumber int
    RestNumber  int
    ID          int
}
```

**Purpose**: Represents commercial banks that receive currency from the central bank and distribute to companies.

**Fields**:
- `Name` (string): Name of the commercial bank
- `TotalNumber` (int): Total currency received from central bank
- `RestNumber` (int): Current available currency balance
- `ID` (int): Unique identifier for the bank

**Usage**:
- Created via `createBank` function
- Receives currency from central bank via `issueCoinToBank`
- Distributes currency to companies via `issueCoinToCp`

**Key Pattern**: `"Bank" + strconv.Itoa(bank.ID)`

**Example**:
```json
{
    "Name": "Commercial Bank A",
    "TotalNumber": 50000,
    "RestNumber": 30000,
    "ID": 1
}
```

### Company
```go
type Company struct {
    Name   string
    Number int
    ID     int
}
```

**Purpose**: Represents companies or entities that hold and use digital currency.

**Fields**:
- `Name` (string): Name of the company
- `Number` (int): Current currency balance
- `ID` (int): Unique identifier for the company

**Usage**:
- Created via `createCompany` function
- Receives currency from banks via `issueCoinToCp`
- Can transfer currency to other companies via `transfer`

**Key Pattern**: `"Company" + strconv.Itoa(company.ID)`

**Example**:
```json
{
    "Name": "Tech Corp",
    "Number": 10000,
    "ID": 1
}
```

### Transaction
```go
type Transaction struct {
    FromType int   // CenterBank 0, Bank 1, Company 2
    FromID   int
    ToType   int   // Bank 1, Company 2
    ToID     int
    Time     int64
    Number   int
    ID       int
}
```

**Purpose**: Records all currency transfer transactions in the system.

**Fields**:
- `FromType` (int): Type of source entity
  - `0`: CenterBank
  - `1`: Bank
  - `2`: Company
- `FromID` (int): ID of source entity
- `ToType` (int): Type of destination entity
  - `1`: Bank
  - `2`: Company
- `ToID` (int): ID of destination entity
- `Time` (int64): Unix timestamp of transaction
- `Number` (int): Amount transferred
- `ID` (int): Unique transaction identifier

**Usage**:
- Created automatically during all currency transfer operations
- Provides complete audit trail of currency movements
- Enables transaction history queries

**Key Pattern**: `"Transaction" + strconv.Itoa(transaction.ID)`

**Example**:
```json
{
    "FromType": 1,
    "FromID": 1,
    "ToType": 2,
    "ToID": 1,
    "Time": 1634567890,
    "Number": 5000,
    "ID": 1
}
```

## Global Variables

```go
var bankNo int = 0
var cpNo int = 0  
var transactionNo int = 0
```

**Purpose**: Track the next available ID for each entity type.

**Variables**:
- `bankNo`: Next available bank ID
- `cpNo`: Next available company ID  
- `transactionNo`: Next available transaction ID

**Usage**:
- Incremented when creating new entities
- Ensures unique IDs across the system
- Stored separately in blockchain state

## Entity Type Constants

The system uses integer constants to identify entity types:

| Constant | Value | Entity Type |
|----------|-------|-------------|
| CenterBank | 0 | Central Banking Authority |
| Bank | 1 | Commercial Bank |
| Company | 2 | Company/Organization |

## Key Naming Conventions

The chaincode uses consistent key naming patterns for state storage:

| Entity Type | Key Pattern | Example |
|-------------|-------------|---------|
| CenterBank | `"centerBank"` | `"centerBank"` |
| Bank | `"Bank" + ID` | `"Bank1"`, `"Bank2"` |
| Company | `"Company" + ID` | `"Company1"`, `"Company2"` |
| Transaction | `"Transaction" + ID` | `"Transaction1"`, `"Transaction2"` |
| Bank Counter | `"bankNo"` | `"bankNo"` |
| Company Counter | `"cpNo"` | `"cpNo"` |
| Transaction Counter | `"transactionNo"` | `"transactionNo"` |

## Data Flow Patterns

### Currency Issuance Flow
1. **CenterBank** → **Bank**: via `issueCoinToBank`
2. **Bank** → **Company**: via `issueCoinToCp`
3. **Company** ↔ **Company**: via `transfer`

### Balance Updates
Each transfer operation updates:
1. Source entity balance (decrease)
2. Destination entity balance (increase) 
3. Creates new Transaction record
4. Updates transaction counter

### State Persistence
All structures are serialized to JSON and stored using the chaincode stub:
```go
// Example serialization
bytes, err := json.Marshal(entity)
err = stub.PutState(key, bytes)
```

## Validation Rules

### Bank Creation
- Name must be non-empty
- Initial balance is 0
- ID auto-assigned from `bankNo`

### Company Creation  
- Name must be non-empty
- Initial balance is 0
- ID auto-assigned from `cpNo`

### Currency Transfers
- Source entity must exist
- Source must have sufficient balance
- Transfer amount must be positive
- Destination entity must exist

### Transaction Recording
- All transfers must create transaction record
- Transaction IDs must be unique
- Timestamps must be valid Unix time

## Error Conditions

Common error scenarios for data structures:

| Error | Cause | Prevention |
|-------|--------|------------|
| Entity not found | Invalid ID or entity doesn't exist | Validate entity existence before operations |
| Insufficient balance | Transfer amount exceeds available funds | Check balance before transfer |
| Invalid entity type | Incorrect FromType/ToType values | Use defined constants (0,1,2) |
| JSON marshalling error | Corrupt data structure | Validate structure completeness |
| Duplicate ID | Counter synchronization issue | Ensure atomic counter updates |

## Performance Considerations

### Storage Efficiency
- Structures use compact field types (int vs int64 where appropriate)
- JSON serialization provides human-readable storage
- Key patterns enable efficient range queries

### Query Patterns
- Direct key lookups: O(1) complexity
- Entity enumeration: O(n) where n = number of entities
- Transaction history: O(m) where m = number of transactions

### Memory Usage
- Each Bank: ~100 bytes serialized
- Each Company: ~80 bytes serialized  
- Each Transaction: ~120 bytes serialized
- CenterBank: ~100 bytes serialized

---

*These data structures form the foundation of the digital currency management system, enabling secure and auditable currency operations.*