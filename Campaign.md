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
- **`RefundFailed(address indexed donor, uint256 amount, string reason)`**  
  Triggered when a refund to a donor fails.
- **`CampaignClosed(string title)`**  
  Triggered when the campaign is closed.
- **`RefundAllSuccess(address indexed campaignAddress)`**  
  Triggered when all refunds are successfully processed.

---

## **Constructor**
```solidity
constructor(
    string memory _title,
    string memory _description,
    address _owner,
    address _creator,
    string memory _imageBannerUrl,
    string memory _imagePosterUrl,
    uint256 _targetAmount,
    uint256 _duration,
    address _nftContract
)
```
- **Description:** Initializes a new campaign.
- **Parameters:**
  - `_title`: Campaign title.
  - `_description`: Campaign description.
  - `_owner`: Address of the owner.
  - `_creator`: Address of the creator.
  - `_imageBannerUrl`: Banner URL.
  - `_imagePosterUrl`: Poster URL.
  - `_targetAmount`: Campaign target amount.
  - `_duration`: Campaign duration (in days).
  - `_nftContract`: NFT contract address.

---

## **Core Functions**

### **`donate()`**
- **Description:** Allows users to donate Ether to the campaign.
- **Restrictions:** 
  - The amount must be greater than 0.
  - The campaign must still be active.
- **Effects:** 
  - Adds the donated amount to the total raised.
  - Mints an NFT for first-time donors.

---

### **`withdrawFunds()`**
- **Description:** Transfers the raised funds to the campaign owner.
- **Restrictions:** 
  - The campaign must have ended.
  - The target amount must have been reached.
  - Only the creator can call this function.

---

### **`refundBatch(uint256 start, uint256 end)`**
- **Description:** Refunds a batch of donors if the target amount was not reached.
- **Parameters:** 
  - `start (uint256)`: Index of the first donor in the batch.
  - `end (uint256)`: Index of the last donor in the batch.
- **Restrictions:** 
  - The campaign must have ended.
  - Refund failures are reported for manual retries.
  - Only the creator can call this function.
- **Effects:** 
  - Successfully refunds donors within the specified range.

---

### **`getUserDonations(address userAddress)`**
- **Description:** Returns all donations made by a specific user.

---

### **`getDonorAddresses()`**
- **Description:** Returns a list of donor addresses.

---

### **`getNftContract()`**
- **Description:** Returns the address of the associated NFT contract.
- **Restrictions:** 
  - Only accessible by the owner.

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
- **Batch Refunds:**  
  Supports partial refunds via batches to optimize gas usage and handle large donor lists.
- **Manual Refund Management:**  
  Failed refunds can be manually retried.

---
