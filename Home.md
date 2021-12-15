Welcome to the fabric-rest-sample wiki!

## Playback December 2021

Changes since last playback:

- Transactions are now retried if they fail during endorsement as well as commit
- Submit transactions are added to a job queue instead of using low level redis APIs to track retries
- Clearer separation of fabric code (hopefully!) in index.ts, errors.ts, and fabric.ts

Also:
- [Define best practices for handling errors in chaincode](https://github.com/hyperledger/fabric-samples/issues/543)



Tsdoc comments?