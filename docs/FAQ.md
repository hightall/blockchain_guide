# Frequently Asked Questions (FAQ)

## General Questions

### Q: What is blockchain chaincode?
**A:** Chaincode is smart contract code that runs on the Hyperledger Fabric blockchain network. It defines the business logic that governs assets and transactions on the blockchain. Think of it as the "rules engine" that determines how data can be created, read, updated, and deleted on the blockchain.

### Q: What programming languages are supported for chaincode?
**A:** The examples in this project use Go (Golang), but Hyperledger Fabric also supports:
- Node.js (JavaScript/TypeScript)
- Java
- Go is recommended for production use due to its performance and strong typing

### Q: What's the difference between chaincode and smart contracts?
**A:** In Hyperledger Fabric, "chaincode" and "smart contracts" are often used interchangeably. Technically, chaincode is the broader term that encompasses the entire deployable unit, while smart contracts are the individual business logic functions within the chaincode.

## Getting Started

### Q: Which chaincode example should I start with?
**A:** Start with **Example 01 (Basic Key-Value Store)** as it covers fundamental concepts:
1. Basic read/write operations
2. Chaincode structure and interfaces
3. Error handling patterns
4. Simple state management

Then progress through the examples in order:
- Example 02: Asset Transfer (two-party transactions)
- Example 03: Digital Currency (multi-party system)
- Example 04: Education Credentials (identity management)
- Example 05: Energy Trading (marketplace patterns)
- Example 06: Express Delivery (logistics tracking)

### Q: Do I need to understand blockchain concepts before using these examples?
**A:** Basic blockchain knowledge is helpful but not required. The examples are designed to teach blockchain development progressively. However, understanding these concepts will help:
- Distributed ledger principles
- Consensus mechanisms
- Cryptographic hashing
- Digital signatures

### Q: What's the minimum system requirement to run these examples?
**A:** 
- **OS**: Linux (Ubuntu 18.04+), macOS, or Windows with WSL2
- **RAM**: 8GB minimum (16GB recommended)
- **Storage**: 50GB free space
- **CPU**: Modern multi-core processor
- **Network**: Stable internet connection

## Technical Questions

### Q: How do I debug chaincode during development?
**A:** Several debugging approaches are available:

1. **Enable debug logging:**
   ```bash
   export FABRIC_LOGGING_SPEC=DEBUG
   export CORE_CHAINCODE_LOGGING_LEVEL=DEBUG
   ```

2. **Use chaincode dev mode:**
   ```bash
   FABRIC_CFG_PATH=../config ./peer node start --peer-chaincodedev=true
   ```

3. **Add logging in your code:**
   ```go
   logger := shim.NewLogger("MyChaincode")
   logger.SetLevel(shim.LogDebug)
   logger.Debugf("Debug message: %s", someVariable)
   ```

4. **Use unit tests with mock stubs:**
   ```go
   stub := shim.NewMockStub("test", new(MyChaincode))
   response := stub.MockInvoke("1", [][]byte{[]byte("function"), []byte("arg")})
   ```

### Q: Why am I getting "endorsement policy failure" errors?
**A:** This typically occurs when:
1. Not enough peers have endorsed the transaction
2. Endorsement policy requirements aren't met
3. Chaincode isn't installed on required peers

**Solutions:**
- Check endorsement policy: `peer lifecycle chaincode querycommitted -C mychannel --name mycc`
- Verify chaincode installation: `peer lifecycle chaincode queryinstalled`
- Ensure all required peers are online and accessible

### Q: How do I handle concurrent access to the same data?
**A:** Hyperledger Fabric uses an optimistic concurrency control model:

1. **Read-Write Sets**: Fabric tracks what data your transaction reads and writes
2. **Validation**: At commit time, Fabric validates that read data hasn't changed
3. **Conflict Resolution**: Conflicting transactions are rejected

**Best Practices:**
```go
// Use version checking for critical updates
func (t *MyChaincode) updateWithVersion(stub shim.ChaincodeStubInterface, key string, newValue string, expectedVersion int) pb.Response {
    // Read current state
    currentBytes, err := stub.GetState(key)
    if err != nil {
        return shim.Error("Failed to read state")
    }
    
    var current MyStruct
    json.Unmarshal(currentBytes, &current)
    
    // Check version
    if current.Version != expectedVersion {
        return shim.Error("Version mismatch - data was modified by another transaction")
    }
    
    // Update with new version
    current.Value = newValue
    current.Version = expectedVersion + 1
    
    // Write back
    updatedBytes, _ := json.Marshal(current)
    stub.PutState(key, updatedBytes)
    
    return shim.Success(nil)
}
```

### Q: How do I query large datasets efficiently?
**A:** Use range queries and pagination:

```go
// Range query with pagination
func (t *MyChaincode) queryLargeDataset(stub shim.ChaincodeStubInterface, startKey, endKey string, pageSize int32, bookmark string) pb.Response {
    iterator, metadata, err := stub.GetStateByRangeWithPagination(startKey, endKey, pageSize, bookmark)
    if err != nil {
        return shim.Error("Failed to get state by range")
    }
    defer iterator.Close()
    
    var results []interface{}
    for iterator.HasNext() {
        record, err := iterator.Next()
        if err != nil {
            return shim.Error("Iterator error")
        }
        
        var data interface{}
        json.Unmarshal(record.Value, &data)
        results = append(results, data)
    }
    
    response := map[string]interface{}{
        "results": results,
        "bookmark": metadata.Bookmark,
        "recordsCount": metadata.FetchedRecordsCount,
    }
    
    responseBytes, _ := json.Marshal(response)
    return shim.Success(responseBytes)
}
```

## Deployment Questions

### Q: How do I deploy chaincode to a production network?
**A:** Production deployment involves several steps:

1. **Package the chaincode:**
   ```bash
   peer lifecycle chaincode package mycc.tar.gz --path ./chaincode --lang golang --label mycc_1.0
   ```

2. **Install on all endorsing peers:**
   ```bash
   peer lifecycle chaincode install mycc.tar.gz
   ```

3. **Approve chaincode definition (each org):**
   ```bash
   peer lifecycle chaincode approveformyorg -o orderer:7050 --channelID mychannel --name mycc --version 1.0 --package-id $PACKAGE_ID --sequence 1
   ```

4. **Commit the chaincode definition:**
   ```bash
   peer lifecycle chaincode commit -o orderer:7050 --channelID mychannel --name mycc --version 1.0 --sequence 1
   ```

### Q: How do I upgrade chaincode in production?
**A:** Chaincode upgrades require:

1. **Package new version:**
   ```bash
   peer lifecycle chaincode package mycc_v2.tar.gz --path ./chaincode --lang golang --label mycc_2.0
   ```

2. **Install new package:**
   ```bash
   peer lifecycle chaincode install mycc_v2.tar.gz
   ```

3. **Approve new definition:**
   ```bash
   peer lifecycle chaincode approveformyorg --channelID mychannel --name mycc --version 2.0 --package-id $NEW_PACKAGE_ID --sequence 2
   ```

4. **Commit new definition:**
   ```bash
   peer lifecycle chaincode commit --channelID mychannel --name mycc --version 2.0 --sequence 2
   ```

### Q: Can I rollback a chaincode upgrade?
**A:** Direct rollback isn't supported. Instead:
1. Deploy the previous version as a new upgrade
2. Use data migration functions if schema changed
3. Implement feature flags for gradual rollouts

## Error Resolution

### Q: "peer: command not found" error
**A:** The Fabric binaries aren't in your PATH. Add them:
```bash
export PATH=$HOME/fabric-samples/bin:$PATH
```

### Q: "Error: chaincode definition for 'mycc' exists, but chaincode is not installed"
**A:** Install the chaincode package on the peer:
```bash
peer lifecycle chaincode install mycc.tar.gz
```

### Q: "Error: transaction evaluation failed: could not launch chaincode"
**A:** Common causes and solutions:
1. **Docker daemon not running**: Start Docker
2. **Chaincode compilation errors**: Check Go syntax and dependencies
3. **Network connectivity issues**: Verify peer connectivity
4. **Insufficient resources**: Check system memory and disk space

### Q: "MVCC_READ_CONFLICT" errors during transactions
**A:** This indicates concurrent modifications. Solutions:
1. Retry the transaction with exponential backoff
2. Implement optimistic locking with version numbers
3. Reduce transaction conflicts by minimizing read sets
4. Use event-driven architectures to reduce contention

## Performance Questions

### Q: How can I improve chaincode performance?
**A:** Several optimization strategies:

1. **Minimize state operations:**
   ```go
   // Bad: Multiple state reads
   val1, _ := stub.GetState("key1")
   val2, _ := stub.GetState("key2")
   
   // Good: Batch operations where possible
   keys := []string{"key1", "key2"}
   values := batchGetState(stub, keys)
   ```

2. **Use efficient data structures:**
   ```go
   // Use composite keys for related data
   key, _ := stub.CreateCompositeKey("user", []string{userID, "profile"})
   ```

3. **Implement caching patterns:**
   ```go
   // Cache frequently accessed data
   cache := make(map[string]interface{})
   if cachedValue, exists := cache[key]; exists {
       return cachedValue
   }
   ```

### Q: What's the maximum transaction size?
**A:** Fabric has configurable limits:
- Default transaction size: ~2MB
- Configurable in channel configuration
- Large data should be stored off-chain with hashes on-chain

### Q: How many transactions per second can Fabric handle?
**A:** Performance depends on:
- Network configuration
- Hardware specifications
- Transaction complexity
- Endorsement policy

Typical ranges: 1,000-10,000 TPS depending on setup.

## Security Questions

### Q: How do I implement access control in chaincode?
**A:** Use the Client Identity library:

```go
import "github.com/hyperledger/fabric/core/chaincode/lib/cid"

func (t *MyChaincode) requireRole(stub shim.ChaincodeStubInterface, requiredRole string) error {
    // Check if client has required role
    hasRole, err := cid.HasOUValue(stub, requiredRole)
    if err != nil {
        return err
    }
    if !hasRole {
        return fmt.Errorf("Access denied: requires role %s", requiredRole)
    }
    return nil
}

// Check client identity
clientID, err := cid.GetID(stub)
mspID, err := cid.GetMSPID(stub)
```

### Q: How do I handle sensitive data in chaincode?
**A:** Several approaches:

1. **Hash sensitive data:**
   ```go
   import "crypto/sha256"
   
   func hashSensitiveData(data string) string {
       hash := sha256.Sum256([]byte(data))
       return fmt.Sprintf("%x", hash)
   }
   ```

2. **Use private data collections:**
   ```json
   {
       "name": "privateDataCollection",
       "policy": "OR('Org1MSP.member', 'Org2MSP.member')",
       "requiredPeerCount": 1,
       "maxPeerCount": 1,
       "blockToLive": 100
   }
   ```

3. **Store data off-chain with references:**
   ```go
   // Store only hash and location
   type DataReference struct {
       Hash     string `json:"hash"`
       Location string `json:"location"`
       Size     int    `json:"size"`
   }
   ```

### Q: How do I validate input data securely?
**A:** Implement comprehensive validation:

```go
func validateInput(args []string) error {
    if len(args) < 2 {
        return errors.New("insufficient arguments")
    }
    
    // Validate format
    if !regexp.MustCompile("^[a-zA-Z0-9]+$").MatchString(args[0]) {
        return errors.New("invalid character in ID")
    }
    
    // Validate range
    if value, err := strconv.Atoi(args[1]); err != nil || value < 0 {
        return errors.New("value must be positive integer")
    }
    
    // Validate length
    if len(args[0]) > 50 {
        return errors.New("ID too long")
    }
    
    return nil
}
```

## Support and Community

### Q: Where can I get help if I'm stuck?
**A:** Several resources are available:

1. **Documentation**: Start with this project's documentation
2. **Hyperledger Fabric Docs**: [https://hyperledger-fabric.readthedocs.io/](https://hyperledger-fabric.readthedocs.io/)
3. **Community Forums**: Hyperledger Discord and mailing lists
4. **Stack Overflow**: Tag questions with `hyperledger-fabric`
5. **GitHub Issues**: Report bugs in the respective repositories

### Q: How can I contribute to this project?
**A:** Contributions are welcome! See [contribute.md](../contribute.md) for guidelines:

1. Fork the repository
2. Create a feature branch
3. Make your changes with tests
4. Submit a pull request
5. Follow code review feedback

### Q: Are there any known limitations or issues?
**A:** Current known limitations:

1. **Global counters**: Examples use simple counters that may not scale
2. **No pagination**: Some queries return all results without pagination
3. **Basic error handling**: Could be more comprehensive
4. **Limited access control**: Most examples don't implement role-based access

Planned improvements are tracked in the project issues.

---

*This FAQ is continuously updated based on community feedback and common questions. If your question isn't answered here, please check the documentation or reach out to the community.*