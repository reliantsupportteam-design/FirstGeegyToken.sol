# # Geegy Token

## Install
npm install
cd frontend && npm install

## Configure
Edit `.env` with:
- Founder address (already set)
- Signer address (already set)
- Private keys
- RPC URLs
- Etherscan key
- Start/end block

## Compile
npx hardhat compile

## Test
npx hardhat test

## Deploy (Sepolia)
npx hardhat run scripts/deploy.js --network sepolia

Copy deployed address into `.env` → CONTRACT_ADDRESS=

## Verify
npx hardhat run scripts/verify.js --network sepolia

## Frontend
cd frontend
echo "VITE_CONTRACT_ADDRESS=0xYOUR_DEPLOYED_ADDRESS" > .env
npm run dev