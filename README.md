# Anamnesis Reference Client (ARC)

**ARC is not a product. It is a conformance demo.** It exists to prove that the Anamnesis Protocol is a protocol, not a feature of Skuld: any compliant personal-AI can read the same user's encrypted belief graph, and the user's trust boundary is the wallet, not the product operator.

## What ARC does

- Users sign in with the **same Solana wallet** they use in Skuld (or any other Anamnesis producer).
- ARC pulls and decrypts the user's belief graph **client-side**, via `anamnesis-sdk`.
- An LLM (DeepSeek V3.2 reasoning) chats with the user over that decrypted context.
- The ARC server observes **only ciphertext** — there is a debug panel in the operator view that proves this.
- The user can revoke ARC from the Anamnesis audit dashboard; subsequent ARC queries fail by cryptography, not by TOS.

## What ARC is not

- Not a personal-AI product. The chat UI is deliberately minimal. Do not confuse this with Skuld.
- Not a data store. ARC persists no user data locally or on its server beyond what is strictly required to serve a single request.

## Status

Phase 1 Engineering Sprint Day 3 target. Day 1 is scaffold only.

## License

Apache License 2.0. See `LICENSE`.
