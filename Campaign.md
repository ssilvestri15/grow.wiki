The **Campaign** smart contract facilitates decentralized crowdfunding campaigns on the blockchain. Participants can donate funds, receive NFTs as rewards, and, if necessary, obtain refunds at the campaign's conclusion.

---

## **Data Structures**

### 1. `Donation`
- **Description:** Details of a single donation.
- **Fields:**
  - `amount (uint256)`: Amount of the donation.
  - `timestamp (uint256)`: Time of the donation.

---

## **Public Variables**
- **`title (string)`**: Title of the campaign.
- **`description (string)`**: Description of the campaign.
- **`owner (address)`**: Address of the owner (final recipient of funds).
- **`creator (address)`**: Creator of the contract (campaign manager).
- **`imageBannerUrl (string)`**: URL of the banner image.
- **`imagePosterUrl (string)`**: URL of the poster image.
- **`targetAmount (uint256)`**: Fundraising goal (in Ether).
- **`startDate (uint256)`**: Campaign start date (timestamp).
- **`deadline (uint256)`**: Campaign expiration date (timestamp).
- **`nftContract (NFT)`**: NFT contract for creating custom rewards.

---

## **Events**
- **`Donated(address indexed donor, uint256 amount)`**  
  Triggered when a user donates.
- **`FundsWithdrawn(address indexed owner, uint256 amount)`**  
  Triggered when funds are transferred to the owner.
- **`CampaignClosed(string title)`**  
  Triggered when the campaign is closed.
- **`RefundClaimed(address indexed donor, uint256 amount)`**  
  Triggered when a refund is successfully claimed.

---

## **Constructor**
```solidity
constructor() {
    initialized = false;
    withdrawn = false;
    amountReached = 0;
}
```
- **Description:** Sets initial values for the contract.

---

## **Core Functions**

### **`initialize()`**
```solidity
function initialize(
    string memory _title,
    string memory _description,
    address _owner,
    address _creator,
    string memory _imageBannerUrl,
    string memory _imagePosterUrl,
    uint256 _targetAmount,
    uint256 _duration,
    address _nftContract
) external
```
- **Description:** Initializes a new campaign.
- **Restrictions:**
  - Can only be called once.

---

### **`donate()`**
```solidity
function donate() public payable
```
- **Description:** Allows users to donate Ether to the campaign.
- **Restrictions:**  
  - The amount must be greater than 0.
  - The campaign must still be active.
- **Effects:**  
  - Adds the donated amount to the total raised.
  - Mints an NFT for first-time donors.

---

### **`withdrawFunds()`**
```solidity
function withdrawFunds() external onlyCreator
```
- **Description:** Transfers the raised funds to the campaign owner.
- **Restrictions:**  
  - The campaign must have ended.
  - The target amount must have been reached.
  - Only the creator can call this function.

---

### **`requestRefund()`**
```solidity
function requestRefund() external
```
- **Description:** Allows donors to request refunds if the target was not reached.
- **Restrictions:**  
  - The campaign must have ended.
  - Refunds are only allowed if the goal was not met.
  - Refunds must not have been previously claimed.

---

### **`getUserDonations()`**
```solidity
function getUserDonations(address userAddress) external view returns (Donation[] memory)
```
- **Description:** Returns all donations made by a specific user.

---

### **`getDonorAddresses()`**
```solidity
function getDonorAddresses() external view returns (address[] memory)
```
- **Description:** Returns a list of donor addresses.

---

### **`getNftContract()`**
```solidity
function getNftContract() external view returns (address)
```
- **Description:** Returns the address of the associated NFT contract.

---

## **Modifiers**
- **`onlyOwner`**: Allows access only to the owner.
- **`onlyCreator`**: Allows access only to the creator.

---

## **Security**
1. **Gas-efficient data structures:**  
   - `_donations` and `_donorAddresses` are private to minimize gas usage on external calls.
2. **Usage of `call` for transfers:**  
   - Enhances contract security against gas-related issues.
3. **Deadline verification:**  
   - Withdrawal and refund functions are accessible only after the campaign ends.

---

## **Additional Notes**
- **NFT Compatibility:**  
  Each new donor receives an NFT as a token of appreciation.
- **Clone-Based Deployment:**  
  Campaign contracts are deployed as minimal clones to save gas and improve efficiency.

