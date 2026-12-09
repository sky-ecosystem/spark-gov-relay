# 🏛️⚡️ Spark Gov Relay 🏛️⚡️
This repository contains infrastructure necessary to process cross-chain execution of governance proposals.

The codebase uses [Foundry](https://github.com/foundry-rs/foundry) as the development framework. In order to run tests, deploy contracts, or perform other operations, use standard [Foundry](https://github.com/foundry-rs/foundry) commands.

## ⚙️ Components
### 🚦 Executors
Executors serve as admins of the bridged domain instances of the protocol. <br>They are responsible for storying the queue of proposals passed from the host domain governance and their execution. <br> They manage bridged domain protocol instance using standard payload pattern.

#### Cancellation
`cancel(id)` is callable by `GUARDIAN_ROLE` and cancels every unexecuted actions set with id `≤ id`.
- **The guardian is trusted not to misbehave.** A single guardian can cancel the whole pending queue in one call and keep canceling new actions sets, freezing remote governance. Revoking the role requires a proposal to execute, which the same guardian can cancel. The guardian cannot execute or alter actions sets.
- **Actions set ids follow the order of arrival on the bridged domain, not the order of dispatch.** Some bridges do not guarantee ordering, so pick the id to cancel from the on-chain queue. Every pending actions set below that id is canceled too and has to be re-sent.
- **Cancellation needs a non-zero `delay` to be meaningful.** With `delay = 0` an actions set can be executed as soon as it is queued, so canceling it is a race against whoever calls `execute` first and cannot be relied on.
- **Increasing `gracePeriod` can revive expired actions sets.** `gracePeriod` is read live, so an expired actions set becomes executable again after `updateGracePeriod` increases it. Canceling it prevents this.
- **No guardian exists by default.** The deploy scripts do not grant `GUARDIAN_ROLE`, so nothing can be canceled until it is granted through a proposal.
## ✍️ Architecture Diagram
![Architecture Diagram](/diagram.png)
## 🤝 Contribution Guidelines
In order to add governance relay infrastructure for a new domain, perform the following steps:
1. Go to [XChain Helpers](https://github.com/sky-ecosystem/xchain-helpers) repository and complete the process for adding a new domain.
2. Add a new test file for your domain to the `/test` directory. Inherit `CrosschainTestBase` and add tests specific to your domain to the test suite. All of the tests have to pass. Follow linting and naming convention used in other test files.
3. Use proper labeling for your open PR (always set adequate priority and status)
4. Get an approving review from at least one of three designated reviewers - **@hexonaut**, **@lucas-manuel** or **@barrutko**
5. Enjoy governance messages being passed through the bridge to your domain! 🎉
