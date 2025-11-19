# Book Library

## Project Description
The Book Library contract enables users to manage a digital book library on the Stellar blockchain. It allows adding books with unique IDs and titles, and retrieving book information when needed. This creates a permanent, tamper-proof catalog of books that can be accessed and verified by anyone. The blockchain-based storage ensures that book records cannot be lost or accidentally deleted, making it ideal for maintaining important library collections.

This contract is perfect for libraries, educational institutions, book clubs, or personal collections that require permanent record-keeping. The decentralized nature means that the library catalog is not dependent on any single server or organization, ensuring long-term preservation of bibliographic data. The contract can be extended to include additional metadata such as authors, publication dates, ISBNs, and more.

**Key Benefits:**
- **Permanent Storage**: Book records are stored permanently on the blockchain
- **Tamper-Proof**: Catalog entries cannot be altered or deleted once added
- **Public Access**: Anyone can verify and access the library catalog
- **Decentralized**: No single point of failure or central authority
- **Cost-Effective**: Low storage costs for maintaining large catalogs
- **Verifiable**: All entries can be cryptographically verified

![Contract Explorer](img/contract-explorer.png)

**Contract Address:** `CDT666T5OL7FWXO5TXQFT3EUFLBOHSHYAVSMBNXL3IVLXRVRMIY4WVIJ`

**View on Stellar Expert:** [https://stellar.expert/explorer/testnet/contract/CDT666T5OL7FWXO5TXQFT3EUFLBOHSHYAVSMBNXL3IVLXRVRMIY4WVIJ](https://stellar.expert/explorer/testnet/contract/CDT666T5OL7FWXO5TXQFT3EUFLBOHSHYAVSMBNXL3IVLXRVRMIY4WVIJ)

## Features
- Simple getter function to retrieve book information
- Simple setter function to add books to the library
- Basic storage model using book ID to title mapping
- Minimal, gas-efficient logic

## Functions
- `add_book(book_id, title)` - Adds a book with the given ID and title to the library
- `get_book(book_id)` - Returns the title of the book with the given ID

## Building the Contract

To build use:
```bash
stellar contract build
```

## Deploy to Testnet
Run:

```bash
stellar contract deploy \
  --wasm target/wasm32v1-none/release/project-3.wasm \
  --source-account alice \
  --network testnet \
  --alias project-3
```


