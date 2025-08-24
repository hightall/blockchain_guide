# Chaincode Example 02: Asset Transfer

## Overview

This chaincode implements a two-party asset transfer system, allowing entities to hold and transfer numeric assets between accounts. It demonstrates more complex state management and transaction processing compared to the basic key-value store.

## API Reference

### Core Methods

#### Init
```go
func (t *SimpleChaincode) Init(stub *shim.ChaincodeStub, function string, args []string) ([]byte, error)
```

**Purpose**: Initialize the chaincode with two entities and their initial asset holdings.

**Parameters**:
- `stub`: Chaincode stub interface for blockchain operations
- `function`: Function name (typically "init")
- `args`: Array of 4 arguments:
  - `args[0]`: Name of entity A
  - `args[1]`: Initial asset value for entity A (integer)
  - `args[2]`: Name of entity B
  - `args[3]`: Initial asset value for entity B (integer)

**Returns**: 
- `[]byte`: Empty byte array on success
- `error`: Error if incorrect number of arguments or invalid values

**Example Usage**:
```bash
peer chaincode instantiate -C mychannel -n example02 -c '{"Args":["init","Alice","100","Bob","200"]}'
```

#### Invoke
```go
func (t *SimpleChaincode) Invoke(stub *shim.ChaincodeStub, function string, args []string) ([]byte, error)
```

**Purpose**: Process asset transfer transactions between entities.

**Supported Functions**:
- `delete`: Delete an entity from the ledger
- Default behavior: Transfer assets between two entities

**Parameters**:
- `stub`: Chaincode stub interface
- `function`: Function name or transfer operation
- `args`: Function-specific arguments

**Returns**:
- `[]byte`: Empty byte array on success
- `error`: Error if operation fails

#### Query
```go
func (t *SimpleChaincode) Query(stub *shim.ChaincodeStub, function string, args []string) ([]byte, error)
```

**Purpose**: Query entity balances and information.

**Supported Functions**:
- `query`: Get entity balance and information

**Parameters**:
- `stub`: Chaincode stub interface
- `function`: Must be "query"
- `args`: Array with 1 element (entity name)

**Returns**:
- `[]byte`: Entity balance as bytes
- `error`: Error if entity not found or query fails

### Function Details

#### Asset Transfer (Default Invoke)
```go
// Default behavior when function is not "delete"
func (t *SimpleChaincode) Invoke(stub *shim.ChaincodeStub, function string, args []string) ([]byte, error)
```

**Purpose**: Transfer assets from one entity to another.

**Parameters**:
- `args`: Array with exactly 3 elements:
  - `args[0]`: Source entity name
  - `args[1]`: Destination entity name  
  - `args[2]`: Transfer amount (integer)

**Returns**:
- `[]byte`: Empty byte array on success
- `error`: Error if entities not found or insufficient balance

**Example Usage**:
```bash
peer chaincode invoke -C mychannel -n example02 -c '{"Args":["transfer","Alice","Bob","50"]}'
```

**Implementation Details**:
- Validates that exactly 3 arguments are provided
- Retrieves current balances for both entities
- Checks that source entity has sufficient funds
- Updates both entity balances atomically
- Uses `stub.PutState()` to persist changes

#### delete
```go
func (t *SimpleChaincode) delete(stub *shim.ChaincodeStub, args []string) ([]byte, error)
```

**Purpose**: Remove an entity from the blockchain ledger.

**Parameters**:
- `stub`: Chaincode stub interface
- `args`: Array with exactly 1 element:
  - `args[0]`: Entity name to delete

**Returns**:
- `[]byte`: Empty byte array on success
- `error`: Error if entity not found or deletion fails

**Example Usage**:
```bash
peer chaincode invoke -C mychannel -n example02 -c '{"Args":["delete","Alice"]}'
```

**Implementation Details**:
- Validates that exactly 1 argument is provided
- Uses `stub.DelState()` to remove the entity
- Returns error if deletion operation fails

#### query
```go
func (t *SimpleChaincode) Query(stub *shim.ChaincodeStub, function string, args []string) ([]byte, error)
```

**Purpose**: Retrieve entity balance and information.

**Parameters**:
- `args`: Array with exactly 1 element:
  - `args[0]`: Entity name to query

**Returns**:
- `[]byte`: Raw balance value as bytes
- `error`: Error if entity not found

**Response Format**:
- Success: Raw integer value as bytes
- Error: JSON error message

**Example Usage**:
```bash
peer chaincode query -C mychannel -n example02 -c '{"Args":["query","Alice"]}'
```

**Example Response**:
```json
{"Name":"Alice","Amount":"100"}
```

## Data Model

### Entity Storage
- **Key**: Entity name (string)
- **Value**: Asset balance (integer stored as string)

### State Operations
- `GetState(entityName)`: Retrieve entity balance
- `PutState(entityName, balance)`: Update entity balance  
- `DelState(entityName)`: Delete entity

## Error Handling

The chaincode implements robust error handling:

1. **Argument Validation**: Validates argument count and format
2. **Entity Existence**: Checks if entities exist before operations
3. **Balance Validation**: Ensures sufficient funds for transfers
4. **Integer Parsing**: Validates that balance values are valid integers
5. **State Operation Errors**: Handles blockchain state operation failures

### Common Error Scenarios

| Error | Cause | Solution |
|-------|--------|----------|
| "Incorrect number of arguments" | Wrong argument count | Provide exact number of required arguments |
| "Entity not found" | Querying/transferring to non-existent entity | Initialize entity first |
| "Expecting integer value" | Non-numeric balance | Ensure balance values are integers |
| "Failed to get state" | Blockchain state read error | Check network connectivity |

## Usage Examples

### Complete Workflow

1. **Initialize the system**:
```bash
peer chaincode instantiate -C mychannel -n example02 -c '{"Args":["init","Alice","1000","Bob","500"]}'
```

2. **Query initial balances**:
```bash
peer chaincode query -C mychannel -n example02 -c '{"Args":["query","Alice"]}'
peer chaincode query -C mychannel -n example02 -c '{"Args":["query","Bob"]}'
```

3. **Transfer assets**:
```bash
peer chaincode invoke -C mychannel -n example02 -c '{"Args":["transfer","Alice","Bob","200"]}'
```

4. **Verify transfer**:
```bash
peer chaincode query -C mychannel -n example02 -c '{"Args":["query","Alice"]}'  # Should be 800
peer chaincode query -C mychannel -n example02 -c '{"Args":["query","Bob"]}'    # Should be 700
```

5. **Delete an entity**:
```bash
peer chaincode invoke -C mychannel -n example02 -c '{"Args":["delete","Alice"]}'
```

### Testing Scenarios

#### Successful Operations
```bash
# Initialize with different amounts
peer chaincode instantiate -C mychannel -n example02 -c '{"Args":["init","Company1","5000","Company2","3000"]}'

# Multiple transfers
peer chaincode invoke -C mychannel -n example02 -c '{"Args":["transfer","Company1","Company2","1000"]}'
peer chaincode invoke -C mychannel -n example02 -c '{"Args":["transfer","Company2","Company1","500"]}'

# Query final states
peer chaincode query -C mychannel -n example02 -c '{"Args":["query","Company1"]}'
peer chaincode query -C mychannel -n example02 -c '{"Args":["query","Company2"]}'
```

#### Error Scenarios
```bash
# Insufficient funds
peer chaincode invoke -C mychannel -n example02 -c '{"Args":["transfer","Alice","Bob","10000"]}'

# Transfer to non-existent entity
peer chaincode invoke -C mychannel -n example02 -c '{"Args":["transfer","Alice","NonExistent","100"]}'

# Invalid transfer amount
peer chaincode invoke -C mychannel -n example02 -c '{"Args":["transfer","Alice","Bob","invalid"]}'

# Query non-existent entity
peer chaincode query -C mychannel -n example02 -c '{"Args":["query","NonExistent"]}'
```

## Security Considerations

1. **Input Validation**: All inputs are validated for type and range
2. **Atomic Operations**: Balance updates are performed atomically
3. **Balance Verification**: Transfers check for sufficient funds
4. **Access Control**: No authentication mechanism (all peers can perform operations)
5. **Data Integrity**: All operations are recorded on the immutable ledger

## Performance Characteristics

- **Read Operations**: O(1) for entity lookups
- **Transfer Operations**: O(1) for two-entity transfers
- **Memory Usage**: Minimal storage per entity (name + balance)
- **Network Impact**: Low transaction payload size

## Integration Guidelines

### Prerequisites
- Understanding of chaincode example 01
- Hyperledger Fabric network setup
- Client applications for transaction submission

### Best Practices
1. Initialize entities before attempting transfers
2. Implement client-side balance checking for better UX
3. Use meaningful entity names for easier tracking
4. Monitor transaction success/failure in client applications

## Extension Points

This chaincode can be extended to support:

1. **Multiple Asset Types**: Store different asset types per entity
2. **Access Control**: Add identity-based authorization
3. **Transaction History**: Track transfer history and timestamps
4. **Fees**: Implement transaction fees or commissions
5. **Multi-party Transfers**: Support transfers involving multiple entities

## Related Examples
- [Example 01: Basic Key-Value Store](./chaincode_example01.md) - Foundation concepts
- [Example 03: Digital Currency](./chaincode_example03.md) - Advanced asset management
- [Example 04: Education Credentials](./chaincode_example04.md) - Identity-based operations

---

*This chaincode demonstrates fundamental asset management patterns in blockchain applications.*