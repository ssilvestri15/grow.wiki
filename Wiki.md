Welcome to the wiki!

Grow is a decentralized crowdfunding platform built on the Blackhat Blockchain using React for the frontend. The platform allows users to create, contribute to, and manage crowdfunding campaigns in a fully decentralized and transparent manner, leveraging the security and trustlessness of blockchain technology.

## Contents
- [Smart Contract](Smart-Contract)
  - [a](Smart-Contract/a)
  - [b](Smart-Contract/b)
  - [c](Smart-Contract/c)
  - [d](Smart-Contract/d)
- [A](A)
- [B](B)

# Smart Contracts

* [Crowdfunding Factory](https://github.com/ssilvestri15/grow/wiki/Wiki#crowdfunding-factory)
* [Campaign](https://github.com/ssilvestri15/grow/wiki/Campaign)
* NFTFactory
* NFT

## Crowdfunding Factory
## Campaign
The **Campaign** smart contract facilitates decentralized crowdfunding campaigns on the blockchain. Participants can donate funds, receive NFTs as rewards, and, if necessary, obtain refunds at the campaign's conclusion.


### **Data Structures**

#### 1. `DonationSummary`
- **Description:** Summary of donations made by an address.
- **Fields:**
  - `donor (address)`: The donor's address.
  - `totalAmount (uint256)`: Total amount donated.
  - `donations (Donation[])`: List of individual donations.

#### 2. `Donation`
- **Description:** Details of a single donation.
- **Fields:**
  - `donor (address)`: The donor's address.
  - `amount (uint256)`: Amount of the donation.
  - `timestamp (uint256)`: Time of the donation.



### **Public Variables**
- **`title (string)`**: Title of the campaign.
- **`description (string)`**: Description of the campaign.
- **`owner (address)`**: Address of the owner (final recipient of funds).
- **`creator (address)`**: Creator of the contract (campaign manager).
- **`imageBannerUrl (string)`**: URL of the banner image.
- **`imagePosterUrl (string)`**: URL of the poster image.
- **`targetAmount (uint256)`**: Fundraising goal (in Ether).
- **`currentAmount (uint256)`**: Total amount raised so far.
- **`deadline (uint256)`**: Campaign expiration date (timestamp).
- **`startDate (uint256)`**: Campaign start date (timestamp).
- **`nftContract (NFT)`**: NFT contract for creating custom rewards.
- **`donorAddresses (address[])`**: List of donor addresses.



### **Events**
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



### **Constructor**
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



### **Core Functions**

#### **`donate()`**
- **Description:** Allows users to donate Ether to the campaign.
- **Restrictions:** 
  - The amount must be greater than 0.
  - The campaign must still be active.
- **Effects:** 
  - Adds the donated amount to the total raised.
  - Mints an NFT for first-time donors.



#### **`withdrawFunds()`**
- **Description:** Transfers the raised funds to the campaign owner.
- **Restrictions:** 
  - The campaign must have ended.
  - The target amount must have been reached.



#### **`refundAll()`**
- **Description:** Refunds all donors if the target amount was not reached.
- **Restrictions:** 
  - The campaign must have ended.
  - Refund failures are reported for manual retries.



#### **`refund(address donor)`**
- **Description:** Refunds a specific donor.
- **Restrictions:** 
  - The campaign must have ended.
  - The donor must have an unreimbursed amount.



#### **`getUserDonations(address userAddress)`**
- **Description:** Returns all donations made by a specific user.



#### **`getDonorAddresses()`**
- **Description:** Returns a list of donor addresses.



### **Modifiers**
- **`onlyOwner`**: Allows access only to the owner.
- **`onlyCreator`**: Allows access only to the creator.



### **Security**
1. **Usage of `call` for transfers:**  
   - Enhances contract security against gas-related issues.
2. **Deadline verification:**  
   - Withdrawal and refund functions are accessible only after the campaign ends.



### **Additional Notes**
- **NFT Compatibility:**  
  Each new donor receives an NFT as a token of appreciation.
- **Refund Management:**  
  Failed refunds can be manually retried.

## NFTFactory
## NFT
