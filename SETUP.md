# Grade 2 reviewer walkthrough

Profile: `qvitrn-grade2`. Two pinned officers open the same mint. The constructor stores a supply cap. Domain strings are `qvitrn-g2-*`.

This is not Mode 1 and not Mode 2. Their evidence does not make Grade 2 ready. Nothing here sends a transaction.

Preview contract already deployed: `8d15ef411a2824bb37010c69198bb32af60508b92dfc635edd182ef80faf8a0a`.

## 1. Compile this source

Needs Compact 0.37.0. Verified 2026-12-07: exit 0.

```sh
git clone https://github.com/BikramBiswas786/qvitrn-grade2.git
cd qvitrn-grade2
compact compile --skip-zk contracts/qvitrn-grade2.compact managed/grade2
test -f managed/grade2/contract/index.js && echo COMPILE_OK
```

## 2. Read the live Preview contract

```sh
git clone https://github.com/BikramBiswas786/qvitrn-mode1.git
cd qvitrn-mode1
npm install
npm run compile:grade2
npm run read-preview
npm run check-evidence
```

What `read-preview` is expected to show for this contract: maintenance committee length 0, threshold 1, counter 1. An empty committee cannot sign a verifier-key replacement. That is the authority-lock check, and it is specific to this contract.

`check-evidence` last line, re-checked 2026-12-07: `found 83, missing 0, other-contract 0, unlisted 0`.

## Trust limit a reviewer must not skip

`mint` requires both officers' preimages and both Ed25519 signatures inside one proof. The circuit does not prove that the two officers are separate institutions, or that their secrets were held apart before the proof was built. The party who builds the proof holds both current secrets. That is a trust assumption.

## What this walkthrough does not prove

- No second Grade 2 deployment.
- Not Preprod, not an institutional pilot, not mainnet.
- Two keys are not two independent institutions.
