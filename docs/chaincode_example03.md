# Chaincode Example 03: Digital Currency System

## Overview

This chaincode implements a comprehensive digital currency management system with a three-tier architecture: Central Bank, Commercial Banks, and Companies. It demonstrates advanced state management, multi-entity transactions, and complete audit trails for currency operations.

## Architecture

```
Central Bank (Issues Currency)
    ↓ issueCoinToBank
Commercial Banks (Distribute Currency)
    ↓ issueCoinToCp  
Companies (Use Currency)
    ↔ transfer (peer-to-peer)
```

## API Reference

### Core Methods

#### Init
```go
func (t *SimpleChaincode) Init(stub *shim.ChaincodeStub, function string, args []string) ([]byte, error)
```

**Purpose**: Initialize the digital currency system with a central bank.

**Parameters**:
- `stub`: Chaincode stub interface
- `function`: Function name (typically "init")
- `args`: Array of 2 arguments:
  - `args[0]`: Central bank name
  - `args[1]`: Total currency supply (integer)

**Returns**: 
- `[]byte`: Central bank data as JSON
- `error`: Error if initialization fails

**Example Usage**:
```bash
peer chaincode instantiate -C mychannel -n example03 -c '{"Args":["init","Federal Reserve","1000000"]}'
```

#### Invoke
```go
func (t *SimpleChaincode) Invoke(stub *shim.ChaincodeStub, function string, args []string) ([]byte, error)
```

**Purpose**: Handle all currency management operations.

**Supported Functions**:
- `createBank`: Create a new commercial bank
- `createCompany`: Create a new company
- `issueCoin`: Issue currency from central bank to bank
- `issueCoinToBank`: Direct bank funding
- `issueCoinToCp`: Bank to company transfers
- `transfer`: Company to company transfers

## Function Documentation

### createBank
```go
func (t *SimpleChaincode) createBank(stub *shim.ChaincodeStub, args []string) ([]byte, error)
```

**Purpose**: Create a new commercial bank in the system.

**Parameters**:
- `args[0]`: Bank name (string)

**Returns**:
- `[]byte`: Bank data as JSON
- `error`: Error if creation fails

**Example Usage**:
```bash
peer chaincode invoke -C mychannel -n example03 -c '{"Args":["createBank","Chase Bank"]}'
```

**Implementation Details**:
- Assigns unique bank ID from global counter
- Initializes with zero balance
- Updates bank counter in blockchain state

### createCompany
```go
func (t *SimpleChaincode) createCompany(stub *shim.ChaincodeStub, args []string) ([]byte, error)
```

**Purpose**: Create a new company in the system.

**Parameters**:
- `args[0]`: Company name (string)

**Returns**:
- `[]byte`: Company data as JSON
- `error`: Error if creation fails

**Example Usage**:
```bash
peer chaincode invoke -C mychannel -n example03 -c '{"Args":["createCompany","Tech Corp"]}'
```

### issueCoinToBank
```go
func (t *SimpleChaincode) issueCoinToBank(stub *shim.ChaincodeStub, args []string) ([]byte, error)
```

**Purpose**: Transfer currency from central bank to commercial bank.

**Parameters**:
- `args[0]`: Bank ID (string)
- `args[1]`: Amount to transfer (string, integer)

**Returns**:
- `[]byte`: Updated bank data as JSON
- `error`: Error if transfer fails

**Example Usage**:
```bash
peer chaincode invoke -C mychannel -n example03 -c '{"Args":["issueCoinToBank","1","50000"]}'
```

**Implementation Details**:
- Validates central bank has sufficient funds
- Updates central bank remaining balance
- Updates target bank total and remaining balance
- Creates transaction record for audit trail

### issueCoinToCp
```go
func (t *SimpleChaincode) issueCoinToCp(stub *shim.ChaincodeStub, args []string) ([]byte, error)
```

**Purpose**: Transfer currency from commercial bank to company.

**Parameters**:
- `args[0]`: Bank ID (string)
- `args[1]`: Company ID (string)
- `args[2]`: Amount to transfer (string, integer)

**Returns**:
- `[]byte`: Updated company data as JSON
- `error`: Error if transfer fails

**Example Usage**:
```bash
peer chaincode invoke -C mychannel -n example03 -c '{"Args":["issueCoinToCp","1","1","10000"]}'
```

### transfer
```go
func (t *SimpleChaincode) transfer(stub *shim.ChaincodeStub, args []string) ([]byte, error)
```

**Purpose**: Transfer currency between companies.

**Parameters**:
- `args[0]`: Source company ID (string)
- `args[1]`: Destination company ID (string)
- `args[2]`: Amount to transfer (string, integer)

**Returns**:
- `[]byte`: Updated destination company data as JSON
- `error**: Error if transfer fails

**Example Usage**:
```bash
peer chaincode invoke -C mychannel -n example03 -c '{"Args":["transfer","1","2","5000"]}'
```

## Query Operations

### Query Method
```go
func (t *SimpleChaincode) Query(stub *shim.ChaincodeStub, function string, args []string) ([]byte, error)
```

**Supported Query Functions**:

#### getCenterBank
- **Purpose**: Retrieve central bank information
- **Parameters**: None
- **Returns**: Central bank data as JSON

#### getBankById
- **Purpose**: Get bank details by ID
- **Parameters**: `args[0]` - Bank ID
- **Returns**: Bank data as JSON

#### getCompanyById  
- **Purpose**: Get company details by ID
- **Parameters**: `args[0]` - Company ID
- **Returns**: Company data as JSON

#### getTransactionById
- **Purpose**: Get transaction details by ID
- **Parameters**: `args[0]` - Transaction ID
- **Returns**: Transaction data as JSON

#### getAllBanks
- **Purpose**: Retrieve all banks in the system
- **Parameters**: None
- **Returns**: Array of all banks as JSON

#### getAllCompanies
- **Purpose**: Retrieve all companies in the system
- **Parameters**: None
- **Returns**: Array of all companies as JSON

#### getAllTransactions
- **Purpose**: Retrieve complete transaction history
- **Parameters**: None
- **Returns**: Array of all transactions as JSON

### Query Examples

```bash
# Get central bank info
peer chaincode query -C mychannel -n example03 -c '{"Args":["getCenterBank"]}'

# Get specific bank
peer chaincode query -C mychannel -n example03 -c '{"Args":["getBankById","1"]}'

# Get all companies
peer chaincode query -C mychannel -n example03 -c '{"Args":["getAllCompanies"]}'

# Get transaction history
peer chaincode query -C mychannel -n example03 -c '{"Args":["getAllTransactions"]}'
```

## Data Structures

For detailed information about all data structures, see [Example 03 Data Structures](./structures/example03.md).

### Key Structures:
- **CenterBank**: Central currency authority
- **Bank**: Commercial banking entities
- **Company**: Currency-holding organizations
- **Transaction**: Complete audit trail records

## Complete Workflow Examples

### 1. System Setup
```bash
# Initialize the system
peer chaincode instantiate -C mychannel -n example03 -c '{"Args":["init","Central Bank","1000000"]}'

# Create banks
peer chaincode invoke -C mychannel -n example03 -c '{"Args":["createBank","Bank of America"]}'
peer chaincode invoke -C mychannel -n example03 -c '{"Args":["createBank","Wells Fargo"]}'

# Create companies
peer chaincode invoke -C mychannel -n example03 -c '{"Args":["createCompany","Apple Inc"]}'
peer chaincode invoke -C mychannel -n example03 -c '{"Args":["createCompany","Microsoft Corp"]}'
```

### 2. Currency Distribution
```bash
# Central bank issues to commercial banks
peer chaincode invoke -C mychannel -n example03 -c '{"Args":["issueCoinToBank","1","100000"]}'
peer chaincode invoke -C mychannel -n example03 -c '{"Args":["issueCoinToBank","2","150000"]}'

# Banks distribute to companies
peer chaincode invoke -C mychannel -n example03 -c '{"Args":["issueCoinToCp","1","1","25000"]}'
peer chaincode invoke -C mychannel -n example03 -c '{"Args":["issueCoinToCp","2","2","30000"]}'
```

### 3. Inter-Company Transactions
```bash
# Company to company transfers
peer chaincode invoke -C mychannel -n example03 -c '{"Args":["transfer","1","2","5000"]}'

# Verify balances
peer chaincode query -C mychannel -n example03 -c '{"Args":["getCompanyById","1"]}'
peer chaincode query -C mychannel -n example03 -c '{"Args":["getCompanyById","2"]}'
```

### 4. Audit and Reporting
```bash
# View transaction history
peer chaincode query -C mychannel -n example03 -c '{"Args":["getAllTransactions"]}'

# Check system state
peer chaincode query -C mychannel -n example03 -c '{"Args":["getCenterBank"]}'
peer chaincode query -C mychannel -n example03 -c '{"Args":["getAllBanks"]}'
```

## Error Handling

### Common Error Scenarios

| Error | Cause | Solution |
|-------|--------|----------|
| "CenterBank doesn't have enough coins" | Insufficient central bank funds | Reduce issuance amount |
| "Bank doesn't have enough coins" | Bank insufficient balance | Increase bank funding first |
| "Company doesn't have enough coins" | Company insufficient balance | Fund company before transfer |
| "Bank not found" | Invalid bank ID | Use existing bank ID |
| "Company not found" | Invalid company ID | Create company first |

### Validation Rules

1. **Entity Existence**: All referenced entities must exist
2. **Sufficient Funds**: Source entities must have adequate balance
3. **Positive Amounts**: All transfer amounts must be positive
4. **Valid IDs**: Entity IDs must be valid integers
5. **Proper Authorization**: Operations follow hierarchical flow

## Security Features

1. **Immutable Audit Trail**: All transactions permanently recorded
2. **Balance Integrity**: Atomic balance updates prevent inconsistencies
3. **Input Validation**: Comprehensive parameter validation
4. **State Consistency**: Multi-step operations maintain state consistency
5. **Access Patterns**: Enforces proper currency flow hierarchy

## Performance Characteristics

- **Entity Creation**: O(1) complexity
- **Balance Queries**: O(1) for individual entities
- **Transfers**: O(1) for direct transfers
- **Full Queries**: O(n) where n = number of entities/transactions
- **Storage**: Efficient JSON serialization

## Scalability Considerations

### Current Limitations
- Global counters for ID assignment
- Full entity enumeration for "getAll" operations
- No pagination for large result sets

### Recommended Enhancements
- Implement pagination for large queries
- Use composite keys for range queries
- Add indexes for common query patterns
- Implement event-based notifications

## Integration Patterns

### Client Application Integration
1. **Entity Management**: Create and manage banks/companies
2. **Transaction Processing**: Handle currency transfers
3. **Balance Monitoring**: Real-time balance tracking
4. **Audit Reporting**: Transaction history and compliance

### Multi-Channel Deployment
- Deploy same chaincode across multiple channels
- Maintain separate currency systems per channel
- Enable cross-channel currency exchange mechanisms

## Related Documentation
- [Example 01: Basic Key-Value Store](./chaincode_example01.md)
- [Example 02: Asset Transfer](./chaincode_example02.md)
- [Example 04: Education Credentials](./chaincode_example04.md)
- [Data Structures Reference](./structures/example03.md)

---

*This digital currency system demonstrates advanced blockchain application patterns for financial and currency management use cases.*