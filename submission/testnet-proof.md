# QDay Radar — QoreChain testnet proof (qorechain-diana, EVM chain 9800)

Deployed 30 Nov 2026, 10:33 (Europe/Warsaw). In the explorer, switch to **Testnet**.

- QDayRadar contract: `0xd2517279D60AF0A317059345cAF3E12D2aFbEd6b`
  - https://explore.qore.network/address/0xd2517279D60AF0A317059345cAF3E12D2aFbEd6b
- Deployer / attester: `0xD0FaB2667Be5B435c1D7Ea7010658a3621153d53` (`qor16ratyenmuk6rtswhafcpqev2xcs3202n9wsw3m`)
  - https://explore.qore.network/address/0xD0FaB2667Be5B435c1D7Ea7010658a3621153d53
  - https://explore.qore.network/address/qor16ratyenmuk6rtswhafcpqev2xcs3202n9wsw3m
- ML-DSA-87 key registration (native tx): `1A5ED9AF3B3E0173C2F8E3593CB5C4AB6BE035A99FB84290804B5DD342E2976D`
  - https://explore.qore.network/tx/1A5ED9AF3B3E0173C2F8E3593CB5C4AB6BE035A99FB84290804B5DD342E2976D
- Hybrid-signed (secp256k1 + ML-DSA-87) window tx (before deploy): `503EE3E9798814CAE509B32342C0768B31C5AD1DB00DFB0939060557F6DD8FBA`
  - https://explore.qore.network/tx/503EE3E9798814CAE509B32342C0768B31C5AD1DB00DFB0939060557F6DD8FBA
- Contract create tx: `0x19fd82a4fd385a35c6f3648a321085de0feb0a589eea38c9f45d6dda3b846300` (block 11021009, status success)
  - https://explore.qore.network/tx/0x19fd82a4fd385a35c6f3648a321085de0feb0a589eea38c9f45d6dda3b846300
- setAttester tx: `0x4ba0520e73b6f92d6604ef0e893367059aaba60d836956f7b16cbf82d2826eea` (block 11021010, status success)
  - https://explore.qore.network/tx/0x4ba0520e73b6f92d6604ef0e893367059aaba60d836956f7b16cbf82d2826eea
- Hybrid-signed window tx (before attest): `CA20FB34BE83C30515F10C082B01B6667DD1E8A1EC3A1FD50B749B7821DD736C`
  - https://explore.qore.network/tx/CA20FB34BE83C30515F10C082B01B6667DD1E8A1EC3A1FD50B749B7821DD736C
- attestScan tx (vitalik.eth `0xd8dA…6045`, risk 3): `0x14f41eb7fb11716807742308a54a7994921f794901eae76daf4f573f53704934` (block 11021020, status success)
  - https://explore.qore.network/tx/0x14f41eb7fb11716807742308a54a7994921f794901eae76daf4f573f53704934
- Live app (registry now reads this contract): https://qday-radar.merjkerm.workers.dev
  - `/api/registry` → deployed=true, scans=1, migrations=0
- Full log: submission/testnet-run.log
