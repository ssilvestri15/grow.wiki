The **CrowdfundingFactory** contract serves as a factory for creating and managing crowdfunding campaigns. It interacts with the **Campaign** contract for individual campaigns and an **NFTFactory** contract to generate NFTs associated with each campaign.

---

## **Public Variables**
- **`campaignImplementation (Campaign immutable)`**: A base implementation used for creating campaign clones.
- **`nftFactory (NFTFactory)`**: Instance of the NFTFactory contract used for creating campaign-specific NFTs.
- **`campaigns (address[])`**: Array storing addresses of all campaigns created through this factory.

---

## **Events**
- **`CampaignCreated(string title)`**  
  Triggered when a new campaign is successfully created.

---

## **Constructor**
```solidity
constructor() {
    campaignImplementation = new Campaign();
    nftFactory = new NFTFactory();
}
```
- **Description:** Initializes the factory and deploys a **Campaign** implementation and an **NFTFactory** instance.

---

## **Core Functions**

### **`createCampaign()`**
```solidity
function createCampaign(
    string memory _title,
    string memory _description,
    string memory _urlImageBanner,
    string memory _urlImagePoster,
    string memory _nftName,
    string memory _nftSymbol,
    uint256 _target,
    uint256 _duration
) external payable
```
- **Description:** Creates a new crowdfunding campaign and deploys a dedicated NFT contract for it.
- **Parameters:**
  - `_title (string)`: Title of the campaign.
  - `_description (string)`: Description of the campaign (max 1000 characters).
  - `_urlImageBanner (string)`: URL for the banner image.
  - `_urlImagePoster (string)`: URL for the poster image.
  - `_nftName (string)`: Name of the NFT collection for the campaign.
  - `_nftSymbol (string)`: Symbol of the NFT collection.
  - `_target (uint256)`: Fundraising goal (minimum 0.4 Ether).
  - `_duration (uint256)`: Duration of the campaign in days (minimum 1 day).
- **Restrictions:**
  - Requires exactly **0.2 Ether** to create a campaign.
  - Enforces input validation for campaign details and target parameters.
- **Effects:**
  - Deploys a new NFT contract using the **NFTFactory**.
  - Clones the **Campaign** contract and initializes it.
  - Adds the new campaign address to the `campaigns` array.
- **Event Emitted:** `CampaignCreated`.

---

### **`getCampaigns()`**
```solidity
function getCampaigns() external view returns (address[] memory)
```
- **Description:** Retrieves the list of all campaigns created through this factory.

---

### **`withdrawFunds()`**
```solidity
function withdrawFunds(address campaignAddress) external payable
```
- **Description:** Facilitates the withdrawal of funds from a specific campaign.
- **Parameters:**
  - `campaignAddress (address)`: Address of the campaign from which to withdraw funds.
- **Restrictions:**
  - Only the **owner** of the campaign can withdraw funds.
  - Requires exactly **0.2 Ether** to process the withdrawal.
- **Effects:**
  - Invokes the `withdrawFunds` function of the specified campaign.

---

## **Security Considerations**
1. **Campaign Creation Fee:**  
   A fee of 0.2 Ether ensures that campaign creation is intentional and helps avoid spam.
2. **Withdrawals Limited to Owners:**  
   Only the campaign owner can withdraw funds, preventing unauthorized access.
3. **NFT Ownership:**  
   Each campaign has its unique NFT contract managed by the **NFTFactory** for better traceability.

---

## **Additional Notes**
- **NFT Integration:**  
  Each campaign has a unique NFT collection associated with it, created through the **NFTFactory**.
- **Gas Optimization:**  
  The design utilizes contract cloning (EIP-1167) to reduce deployment costs.

