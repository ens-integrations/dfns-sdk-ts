# Dfns Wallet for [ethers.js v5](https://docs.ethers.org/v5/)

Dfns wallet integration with the popular **ethers.js** library [version 5.x](https://docs.ethers.org/v5/), makes working with Ethereum and other EVM compatible ecosystems as simple and painless as possible.

The `DfnsWallet` uses `generateSignature` to compute signatures using your Dfns managed wallets, for all the transactions created by your `ethers.js` program. Then you need to broadcast these transactions yourself to the corresponding node providers that are either self hosted or by a blockchain provider.

A typical setup routine looks like this,

```typescript
import { DfnsWallet } from '@dfns/lib-ethersjs5'
import { DfnsApiClient } from '@dfns/sdk'
import { AsymmetricKeySigner } from '@dfns/sdk-keysigner'
import { JsonRpcProvider } from '@ethersproject/providers'

const rpcProvider = new JsonRpcProvider(process.env.RPC_PROVIDER_URL!)

const signer = new AsymmetricKeySigner({
  privateKey: process.env.DFNS_PRIVATE_KEY!,
  credId: process.env.DFNS_CRED_ID!,
})

const dfnsClient = new DfnsApiClient({
  orgId: process.env.DFNS_ORG_ID!,
  authToken: process.env.DFNS_AUTH_TOKEN!,
  baseUrl: process.env.DFNS_API_URL!,
  signer,
})

return (
  await DfnsWallet.init({
    walletId: process.env.DFNS_WALLET_ID!,
    dfnsClient,
  })
).connect(rpcProvider)
```

## ENS names

`DfnsWallet` resolves ENS names through the provider you connect. ethers.js v5 has no built-in support for [ENSv2](https://docs.ens.domains/web/ensv2-readiness), so a name can resolve to an outdated address. If you use ENS names, choose the option that fits your program.

**Browser apps and other bundled code** (webpack, Vite, esbuild): use [`@dfns/lib-ethersjs6`](../lib-ethersjs6/) with ethers.js 6.17 or later. Do not use the patch below, because in a bundle it can fail to build, throw on load or have no effect.

**Node.js programs that are not bundled**: install the [ENS patch](https://github.com/ensdomains/ethers-patch) and import it once at the entrypoint of your program,

```typescript
import '@ensdomains/ethers-patch-v5'
```

Node.js cannot `import` the patch from a native ES module. Load its CommonJS build there instead,

```typescript
import { createRequire } from 'node:module'

createRequire(import.meta.url)('@ensdomains/ethers-patch-v5')
```

After installing the patch, run `npm ls @ethersproject/providers` and make sure every entry shows the same version. The patch only changes the copy that `ethers` uses. If your program uses another version, names still resolve the old way and there is no error. To fix that, install the version that `ethers` depends on, for example `@ethersproject/providers@5.8.0` for `ethers` 5.8.0.

The patch also declares TypeScript 5 as a peer dependency. If your project has another version of TypeScript, npm stops with `ERESOLVE`. Add this to your `package.json` to keep your version,

```json
{
  "overrides": {
    "@ensdomains/ethers-patch-v5": {
      "typescript": "$typescript"
    }
  }
}
```

Go checkout the [examples](../../examples/libs/ethersjs/v5/) we have that showcase how you can use ethers.js to start developing dapps with Dfns wallets.
