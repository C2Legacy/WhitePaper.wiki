## Legacy Secure Data Store 
We believe it’s important to have a standard trust¬less implementation by which we can encrypt, store, unencrypted and display securely legal data/metadata for clients in the ecosystem.

The intention of this functionality is to allow a way for clients (Wallets) to create a web-based experience for setting up a will and assign benefactors that will inherit your cryptocurrency when you pass.  

Basic setup/review Use Case/ User experience:
1.	Setup a Will Main Account (Wallet private key / public key pair)
2.	We believe it’s important to have a standard trust¬less implementation by which we can encrypt, store, unencrypted and display securely legal data/verify identity with third party public interface integration (TBD)
3.	Perform data entry to describe Crypto assets 
4.	Perform linkage with prequalified and identified Benefactors on the chain
5.	Notification and acceptance transitions performed on chain 
6.	Move “will” main record to full active status meaning all instructions and benefactors confirmed
7.	Annual review trigger

Types of metadata stored encrypted on-chain will include personal credit related Metadata:
•	Legal Name  
•	CTN / Phone Number 
•	Hardware wallet identifiers 
•	Wallet Public Keys
•	Distribution instructions (dairy field or text field)
•	Distribution percentage (decimal) 
•	Currency symbol (varchar)
•	Third party identity verification ID 
•	Create date
•	Modified date 
•	Last verified date

## Legacy Execution & Transfer 
The key value proposition for the C2Legacy service is to safely distribute the cryptocurrency assets to your loved ones after you pass. This is achieved by a strait forward sequence of events. 
Death event Use Case/ User experience:
1.	One Benefactor makes claim 
2.	Third party verification of death by public interface integration (TBD)
3.	If verified a smart contract moves Will Main record moves to executed status 
4.	All benefactors are notified (will see status change upon next client login) 
5.	Unlock secure meta data access to each benefactor as appropriate (executed by Smart contract)
6.	Disable Will Main account and archive (executed by Smart contract)
