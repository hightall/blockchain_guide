# Blockchain Chaincode Developer Guide

## Overview

This guide provides comprehensive instructions for developers working with the blockchain chaincode examples. It covers environment setup, development workflows, testing strategies, and deployment procedures.

## Table of Contents

1. [Environment Setup](#environment-setup)
2. [Development Workflow](#development-workflow)
3. [Chaincode Development](#chaincode-development)
4. [Testing Strategies](#testing-strategies)
5. [Deployment Guide](#deployment-guide)
6. [Troubleshooting](#troubleshooting)
7. [Best Practices](#best-practices)

## Environment Setup

### Prerequisites

#### System Requirements
- **Operating System**: Linux (Ubuntu 18.04+), macOS, or Windows with WSL2
- **Memory**: Minimum 8GB RAM (16GB recommended)
- **Storage**: At least 50GB free disk space
- **Network**: Stable internet connection for downloading dependencies

#### Required Software

1. **Go Programming Language**
   ```bash
   # Install Go 1.15 or later
   wget https://golang.org/dl/go1.19.linux-amd64.tar.gz
   sudo tar -C /usr/local -xzf go1.19.linux-amd64.tar.gz
   
   # Add to PATH
   echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
   echo 'export GOPATH=$HOME/go' >> ~/.bashrc
   source ~/.bashrc
   
   # Verify installation
   go version
   ```

2. **Docker and Docker Compose**
   ```bash
   # Install Docker
   curl -fsSL https://get.docker.com -o get-docker.sh
   sh get-docker.sh
   sudo usermod -aG docker $USER
   
   # Install Docker Compose
   sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
   sudo chmod +x /usr/local/bin/docker-compose
   
   # Verify installation
   docker --version
   docker-compose --version
   ```

3. **Node.js and npm** (for client applications)
   ```bash
   # Install Node.js 14.x or later
   curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
   sudo apt-get install -y nodejs
   
   # Verify installation
   node --version
   npm --version
   ```

### Hyperledger Fabric Setup

#### Download Fabric Binaries
```bash
# Create workspace directory
mkdir -p $HOME/fabric-workspace
cd $HOME/fabric-workspace

# Download Fabric binaries and Docker images
curl -sSL https://bit.ly/2ysbOFE | bash -s -- 2.4.7 1.5.2

# Add to PATH
echo 'export PATH=$HOME/fabric-workspace/fabric-samples/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Verify installation
peer version
orderer version
```

#### Network Configuration
```bash
# Navigate to test network
cd fabric-samples/test-network

# Start the test network
./network.sh up createChannel -ca

# Verify network is running
docker ps
```

### IDE Setup

#### Visual Studio Code Configuration
```bash
# Install VS Code
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -o root -g root -m 644 packages.microsoft.gpg /etc/apt/trusted.gpg.d/
sudo sh -c 'echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/trusted.gpg.d/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
sudo apt update
sudo apt install code

# Install recommended extensions
code --install-extension golang.go
code --install-extension ms-vscode.vscode-json
code --install-extension redhat.vscode-yaml
```

#### VS Code Workspace Configuration
Create `.vscode/settings.json`:
```json
{
    "go.toolsManagement.checkForUpdates": "local",
    "go.useLanguageServer": true,
    "go.gopath": "/home/user/go",
    "go.goroot": "/usr/local/go",
    "files.associations": {
        "*.go": "go"
    }
}
```

## Development Workflow

### Project Structure
```
blockchain-project/
├── chaincode/                 # Chaincode source files
│   ├── example01/
│   ├── example02/
│   └── ...
├── client-apps/              # Client applications
│   ├── nodejs/
│   └── web/
├── network/                  # Network configuration
│   ├── docker-compose.yml
│   └── configtx.yaml
├── scripts/                  # Automation scripts
│   ├── deploy.sh
│   └── test.sh
└── docs/                     # Documentation
    └── API_DOCUMENTATION.md
```

### Version Control Setup
```bash
# Initialize git repository
git init
git add .
git commit -m "Initial commit"

# Create .gitignore
cat > .gitignore << EOF
# Binaries
*.exe
*.exe~
*.dll
*.so
*.dylib

# Test binary, built with go test -c
*.test

# Output of the go coverage tool
*.out

# Dependency directories
vendor/
node_modules/

# IDE files
.vscode/
.idea/

# OS files
.DS_Store
Thumbs.db

# Fabric artifacts
*.block
*.tx
*_sk
*-cert.pem
connection-*.json
EOF
```

### Development Environment Variables
```bash
# Create environment file
cat > .env << EOF
# Fabric Configuration
FABRIC_CFG_PATH=/path/to/fabric/config
CORE_PEER_TLS_ENABLED=true
CORE_PEER_LOCALMSPID=Org1MSP
CORE_PEER_TLS_ROOTCERT_FILE=/path/to/tls/ca.crt
CORE_PEER_MSPCONFIGPATH=/path/to/msp
CORE_PEER_ADDRESS=localhost:7051

# Chaincode Configuration
CHAINCODE_NAME=mycc
CHAINCODE_VERSION=1.0
CHANNEL_NAME=mychannel

# Development Settings
GO_ENV=development
LOG_LEVEL=debug
EOF
```

## Chaincode Development

### Creating a New Chaincode

#### 1. Basic Structure
```go
package main

import (
    "encoding/json"
    "fmt"
    "github.com/hyperledger/fabric/core/chaincode/shim"
    pb "github.com/hyperledger/fabric/protos/peer"
)

// MyChaincode implements the chaincode interface
type MyChaincode struct {}

// Init initializes the chaincode
func (t *MyChaincode) Init(stub shim.ChaincodeStubInterface) pb.Response {
    // Initialization logic
    return shim.Success(nil)
}

// Invoke handles all invoke requests
func (t *MyChaincode) Invoke(stub shim.ChaincodeStubInterface) pb.Response {
    function, args := stub.GetFunctionAndParameters()
    
    switch function {
    case "create":
        return t.create(stub, args)
    case "read":
        return t.read(stub, args)
    case "update":
        return t.update(stub, args)
    case "delete":
        return t.delete(stub, args)
    default:
        return shim.Error("Invalid function name")
    }
}

func main() {
    err := shim.Start(new(MyChaincode))
    if err != nil {
        fmt.Printf("Error starting chaincode: %s", err)
    }
}
```

#### 2. Data Structure Definition
```go
// Define your data structures
type Asset struct {
    ID          string `json:"id"`
    Owner       string `json:"owner"`
    Value       int    `json:"value"`
    Created     int64  `json:"created"`
}

// Helper functions
func (a *Asset) ToJSON() ([]byte, error) {
    return json.Marshal(a)
}

func AssetFromJSON(data []byte) (*Asset, error) {
    var asset Asset
    err := json.Unmarshal(data, &asset)
    return &asset, err
}
```

#### 3. State Management Patterns
```go
// Put state with proper error handling
func putState(stub shim.ChaincodeStubInterface, key string, value interface{}) error {
    bytes, err := json.Marshal(value)
    if err != nil {
        return fmt.Errorf("failed to marshal: %v", err)
    }
    
    err = stub.PutState(key, bytes)
    if err != nil {
        return fmt.Errorf("failed to put state: %v", err)
    }
    
    return nil
}

// Get state with proper error handling
func getState(stub shim.ChaincodeStubInterface, key string, result interface{}) error {
    bytes, err := stub.GetState(key)
    if err != nil {
        return fmt.Errorf("failed to get state: %v", err)
    }
    
    if bytes == nil {
        return fmt.Errorf("key not found: %s", key)
    }
    
    err = json.Unmarshal(bytes, result)
    if err != nil {
        return fmt.Errorf("failed to unmarshal: %v", err)
    }
    
    return nil
}
```

### Code Quality Standards

#### 1. Error Handling
```go
// Always validate inputs
func (t *MyChaincode) create(stub shim.ChaincodeStubInterface, args []string) pb.Response {
    if len(args) != 3 {
        return shim.Error("Incorrect number of arguments. Expected 3")
    }
    
    id := args[0]
    if id == "" {
        return shim.Error("ID cannot be empty")
    }
    
    // Additional validation...
    
    return shim.Success(nil)
}
```

#### 2. Logging and Debugging
```go
import "github.com/hyperledger/fabric/core/chaincode/shim"

func (t *MyChaincode) create(stub shim.ChaincodeStubInterface, args []string) pb.Response {
    logger := shim.NewLogger("MyChaincode")
    logger.SetLevel(shim.LogInfo)
    
    logger.Infof("Creating asset with ID: %s", args[0])
    
    // Implementation...
    
    logger.Infof("Successfully created asset")
    return shim.Success(nil)
}
```

#### 3. Access Control
```go
import "github.com/hyperledger/fabric/core/chaincode/lib/cid"

func (t *MyChaincode) requireRole(stub shim.ChaincodeStubInterface, role string) error {
    hasRole, err := cid.HasOUValue(stub, role)
    if err != nil {
        return fmt.Errorf("failed to check role: %v", err)
    }
    
    if !hasRole {
        return fmt.Errorf("access denied: requires role %s", role)
    }
    
    return nil
}
```

## Testing Strategies

### Unit Testing

#### 1. Test Setup
```go
package main

import (
    "testing"
    "github.com/hyperledger/fabric/core/chaincode/shim"
    "github.com/stretchr/testify/assert"
)

func TestMyChaincode_Init(t *testing.T) {
    stub := shim.NewMockStub("MyChaincode", new(MyChaincode))
    
    response := stub.MockInit("1", [][]byte{
        []byte("init"),
        []byte("arg1"),
        []byte("arg2"),
    })
    
    assert.Equal(t, int32(200), response.Status)
}
```

#### 2. Comprehensive Test Suite
```go
func TestMyChaincode_CRUD(t *testing.T) {
    stub := shim.NewMockStub("MyChaincode", new(MyChaincode))
    
    // Test Create
    t.Run("Create", func(t *testing.T) {
        response := stub.MockInvoke("1", [][]byte{
            []byte("create"),
            []byte("asset1"),
            []byte("user1"),
            []byte("100"),
        })
        assert.Equal(t, int32(200), response.Status)
    })
    
    // Test Read
    t.Run("Read", func(t *testing.T) {
        response := stub.MockInvoke("2", [][]byte{
            []byte("read"),
            []byte("asset1"),
        })
        assert.Equal(t, int32(200), response.Status)
        // Validate response payload
    })
    
    // Test Update
    t.Run("Update", func(t *testing.T) {
        response := stub.MockInvoke("3", [][]byte{
            []byte("update"),
            []byte("asset1"),
            []byte("200"),
        })
        assert.Equal(t, int32(200), response.Status)
    })
    
    // Test Delete
    t.Run("Delete", func(t *testing.T) {
        response := stub.MockInvoke("4", [][]byte{
            []byte("delete"),
            []byte("asset1"),
        })
        assert.Equal(t, int32(200), response.Status)
    })
}
```

#### 3. Running Tests
```bash
# Run all tests
go test ./...

# Run tests with coverage
go test -cover ./...

# Generate coverage report
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out -o coverage.html
```

### Integration Testing

#### 1. Network Integration Tests
```bash
#!/bin/bash
# integration-test.sh

set -e

# Start test network
cd fabric-samples/test-network
./network.sh up createChannel -ca

# Package and deploy chaincode
peer lifecycle chaincode package mycc.tar.gz --path ../chaincode --lang golang --label mycc_1.0

peer lifecycle chaincode install mycc.tar.gz

export CC_PACKAGE_ID=$(peer lifecycle chaincode queryinstalled --output json | jq -r '.installed_chaincodes[0].package_id')

peer lifecycle chaincode approveformyorg -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --channelID mychannel --name mycc --version 1.0 --package-id $CC_PACKAGE_ID --sequence 1 --tls --cafile ${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem

peer lifecycle chaincode commit -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --channelID mychannel --name mycc --version 1.0 --sequence 1 --tls --cafile ${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem --peerAddresses localhost:7051 --tlsRootCertFiles ${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt

# Test chaincode invocation
peer chaincode invoke -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile ${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem -C mychannel -n mycc --peerAddresses localhost:7051 --tlsRootCertFiles ${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt -c '{"function":"init","Args":["a","100","b","200"]}'

# Test query
peer chaincode query -C mychannel -n mycc -c '{"Args":["query","a"]}'

echo "Integration tests passed!"
```

## Deployment Guide

### Local Development Deployment

#### 1. Package Chaincode
```bash
# Navigate to chaincode directory
cd chaincode/example01

# Package the chaincode
peer lifecycle chaincode package example01.tar.gz --path . --lang golang --label example01_1.0
```

#### 2. Install and Deploy
```bash
# Install chaincode on peer
peer lifecycle chaincode install example01.tar.gz

# Get package ID
export PACKAGE_ID=$(peer lifecycle chaincode queryinstalled --output json | jq -r '.installed_chaincodes[] | select(.label=="example01_1.0") | .package_id')

# Approve chaincode definition
peer lifecycle chaincode approveformyorg -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile $PWD/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem --channelID mychannel --name example01 --version 1.0 --package-id $PACKAGE_ID --sequence 1

# Commit chaincode definition
peer lifecycle chaincode commit -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile $PWD/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem --channelID mychannel --name example01 --version 1.0 --sequence 1 --peerAddresses localhost:7051 --tlsRootCertFiles $PWD/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
```

### Production Deployment

#### 1. Multi-Organization Setup
```yaml
# docker-compose-prod.yml
version: '2'

services:
  peer0.org1.example.com:
    container_name: peer0.org1.example.com
    image: hyperledger/fabric-peer:2.4.7
    environment:
      - CORE_PEER_ID=peer0.org1.example.com
      - CORE_PEER_ADDRESS=peer0.org1.example.com:7051
      - CORE_PEER_LISTENADDRESS=0.0.0.0:7051
      - CORE_PEER_CHAINCODEADDRESS=peer0.org1.example.com:7052
      - CORE_PEER_CHAINCODELISTENADDRESS=0.0.0.0:7052
      - CORE_PEER_GOSSIP_BOOTSTRAP=peer0.org1.example.com:7051
      - CORE_PEER_GOSSIP_EXTERNALENDPOINT=peer0.org1.example.com:7051
      - CORE_PEER_LOCALMSPID=Org1MSP
      - CORE_VM_ENDPOINT=unix:///host/var/run/docker.sock
      - CORE_VM_DOCKER_HOSTCONFIG_NETWORKMODE=fabric_test
      - FABRIC_LOGGING_SPEC=INFO
      - CORE_PEER_TLS_ENABLED=true
      - CORE_PEER_PROFILE_ENABLED=true
      - CORE_PEER_TLS_CERT_FILE=/etc/hyperledger/fabric/tls/server.crt
      - CORE_PEER_TLS_KEY_FILE=/etc/hyperledger/fabric/tls/server.key
      - CORE_PEER_TLS_ROOTCERT_FILE=/etc/hyperledger/fabric/tls/ca.crt
    volumes:
      - /var/run/:/host/var/run/
      - ./crypto-config/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/msp:/etc/hyperledger/fabric/msp
      - ./crypto-config/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls:/etc/hyperledger/fabric/tls
    ports:
      - 7051:7051
```

#### 2. Monitoring and Logging
```yaml
# Add to docker-compose
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
```

## Troubleshooting

### Common Issues

#### 1. Chaincode Instantiation Failures
```bash
# Check chaincode logs
docker logs dev-peer0.org1.example.com-mycc-1.0

# Check peer logs
docker logs peer0.org1.example.com

# Verify chaincode package
tar -tzf mycc.tar.gz
```

#### 2. Transaction Endorsement Failures
```bash
# Check endorsement policy
peer lifecycle chaincode querycommitted -C mychannel --name mycc

# Verify peer connectivity
peer channel list

# Check MSP configuration
peer node status
```

#### 3. State Database Issues
```bash
# CouchDB health check
curl -X GET http://localhost:5984/_up

# View database contents
curl -X GET http://localhost:5984/mychannel_mycc/_all_docs

# Check chaincode state
peer chaincode query -C mychannel -n mycc -c '{"Args":["getState","key"]}'
```

### Debugging Techniques

#### 1. Enable Debug Logging
```bash
export FABRIC_LOGGING_SPEC=DEBUG
export CORE_CHAINCODE_LOGGING_LEVEL=DEBUG
```

#### 2. Chaincode Development Mode
```bash
# Start peer in dev mode
FABRIC_CFG_PATH=../config ./peer node start --peer-chaincodedev=true

# Start chaincode manually
CORE_CHAINCODE_LOGLEVEL=debug CORE_PEER_TLS_ENABLED=false CORE_CHAINCODE_ID_NAME=mycc:1.0 ./chaincode
```

## Best Practices

### Code Organization
1. **Modular Design**: Separate business logic into modules
2. **Clear Naming**: Use descriptive names for functions and variables
3. **Documentation**: Document all public functions and structures
4. **Error Handling**: Implement comprehensive error handling
5. **Validation**: Validate all inputs thoroughly

### Performance Optimization
1. **Efficient Queries**: Use range queries for large datasets
2. **State Management**: Minimize state reads/writes
3. **Batch Operations**: Group related operations together
4. **Indexing**: Use CouchDB indexes for complex queries

### Security Best Practices
1. **Input Validation**: Never trust user input
2. **Access Control**: Implement proper authorization
3. **Encryption**: Encrypt sensitive data
4. **Audit Trails**: Log all significant operations
5. **Key Management**: Use proper key rotation strategies

### Testing Guidelines
1. **Unit Tests**: Test individual functions in isolation
2. **Integration Tests**: Test complete workflows
3. **Performance Tests**: Test under load conditions
4. **Security Tests**: Test for vulnerabilities
5. **Regression Tests**: Ensure changes don't break existing functionality

---

*This developer guide provides the foundation for building robust and secure blockchain applications using Hyperledger Fabric chaincode.*