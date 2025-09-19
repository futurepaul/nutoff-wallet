⚠️ This project is for educational and testing purposes. Use at your own risk.

# Nutoff Wallet

A command-line interface and MCP server interface implementing a Cashu wallet, built with TypeScript, ContextVM, Cashu-ts, and Bun. This wallet allows you to mint, send, receive, and manage eCash tokens. Also thanks to the MCP interface and the nostr transport provided by the ContextVM sdk you can use and manage your wallet remotely

## Features

- **Wallet Management**: Create and manage eCash wallets with persistent state
- **Mint Operations**: Create mint quotes, check their status, and mint eCash proofs
- **Send/Receive**: Send eCash tokens to others and receive tokens from them
- **Lightning Payments**: Pay Lightning invoices using your eCash balance
- **Balance Tracking**: Monitor your wallet balance and pending transactions
- **Environment Configuration**: Customize mint URLs and wallet file locations
- **NWC API Compatibility**: Partial Nostr Wallet Connect (NWC) API support for integration with NWC clients

## Prerequisites

- [Bun](https://bun.sh/) runtime installed
- Node.js compatibility (for some dependencies)

## Installation

1. Clone or download this repository
2. Install dependencies:
   ```bash
   bun install
   ```

## Usage

### Basic Commands

Show help and available commands:

```bash
bun run index.ts
```

Check wallet balance:

```bash
bun run index.ts get-balance
```

### Minting eCash (Simplified)

One-step minting - creates quote, waits for payment, and mints automatically:

```bash
bun run index.ts mint 100
```

### Advanced Minting (Manual Steps)

Create a mint quote for 100 sats:

```bash
bun run index.ts create-mint 100
```

Check the status of a mint quote:

```bash
bun run index.ts check-mint-quote <quote-id>
```

Mint proofs from a paid quote:

```bash
bun run index.ts mint-proofs <quote-id> <amount>
```

### Sending and Receiving

Send eCash to someone:

```bash
bun run index.ts send 50
```

Receive eCash from a token:

```bash
bun run index.ts receive <cashu-token>
```

### Lightning Payments

Pay a Lightning invoice:

```bash
bun run index.ts pay <lightning-invoice>
```

### Wallet Maintenance

Clean up redeemed pending proofs - automatically removes proofs that have been redeemed:

```bash
bun run index.ts clean-pending
```

**Note**: `get-balance` automatically checks and cleans pending proofs!

## Environment Variables

Configure the wallet using environment variables:

- `CASHU_MINT_URL`: The mint URL to use (default: https://testnut.cashu.space)
- `CASHU_WALLET_DB`: Path to the wallet database file (default: ./wallet.sqlite)

### LUD06 Configuration (for Lightning Address / LNURL-pay compatibility)

The `get_info` method returns LUD06-compliant responses for Lightning Address integration:

- `LUD06_CALLBACK`: Callback URL for LNURL-pay requests (default: empty string)
- `LUD06_MAX_SENDABLE`: Maximum amount in millisatoshis (default: 1000000000)
- `LUD06_MIN_SENDABLE`: Minimum amount in millisatoshis (default: 1000)
- `LUD06_METADATA`: Metadata JSON string for LNURL-pay (default: empty array)
- `LUD06_TAG`: LNURL tag (default: "payRequest")

Example:

```bash
CASHU_MINT_URL=https://your-mint.example.com \
LUD06_CALLBACK=https://your-service.com/lnurl-pay/callback \
LUD06_MAX_SENDABLE=1000000000 \
LUD06_MIN_SENDABLE=1000 \
LUD06_METADATA='[["text/plain", "Pay to my Cashu wallet"]]' \
bun run index.ts get-balance
```

See `example.env` for a complete configuration template.

## Wallet Database

The wallet state is persisted in a SQLite database file with the following structure:

- **cashu_mints**: Mint information and metadata
- **cashu_keysets**: Keyset information for each mint
- **cashu_counters**: Spending counters for keysets
- **cashu_proofs**: Your eCash proofs with states (inflight, ready, spent)
- **cashu_mint_quotes**: Mint quotes and their payment status

## Testing

Run the comprehensive test suite:

```bash
bun test
```

Run specific test file:

```bash
bun test wallet.test.ts
```

## NWC API Support

The wallet now supports the full Nostr Wallet Connect (NWC) API specification, making it compatible with NWC clients and tools.

### NWC API Methods

- `get_balance` - Get wallet balance in millisatoshis
- `get_info` - Get wallet information and supported methods
- `make_invoice` - Create Lightning invoices for receiving payments
- `lookup_invoice` - Check invoice status and details
- `pay_invoice` - Pay Lightning invoices

## ContextVM MCP over Nostr

The MCP server (`bun run mcp-server.ts`) exposes the wallet through ContextVM's Nostr transport. If you are not using the SDK, craft Nostr events manually as JSON-RPC 2.0 requests.

### Prerequisites
- Obtain the server hex pubkey derived from `SERVER_PRIVATE_KEY` and share relay URLs (`NOSTR_RELAYS`, defaults to `wss://relay.contextvm.org`).
- Use a standard Nostr secp256k1 keypair (32-byte hex) on the client, publish to the same relays, and tag requests with `["p", "<server_pubkey>"]`.
- For encryption, follow [CEP-4](https://contextvm.org/spec/ceps/cep-4/): serialize the MCP payload as a `kind` 25910 event, encrypt it with NIP-44 to the server pubkey, then embed the ciphertext inside a NIP-59 gift wrap (`kind` 1059). The inline examples below show plaintext 25910 events for clarity, but production deployments SHOULD ship the gift-wrapped form.
- `initialize` is optional—call it if you need the server’s capability manifest, otherwise you can send `tools/call` right away.

### Event Template
```json
{
  "kind": 25910,
  "created_at": 1732137600,
  "pubkey": "<client_pubkey_hex>",
  "tags": [["p", "<server_pubkey_hex>"]],
  "content": "{... JSON-RPC payload ...}",
  "id": "<calculated_id>",
  "sig": "<event_signature>"
}
```
Responses repeat the format with `pubkey` set to the server key and include an `["e", "<request_id>"]` tag to correlate the call.

### initialize
Request payload:
```json
{"jsonrpc":"2.0","id":"init-1","method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"Example Client","version":"0.1.0"}}}
```
Sample response payload:
```json
{"jsonrpc":"2.0","id":"init-1","result":{"protocolVersion":"2025-06-18","serverInfo":{"name":"cashu-wallet","version":"1.0.0"},"capabilities":{"tools":{"cashu-wallet:get_balance":{},"cashu-wallet:pay_invoice":{},"cashu-wallet:make_invoice":{},"cashu-wallet:send_ecash":{},"cashu-wallet:lookup_invoice":{},"cashu-wallet:get_info":{}}}}}
```

### tools/call examples
All tool invocations use the same event envelope and set `method` to `"tools/call"`. You may issue them immediately after authentication or after an `initialize` handshake, depending on your client.

#### get_balance
Request payload:
```json
{"jsonrpc":"2.0","id":"call-1","method":"tools/call","params":{"name":"get_balance","arguments":{}}}
```
Response payload:
```json
{"jsonrpc":"2.0","id":"call-1","result":{"content":[{"type":"text","text":"{\"result_type\":\"get_balance\",\"result\":{\"balance\":42000}}"}]}}
```
`balance` represents total spendable + pending balance in sats.

#### pay_invoice
Request payload:
```json
{"jsonrpc":"2.0","id":"call-2","method":"tools/call","params":{"name":"pay_invoice","arguments":{"invoice":"lnbc1exampleinvoice"}}}
```
Response payload:
```json
{"jsonrpc":"2.0","id":"call-2","result":{"content":[{"type":"text","text":"{\"result_type\":\"pay_invoice\",\"result\":{\"preimage\":\"5f...ae\",\"fees_paid\":200}}"}]}}
```
`preimage` is included once the mint confirms payment; `fees_paid` is denominated in sats.

#### make_invoice
Request payload:
```json
{"jsonrpc":"2.0","id":"call-3","method":"tools/call","params":{"name":"make_invoice","arguments":{"amount":5000,"description":"Top up wallet"}}}
```
Response payload:
```json
{"jsonrpc":"2.0","id":"call-3","result":{"content":[{"type":"text","text":"{\"result_type\":\"make_invoice\",\"result\":{\"type\":\"incoming\",\"state\":\"pending\",\"invoice\":\"lnbc1mintquote\",\"description\":\"Top up wallet\",\"description_hash\":\"\",\"payment_hash\":\"quote_123\",\"amount\":5000,\"created_at\":1732137600,\"expires_at\":1732141200}}"}]}}
```
`payment_hash` maps to the mint quote id you later pass to `lookup_invoice`.

#### send_ecash
Request payload:
```json
{"jsonrpc":"2.0","id":"call-4","method":"tools/call","params":{"name":"send_ecash","arguments":{"amount":1000}}}
```
Response payload:
```json
{"jsonrpc":"2.0","id":"call-4","result":{"content":[{"type":"text","text":"{\"sentAmount\":1000,\"keepAmount\":9000,\"cashuToken\":\"cashuA1B2...\",\"proofCount\":2,\"timestamp\":\"2024-11-20T12:00:00.000Z\"}"}]}}
```
`cashuToken` is a base64 Cashu token string ready to hand to a recipient; `keepAmount` is the leftover balance retained locally.

#### lookup_invoice
Request payload:
```json
{"jsonrpc":"2.0","id":"call-5","method":"tools/call","params":{"name":"lookup_invoice","arguments":{"payment_hash":"quote_123"}}}
```
Response payload:
```json
{"jsonrpc":"2.0","id":"call-5","result":{"content":[{"type":"text","text":"{\"result_type\":\"lookup_invoice\",\"result\":{\"isPaid\":true,\"isIssued\":false,\"payment_hash\":\"quote_123\",\"amount\":5000}}"}]}}
```
`isPaid` reflects whether the Lightning invoice was settled; `isIssued` becomes `true` after proofs are minted and credited.

#### get_info
Request payload:
```json
{"jsonrpc":"2.0","id":"call-6","method":"tools/call","params":{"name":"get_info","arguments":{}}}
```
Response payload:
```json
{"jsonrpc":"2.0","id":"call-6","result":{"content":[{"type":"text","text":"{\"result_type\":\"get_info\",\"result\":{\"callback\":\"https://example.org/lnurl\",\"maxSendable\":1000000000,\"minSendable\":1000,\"metadata\":\"[]\",\"tag\":\"payRequest\"}}"}]}}
```

Verify the server signature on every response event, parse the JSON-RPC payload, then JSON-decode the inner `text` string to recover the domain-specific result. Reuse unique `id` values per request to simplify matching with the correlated `e` tag.

## Example Workflow

1. **Create a new wallet** (automatically created on first use):

   ```bash
   bun run index.ts get-balance
   ```

2. **Mint some eCash** (using simplified one-step process):

   ```bash
   bun run index.ts mint 1000
   # The command will wait for payment and mint automatically
   ```

   Or use the manual process:

   ```bash
   bun run index.ts create-mint 1000
   # Pay the Lightning invoice that is generated
   bun run index.ts check-mint-quote <quote-id>
   bun run index.ts mint-proofs <quote-id> 1000
   ```

3. **Check your balance** (auto-cleans pending proofs):

   ```bash
   bun run index.ts get-balance
   ```

4. **Send eCash to someone**:

   ```bash
   bun run index.ts send 500
   # Share the generated Cashu token with the recipient
   ```

5. **Receive eCash**:

   ```bash
   bun run index.ts receive <cashu-token-from-sender>
   ```

6. **Clean up redeemed proofs** (or let get-balance do it automatically):
   ```bash
   bun run index.ts clean-pending
   ```

## Security Notes

- Keep your wallet database secure and backed up
- The wallet database contains your eCash proofs - treat it like cash
- Test with small amounts first
- Use reputable mints

## Development

The project structure:

- `service.ts` - Wallet service implementation
- `index.ts` - CLI interface for the cashu wallet
- `cli.ts` - CLI implementation of the cashu wallet
- `mcp-server.ts` - MCP interface for the cashu wallet, using ContextVM Nostr Server Transport
- `db.ts` - Database utils for the cashu wallet

## License

This project is for educational and testing purposes. Use at your own risk.
