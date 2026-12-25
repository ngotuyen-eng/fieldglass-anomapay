# Fieldglass

**Who sees what when you pay?** A bilingual, offline lesson for first-time AnomaPay users on BNB Smart Chain. Built for the AnomaPay education and onboarding track of the BNB Privacy Hackathon.

## Quick start

Open `index.html` in a modern browser, or serve this folder as a static site. No installation, backend, account, wallet, API keys or network access is needed for the exercise. Only the two reference links open external sites. The app keeps answers in page memory. Reloading starts over.

## What to try

1. Follow a freelance designer and her collaborator through a deposit, a shielded payment and a withdrawal.
2. Answer the transfer question as a public observer. Then revisit the same payment as the proving service.
3. Switch between Vietnamese and English halfway through. The selected answers remain in place. Read the explanations and use the final score to decide what to revisit.

## Why this approach

Someone reading “private payment” might assume every observer sees the same thing. Fieldglass changes one variable at a time. It keeps the payment fixed while the observer changes, then returns to the public observer as the payment crosses back into a public wallet. A learner can make a mistake without putting assets at risk.

The exercise is a simulation based on the [AnomaPay introduction](https://docs.anoma.net/anoma-pay-introduction), [Privacy Guarantees](https://docs.anoma.net/anoma-pay-privacy-guarantees), and [Security, Compliance, & Trust Model](https://docs.anoma.net/anoma-pay-trust-model). After answering question 2 or 3, a bilingual comparison shows the same fictional internal transfer from two perspectives:

- A public blockchain observer sees Protocol Adapter and forwarder contract interactions; the documented shielded transfer does not expose sender, receiver, token or amount to that observer.
- The proving service temporarily sees the unencrypted witness data sent for that operation: sender, receiver, asset and amount. It sees only the specific witness sent, not all notes.
- The proving service does not have authority to spend for a user. The private key needed to authorize resource consumption remains on the user's device.

This is a documentation-based summary, not a real receipt or actual proof. It does not connect to AnomaPay. These statements concern the documented transaction flow and do not claim complete anonymity; service visibility can change as the product evolves.

## Design and authorship

Single-file HTML, CSS and JavaScript, without external libraries, tracking or remote fonts. Created with AI assistance for research, writing, translation and implementation. The scenario is fictional. This independent educational prototype is not affiliated with Anoma or BNB Chain.
