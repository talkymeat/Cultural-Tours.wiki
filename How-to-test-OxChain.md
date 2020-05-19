Right now, OxChain is still in its pre-release testing phase - so here is how to run a complete test of the system.

# 1. Prerequisites

To test OxChain you will need:
* [Metamask](https://metamask.io/) installed in your browser of choice, with at least three accounts set up, and a bit more than 15 Eth in one of the accounts. You can run your own private blockchain using [geth](https://geth.ethereum.org/downloads/), or use a [test network](https://docs.ethhub.io/using-ethereum/test-networks/).
* Version 14 of the [OxChain smart contract](https://github.com/AydinAbadi/Identity-Management-Project) pasted into [Remix](http://remix.ethereum.org/)
* `npm` installed on your machine: [`npm`](https://www.npmjs.com/).

# 2. Setup

1. Set up three or more accounts in MetaMask - at least one to be the Client, one to be the Validator, and one to be the Service User. If you wish, you can create multiple accounts in each role, but one for each is enough. Any one of these accounts can be the contract owner, or you can have a separate account for that. All of the accounts should have a little Ether for gas, and the Service User account should have at least an additional 15 Eth. I'm using the Validator account as the contract owner here:

[![Validator, Client, and Service user accounts in MetaMask](https://i.postimg.cc/JnhkhKF4/Metamask1.png)](https://postimg.cc/94vM8PVv)

2. Configure Remix with the Solidity 0.5.1 compiler, with optimisation enabled, and compile the contract:

[![Remix compiler settings](https://i.postimg.cc/qRZC6yfc/Remix1.png)](https://postimg.cc/WFg4QD1t)

3. Make sure MetaMask is logged into the account you wish to use as the contract owner. In the 'Deploy and Run Transactions' tab of Remix, make sure you're in the Injected Web3 environment, then deploy the contract and confirm in MetaMask:

[![Deploy the contract](https://i.postimg.cc/q7tyXnQN/Remix2.png)](https://postimg.cc/SXhnmnB4)

[![Metamask2.png](https://i.postimg.cc/t4vFxDd0/Metamask2.png)](https://postimg.cc/nX7s84wT)

4. Copy the blockchain address of the deployed contract:

[![Copy the blockchain address](https://i.postimg.cc/sX5rW6hw/Remix3.png)](https://postimg.cc/KkcwS5QM)

5. In your preferred text editor, open `OxChain-UI/server/src/config.js` and update the constant `DOMAIN` to the domain name of the blockchain you're using (here, I'm using a local blockchain using `geth`). Make sure to save your changes.

[![config.js](https://i.postimg.cc/hjYTfRwQ/Editor1.png)](https://postimg.cc/KknRHwmm)

6. Open two terminals, and `cd` one into the `local` folder, and the other into the `server` folder.

7. If you haven't done this before, run `npm install` once in each terminal.

8. Run `npm start`, in the terminal for `local`, and if the port it opens is different from 3000, make a note of it. 

9.Do the same in the terminal for `server` - though this time you should expect it to open port 3001, after giving you the following message:

[![npm.png](https://i.postimg.cc/d3dkDJbn/npm.png)](https://postimg.cc/1Vm5j15N)

Enter `Y` and make a note of the port that the second `npm` opens, if it isn't 3001.

10. If the `npm` running in `server` is **not** on port 3001, you will need to change the port number on all the URLs in `OxChain-UI/local/src/config.js`. Make sure to save your changes.

[![local-config-js.png](https://i.postimg.cc/RCNYBMVf/local-config-js.png)](https://postimg.cc/Btfp5fFQ)

# 3. Admin User

1. Make sure Metamask is logged in to the same account that deployed the contract, and go to [http://localhost:3001/#/](http://localhost:3001/#/) - substituting the correct port number for the server `npm` session, if it isn't 3001.

2. Open the **SERVICES** menu, and click **Admin/owner**.

[![Blockchain-Studio1.png](https://i.postimg.cc/7L32n3mD/Blockchain-Studio1.png)](https://postimg.cc/2q5yzBsX)

3. Register the account you wish to use as the client as Client, and confirm the transaction with MetaMask:

[![Blockchain-Studio2.png](https://i.postimg.cc/xdsShCf7/Blockchain-Studio2.png)](https://postimg.cc/8Fr3rTrB)

[![Meta-Mask3.png](https://i.postimg.cc/C1QSBK9D/Meta-Mask3.png)](https://postimg.cc/MMVhgz6K)

4. Click **BACK**, then click **Admin/owner** in the **SERVICES** menu again.

5. Register the account you wish to use as the validator as Validator, and confirm in MetaMask as before.

[![Blockchain-Studio3.png](https://i.postimg.cc/4412fMkv/Blockchain-Studio3.png)](https://postimg.cc/RqNLGg0q)

6. Repeat this process as necessary if you wish to have multiple client and/or validator accounts.

# 4. Client User

1. In MetaMask, switch to the Client account, and go to [http://localhost:3000/#/](http://localhost:3000/#/) (substituting the correct port number if `npm` in `local` **didn't** open port 3000).

2. Click the blue "CLIENT" **START HERE** button.

[![Ox-Chain-Encryptor1.png](https://i.postimg.cc/yxvMrmM2/Ox-Chain-Encryptor1.png)](https://postimg.cc/LggQJ16V)

3. Select 'Age' from the **Type** menu.

[![Ox-Chain-Encryptor2.png](https://i.postimg.cc/LXMFq6kQ/Ox-Chain-Encryptor2.png)](https://postimg.cc/KKQHwbHt)

4. Enter a value for **Age**.

5. Drag a file to act as 'proof of age' into the **Upload Proof of Age** box; in a real deployment of the OxChain system, this would be something like a driver's license, passport, or other recognised proof of age, but for testing purposes you can use anything.

6. Click **NEXT**.

7. On the next screen, click **DOWNLOAD RESULT**. The file you receive is the file the Client would send to the Validator and Service user. 

[![Ox-Chain-Encryptor3.png](https://i.postimg.cc/QC8Lb4yp/Ox-Chain-Encryptor3.png)](https://postimg.cc/ygbr6PBd)

8. You can enter an email address in the **Receiver's Email Address** field, and click **SEND**. In a real deployment, the client can use this to send the downloaded file. This will open a new email to the receiver in your mail client, but it is up to the client to attach the file and write a message. 

9. Click **GO TO REGISTER**. This will open the server page, which will allow you to register the details on the blockchain.

10. The details that you encrypted on the local page will be automatically populated in the form fields of the server page.

[![Blockchain-Studio4.png](https://i.postimg.cc/HsLD8N5m/Blockchain-Studio4.png)](https://postimg.cc/yW2rwvvp)

11. The exception to this is the **Validators** menu. This will list all accounts that have been registered as validators by the contract owner. You must select at least one, but if you have multiple validators, you can select up to 4.

12. Click **SUBMIT**, and confirm the transaction with MetaMask.

[![Meta-Mask4.png](https://i.postimg.cc/yYrqmTXZ/Meta-Mask4.png)](https://postimg.cc/PPZFhY7X)

13. Repeat steps 1-12, but selecting 'Degree' from the **Type** menu. You will need to enter values for **Degree** and **Degree Description**, and provide a file as your **Proof of Degree**.

[![Oxchain-Encryptor4.png](https://i.postimg.cc/cHMyfyXx/Oxchain-Encryptor4.png)](https://postimg.cc/WF3HPyBC)

14. Repeat steps 1-12, but selecting 'License' from the **Type** menu. You will need to enter values for **License**, **License Expiry Date**, and **License Description**, and provide a file as your **Proof of License**.

[![Oxchain-Encryptor5.png](https://i.postimg.cc/XNL6JWrx/Oxchain-Encryptor5.png)](https://postimg.cc/qgN5b9XC)

15. At this point, the local page will have encrypted nine items for you. You can download a record of thie by clicking **DOWNLOAD LOG, 9 ITEMS ENCRYPTED**.

# 5. Validator User

1. Switch to your validator account in MetaMask. If you registered multiple accounts as validators, make sure the one you pick is one which was selected a Step 11 of the Client User process above when encrypting **age**.

2. In your local page tab (the tab should say **OxChain Encryptor**), click **BACK TO HOME**, then the red validator **START HERE** button.

[![Oxchain-Encryptor6.png](https://i.postimg.cc/nrLnXtMN/Oxchain-Encryptor6.png)](https://postimg.cc/JDSfFvNQ)

3. Under **Do you have an RSA key** click **NO**, then click **GENERATE RSA KEY PAIR**. This will download a zip file, `key_pair.zip`.

[![Oxchain-Encryptor7.png](https://i.postimg.cc/Zqrbgc1s/Oxchain-Encryptor7.png)](https://postimg.cc/kVgPRxMW)

4. Open the zip file and drag `private_key.txt` onto the **Private Key** box.

[![Oxchain-Encryptor8.png](https://i.postimg.cc/Nf5gYY3H/Oxchain-Encryptor8.png)](https://postimg.cc/w7YKQKTq)

5. Enter the client's blockchain address in the **Client Address** box and click **NEXT**.

6. On the next page, drag the file from the client, `age_encryption_result.zip`, onto the **UPLOAD ENCRYPTION RESULT .ZIP FILE** box.

[![Oxchain-Encryptor9.png](https://i.postimg.cc/rw4M0jFy/Oxchain-Encryptor9.png)](https://postimg.cc/K1mdCnMC)

7. The page should automatically populate with the correct information. Click **NEXT**.

[![Oxchain-Encryptor10.png](https://i.postimg.cc/xdSYKmcv/Oxchain-Encryptor10.png)](https://postimg.cc/QFSRDHgC)

8. Click **GENERATE ENCRYPTED APPROVAL**. This will populate the form with the correct information, including the validator's RSA-signed approval, and a hash of that signature to be inserted in the contract.

[![Oxchain-Encryptor11.png](https://i.postimg.cc/hGbnMGdH/Oxchain-Encryptor11.png)](https://postimg.cc/TywB3fQ9)

[![Oxchain-Encryptor12.png](https://i.postimg.cc/SsShPpLj/Oxchain-Encryptor12.png)](https://postimg.cc/PLR9L9Rk)

[![Oxchain-Encryptor13.png](https://i.postimg.cc/XJsbSDxL/Oxchain-Encryptor13.png)](https://postimg.cc/N92VRD32)

[![Oxchain-Encryptor14.png](https://i.postimg.cc/HscCRzM0/Oxchain-Encryptor14.png)](https://postimg.cc/qzTYC8jg)

9. Click **DOWNLOAD RESULT**. This should download a file containing the information to send to the Service User.

10. You can again also test the email tool, by entering an email address and clicking **SEND**.

11. Click **GO TO REGISTER**. This will take you to the validator server page.

12. The page will be pre-populated with the correct information. Click **NEXT** to verify that the information provided matches the information the client account inserted in the contract.

[![Blockchain-Studio5.png](https://i.postimg.cc/pr1R81Fr/Blockchain-Studio5.png)](https://postimg.cc/Zv3GzHjz)

13. The next screen will be pre-populated with the hashed signature of the validator's approval. Click **NEXT** to insert this in the contract.

[![Blockchain-Studio6.png](https://i.postimg.cc/HxzpWLWQ/Blockchain-Studio6.png)](https://postimg.cc/gXw9NmZJ)

14. Confirm the transaction with MetaMask

15. Repeat steps 4-14, but using `degree_encryption_result.zip`, and then again with `license_encryption_result.zip`. If you are using multiple accounts registered as validators, make sure that in each case you use an account that was entered in Step 11 of the client process for the relevant information type.

16. The logging function also logs the encryption of validator signatures. You can download the complete log by clicking **DOWNLOAD LOG, 12 ITEMS ENCRYPTED**.

# 6. Service User

1. Switch to your service user account in MetaMask. In fact, any account can act in the service user role, but to confirm this, use an account that is not registered as a client or validator. You should ensure that the Service User account has sufficient funds in Ether to pay the validator. If you are using the same Service User account for Age, Degree, and License, this should be at least 15 Eth.

2. In your local page tab, click **BACK TO HOME**, then the green service user **START HERE** button.

[![Oxchain-Encryptor15.png](https://i.postimg.cc/NFVvL93r/Oxchain-Encryptor15.png)](https://postimg.cc/p5D66TX2)

3. In the next screen, drag the `public_key.txt` file from Step 3 of the validator process into the **Public Key** box.

[![Oxchain-Encryptor16.png](https://i.postimg.cc/wM3d6cGp/Oxchain-Encryptor16.png)](https://postimg.cc/m1xnjM4X)

4. Enter the client's blockchain address in the **Client Address* box and click **NEXT**.

5. Drag `age_encryption_result.zip` onto the **UPLOAD ENCRYPTION RESULT .ZIP FILES FROM CLIENT** box.

6. Drag `age_validation_result.zip` onto the **UPLOAD VALIDATION RESULT .ZIP FILES FROM VALIDATOR** box. These two steps should populate the fields with the correct information. Click **NEXT**.

[![Oxchain-Encryptor17.png](https://i.postimg.cc/Kcs20w1v/Oxchain-Encryptor17.png)](https://postimg.cc/py84T0Qg)

[![Oxchain-Encryptor18.png](https://i.postimg.cc/6pCx5QYy/Oxchain-Encryptor18.png)](https://postimg.cc/HrWh6TGg)

7. On the next page, click **Validation Detail** to confirm that the validator's RSA signature is verified. The **Confirmation** field should say 'Validator's signature IS VERIFIED'.

[![Oxchain-Encryptor19.png](https://i.postimg.cc/m2vGs93v/Oxchain-Encryptor19.png)](https://postimg.cc/GHxfPH5K)

[![Oxchain-Encryptor20.png](https://i.postimg.cc/q7Lfy5fr/Oxchain-Encryptor20.png)](https://postimg.cc/CZz6VJLr)

[![Oxchain-Encryptor21.png](https://i.postimg.cc/tgyQ1HMD/Oxchain-Encryptor21.png)](https://postimg.cc/zydPM45R)

8. Click **GO TO REGISTER**.

9. This will take you to the server page, and again, all the relevant information will be pre-populated. On the first screen, to confirm that the details in `age_encryption_result.zip` are indeed what the client inserted in the contract, click **NEXT**.

[![Blockchain-Studio7.png](https://i.postimg.cc/hjcDqmnD/Blockchain-Studio7.png)](https://postimg.cc/2q9RQV3M)

10. On the next screen, enter the validator's blockchain address in the **Validator's Address** field. The hashed approval will already be populated in the **Encrypted Approval** field. To verify that this matches what the validator inserted in the contract, click **NEXT**

[![Blockchain-Studio8.png](https://i.postimg.cc/7PBxpbW4/Blockchain-Studio8.png)](https://postimg.cc/Lh1KP4SQ)

11. On the next screen, the you will see the amount in Wei that the Service User has to pay to share the cost of confirming the client's age. Multiple service users can repeat this, and the amount to pay will be halved each time. The amount should be 5000000000000000000 Wei (5 Eth). Click **NEXT** to make the payment, and confirm it in MetaMask.

[![Blockchain-Studio9.png](https://i.postimg.cc/8C8kt3nr/Blockchain-Studio9.png)](https://postimg.cc/9Dpjfx2W)

12. Repeat steps 2-11 for Degree and License.

13. You may repeat these steps multiple times with different Service User accounts. Each time, the amount to pay will be halved, and the payment will be split between the original validator, and all the previous Service Users.