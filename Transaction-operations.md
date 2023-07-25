In this page we will discuss the basic operations generally used in cryptocurrency.

# Receiving coins

## Receive tab
By now, your Ferrite Core wallet should have synchronised fully. To receive coins, you will need an wallet address.
Click the receive button as highlighted in the red rectangle below.

![receive go-to](https://user-images.githubusercontent.com/101822992/209718417-c6b8fdea-cad6-4e12-b14a-408cae0e5ac6.PNG)

### Generate wallet address
You will see a new panel. where you can append a label, set a request amount, or leave a message. 
It is not necessary to fill data into the form to generate a wallet address. 

![receiving page v3](https://github.com/koh-gt/ferrite-core/assets/101822992/6ec4412b-8534-4258-92fc-19d496aeb195)


Click the request payment button as highlighted in the red rectangle below to generate a wallet address and its corresponding QR code.

![receiving page v3 sel recieve](https://github.com/koh-gt/ferrite-core/assets/101822992/967ce078-c3cf-41b9-9389-5a6ff667d3bd)

A new dialog box will appear containing the QR code and wallet address.
By default, a SegWit address is generated. The difference between these addresses will be [explained here]()

![fec1q94we84uaw5ksqmskflcl5uuln62mcf2sy4pkj2](https://github.com/koh-gt/ferrite-core/assets/101822992/82ed7dd0-54ac-4c66-965a-1d9df5a6a4eb)

### Share your receiving address
For this guide we will be only using the wallet address, so you can copy the address by clicking the copy address button or highlighting and copying the address manually. 

![request copy](https://user-images.githubusercontent.com/101822992/209720520-9aeb2d19-3e48-4c68-b452-2b81ff341afe.PNG)

If you have closed the dialog box, you can reopen and show the QR code and address by double clicking an entry of the requested payments history.

![receive open](https://user-images.githubusercontent.com/101822992/209720964-333e66e4-fb69-4842-8490-905477c957a3.PNG)

It is more secure to not reuse the same receiving address for each transaction.
> This copied wallet address starting with F is your **public key**. This is safe to share around. 
> Your private key which starts with R is what gives you access to your coins linked to the wallet address. Keep this secret, or you will lose your coins. Do not enter your private keys anywhere on the internet.

This wallet address can then be used to receive Ferrite coins from other people, or for receiving mining rewards.<br>
You can also check the balance of an address from the [block explorer](https://explorer.ferritecoin.org).<br>
Note that MWEB addresses are not visible in the explorer.
For more information on how to send ferrite coins, skip forward to [Sending Coins](https://github.com/koh-gt/ferrite-core/wiki/Transaction-operations#sending-coins).

## Receiving Address types
There are 3 common types of addresses - Legacy (P2PKH), Segwit (P2WPKH/bech32) and MWEB. Legacy-Segwit (P2SH) addresses are not used in Ferrite

| Address type | Name | Format | Advantages | Disadvantages |
|--------------|------|--------|------------|---------------|
| P2PKH<br>Pay to Public Key Hash | Legacy | Starts with `F`, short address.<br>**F**AHeHFb27ogESwGPy6FGFrkC9Zy2UKYMn1 | Good compatibility | |
| P2WPKH/bech32<br>Pay to Witness Public Key Hash | Segwit<br>Segregated Witness | Starts with `fec1q`, lowercase alphanumeric.<br>**fec1q**94we84uaw5ksqmskflcl5uuln62mcf2sy4pkj2| Lower fees | |
| MWEB<br> MimbleWimble | MWEB | Starts with `fecmweb1qq`, long address.<br>**fecmweb1qq**fglvh4uqex2qlp8myfla23yxfgdz2l4zs<br>ma066wnfu24pmzzxk9kqmnh3r20y3254m9xn4m<br>n8wprk4cn6hyczcvk9a5tyuxpr60v0g9uvqmnr3e | Anonymity | Less compatibility<br>Higher fees

#### Generating an MWEB address
To use MWEB on Ferrite it is best to use a version newer than Ferrite Core v3.1.x - [you can download the latest versions here](https://github.com/koh-gt/ferrite-core/releases)
Ensure that the "Generate MWEB address" radio is checked, before clicking on the "Create New Receiving Address" button
![receiving page v3 mweb](https://github.com/koh-gt/ferrite-core/assets/101822992/dcd69eaf-16a3-4c27-935f-3639e911c6d1)

This will generate an MWEB address as shown in the dialog box below.

![fecmweb1qqtwrrsztm87qfm7qlpdtqkfxsqkyedz8pg6qed0rm726q9u8fupdsq4saxs95vvp5dwgd3zh00fl7lnwaxuk365474w9e0ldnzdspfnu4vsp5hrs](https://github.com/koh-gt/ferrite-core/assets/101822992/c3cc66ac-949e-4e17-ad08-cc9d64a10c16)

You may now copy your MWEB address from the Copy Address button in the lower left corner. More details about sharing your receiving address can be [found above](https://github.com/koh-gt/ferrite-core/wiki/Transaction-operations#share-your-receiving-address).

For improved privacy and anonymity, an MWEB address moves coins into the MWEB extension blocks which obfuscates the identity of the receiver.
This is done by multiple techniques such as combining transactions. By protecting the confidentiality of transactions, MWEB serves to improve the fungibility of Ferrite. MWEB was first launched on Litecoin.

# Sending coins

# Mining coins

# Other features
### Expert coin control features

### Configuration file

### Encrypting your wallet
#### MWEB address requires passphrase to generate

### Additional receiving address details

The QR code is intended for mobile phones to scan so that the address does not need to be sent via text message or manually entered.
The wallet address is printed beneath its corresponding QR code.
If you have entered data into the form previously, they will appear inside the payment information when the QR code is scanned. 

![request 2](https://user-images.githubusercontent.com/101822992/209720075-8542a8b3-8376-43c1-8b79-90a8a2ce552d.PNG)

> As observed, since the URI now carries more data such as the amount, label and message, in addition to the coin name and the wallet address, the QR code that encodes this URI string data is noticeably more complex. 
> These data will not be visible to the sender unless the generated QR code is scanned or the URI code is sent. If only the wallet address is sent, no such additional information will be visible by the sender.

### Signing and Verifying

### Multi-custodial wallets