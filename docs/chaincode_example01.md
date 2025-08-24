# Chaincode Example 01: Basic Key-Value Store

## Overview

This chaincode provides a simple key-value store implementation, demonstrating the basic operations of reading and writing data to the blockchain ledger. It serves as an introduction to Hyperledger Fabric chaincode development.

## API Reference

### Core Methods

#### Init
```go
func (t *SimpleChaincode) Init(stub *shim.ChaincodeStub, function string, args []string) ([]byte, error)
```

**Purpose**: Initialize the chaincode with a hello_world key-value pair.

**Parameters**:
- `stub`: Chaincode stub interface for blockchain operations
- `function`: Function name (typically "init")
- `args`: Array of arguments, expects exactly 1 argument (initial value)

**Returns**: 
- `[]byte`: Empty byte array on success
- `error`: Error if incorrect number of arguments or state write fails

**Example Usage**:
```bash
peer chaincode instantiate -C mychannel -n example01 -c '{"Args":["init","Hello World"]}'
```

#### Invoke
```go
func (t *SimpleChaincode) Invoke(stub *shim.ChaincodeStub, function string, args []string) ([]byte, error)
```

**Purpose**: Route invoke requests to appropriate handler functions.

**Supported Functions**:
- `init`: Re-initialize the chaincode
- `write`: Write a key-value pair to the ledger

**Parameters**:
- `stub`: Chaincode stub interface
- `function`: Function name to execute
- `args`: Function-specific arguments

**Returns**:
- `[]byte`: Function-specific return data
- `error`: Error if function not found or execution fails

#### Query
```go
func (t *SimpleChaincode) Query(stub *shim.ChaincodeStub, function string, args []string) ([]byte, error)
```

**Purpose**: Handle read-only query operations.

**Supported Functions**:
- `read`: Read a value by key from the ledger

**Parameters**:
- `stub`: Chaincode stub interface
- `function`: Query function name
- `args`: Function arguments

**Returns**:
- `[]byte`: Retrieved value as bytes
- `error`: Error if function not found or query fails

### Function Details

#### write
```go
func (t *SimpleChaincode) write(stub *shim.ChaincodeStub, args []string) ([]byte, error)
```

**Purpose**: Write a key-value pair to the blockchain ledger.

**Parameters**:
- `stub`: Chaincode stub interface
- `args`: Array with exactly 2 elements:
  - `args[0]`: Key (string)
  - `args[1]`: Value (string)

**Returns**:
- `[]byte`: Empty byte array on success
- `error`: Error if incorrect arguments or write operation fails

**Example Usage**:
```bash
peer chaincode invoke -C mychannel -n example01 -c '{"Args":["write","mykey","myvalue"]}'
```

**Implementation Details**:
- Validates that exactly 2 arguments are provided
- Uses `stub.PutState()` to write the key-value pair
- Returns error if the write operation fails

#### read
```go
func (t *SimpleChaincode) read(stub *shim.ChaincodeStub, args []string) ([]byte, error)
```

**Purpose**: Read a value by key from the blockchain ledger.

**Parameters**:
- `stub`: Chaincode stub interface
- `args`: Array with exactly 1 element:
  - `args[0]`: Key to retrieve

**Returns**:
- `[]byte`: Value associated with the key
- `error`: Error if key not found or read operation fails

**Example Usage**:
```bash
peer chaincode query -C mychannel -n example01 -c '{"Args":["read","mykey"]}'
```

**Implementation Details**:
- Validates that exactly 1 argument is provided
- Uses `stub.GetState()` to retrieve the value
- Returns JSON error response if key is not found
- Returns the raw value bytes on success

## Error Handling

The chaincode implements comprehensive error handling:

1. **Argument Validation**: All functions validate the number and format of input arguments
2. **State Operation Errors**: Proper error handling for blockchain state operations
3. **JSON Error Responses**: Structured error responses for query operations

## Usage Examples

### Complete Workflow

1. **Initialize the chaincode**:
```bash
peer chaincode instantiate -C mychannel -n example01 -c '{"Args":["init","Initial Value"]}'
```

2. **Write a new key-value pair**:
```bash
peer chaincode invoke -C mychannel -n example01 -c '{"Args":["write","user123","John Doe"]}'
```

3. **Read the value**:
```bash
peer chaincode query -C mychannel -n example01 -c '{"Args":["read","user123"]}'
```

4. **Update an existing value**:
```bash
peer chaincode invoke -C mychannel -n example01 -c '{"Args":["write","user123","Jane Doe"]}'
```

### Testing Scenarios

#### Successful Operations
```bash
# Test initialization
peer chaincode invoke -C mychannel -n example01 -c '{"Args":["init","test_value"]}'

# Test write operation
peer chaincode invoke -C mychannel -n example01 -c '{"Args":["write","test_key","test_data"]}'

# Test read operation
peer chaincode query -C mychannel -n example01 -c '{"Args":["read","test_key"]}'
```

#### Error Scenarios
```bash
# Test invalid arguments for write (missing value)
peer chaincode invoke -C mychannel -n example01 -c '{"Args":["write","test_key"]}'

# Test reading non-existent key
peer chaincode query -C mychannel -n example01 -c '{"Args":["read","nonexistent_key"]}'

# Test invalid function
peer chaincode invoke -C mychannel -n example01 -c '{"Args":["invalid_function"]}'
```

## Security Considerations

1. **Input Validation**: The chaincode validates all input parameters before processing
2. **Access Control**: This basic example doesn't implement access control (all peers can read/write)
3. **Data Integrity**: All operations are recorded on the immutable blockchain ledger

## Performance Notes

- **Read Operations**: O(1) complexity for key lookups
- **Write Operations**: O(1) complexity for single key writes
- **State Storage**: Keys and values are stored directly without compression

## Integration Guidelines

### Prerequisites
- Hyperledger Fabric network setup
- Go development environment
- Proper chaincode packaging and deployment

### Deployment Steps
1. Package the chaincode
2. Install on all endorsing peers
3. Instantiate on the channel
4. Test basic operations

## Related Examples
- [Example 02: Asset Transfer](./chaincode_example02.md) - Builds on basic operations
- [Example 03: Digital Currency](./chaincode_example03.md) - More complex state management

---

*This chaincode serves as the foundation for understanding Hyperledger Fabric development patterns.*