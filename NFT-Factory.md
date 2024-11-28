The **NFTFactory** contract provides a robust mechanism for creating and managing unique NFT (Non-Fungible Token) collections. It allows users to dynamically deploy NFT contracts with custom names and symbols, maintaining a centralized registry of created collections.

---
## **Public Variables**
- **`nftContracts (mapping)`**: A mapping that stores addresses of created NFT contracts, using a unique identifier generated from the contract's name and symbol.
---
## **Events**
- **`NFTContractCreated(string name, string symbol)`**  
  Triggered when a new NFT contract is successfully deployed, providing visibility into new collection creation.
---
## **Core Functions**
### **`createNFTContract()`**
```solidity
function createNFTContract(
    string memory name, 
    string memory symbol
) public returns (address)
```
- **Description:** Creates a new NFT contract with a unique name and symbol.
- **Parameters:**
  - `name (string)`: Desired name for the NFT collection.
  - `symbol (string)`: Unique symbol representing the NFT collection.
- **Restrictions:**
  - Prevents creation of duplicate NFT contracts with the same name and symbol.
- **Effects:**
  - Deploys a new NFT contract using the provided name and symbol.
  - Sets the contract creator as the initial owner of the new NFT collection.
  - Stores the new contract's address in the `nftContracts` mapping.
- **Event Emitted:** `NFTContractCreated`.
- **Returns:** Address of the newly created NFT contract.

### **`getNFTContract()`**
```solidity
function getNFTContract(
    string memory name, 
    string memory symbol
) public view returns (address)
```
- **Description:** Retrieves the address of an existing NFT contract.
- **Parameters:**
  - `name (string)`: Name of the NFT collection.
  - `symbol (string)`: Symbol of the NFT collection.
- **Returns:** Address of the existing NFT contract, or zero address if not found.
---
## **Security Considerations**
1. **Unique Contract Prevention:**  
   The contract prevents the creation of duplicate NFT collections with identical names and symbols.
2. **Creator Ownership:**  
   The original creator is automatically set as the owner of the newly deployed NFT contract.
3. **Flexible Collection Management:**  
   Provides a centralized mechanism for tracking and retrieving NFT contract addresses.
---
## **Additional Notes**
- **Dynamic NFT Creation:**  
  Allows for on-the-fly generation of NFT collections without manual deployment.
- **Dependency Management:**  
  Relies on a custom `NFT.sol` contract for the actual NFT implementation.
- **Solidity Version:**  
  Compiled with Solidity 0.8.28, leveraging modern language features.
---
## **Usage Example**
```solidity
// Create a new NFT collection
address artCollection = nftFactory.createNFTContract("MyArtGallery", "ART");

// Retrieve an existing NFT contract address
address existingCollection = nftFactory.getNFTContract("MyArtGallery", "ART");
```
---
## **Potential Improvements**
1. Implement more sophisticated access control for contract creation.
2. Add comprehensive event logging for enhanced tracking.
3. Create methods for managing or retiring existing NFT contracts.
4. Implement a more robust unique identifier generation mechanism.