OrbitDeploy is a CLI tool that lets developers deploy smart contracts across Arbitrum One, Nova, and Orbit chains with a single command. Instead of manually configuring RPCs, gas settings, and verification for each chain, developers run one command and OrbitDeploy handles everything - deployment, verification, and tracking across all target chains.
Telegram

@mg4_lyca

Twitter

@BALASUB099

What innovation or value will your project bring to Arbitrum? What previously unaddressed problems is it solving? Is the project introducing genuinely new mechanisms.

Right now deploying to multiple Arbitrum chains is a mess. You need separate configs, different gas settings, manual verification on each explorer. Most devs just skip Nova and Orbit chains because it's too much friction.
OrbitDeploy solves this by:

Single config file for all Arbitrum ecosystem chains
Auto-detects optimal gas settings per chain
Batch verification on all block explorers
Deployment history tracking so you know what's deployed where No tool currently does this specifically for Arbitrum ecosystem. Hardhat and Foundry support multi-chain but require manual setup for each chain. OrbitDeploy is purpose-built for Arbitrum's multi-chain reality.
What is the current stage of your project.

Idea stage with working prototype scripts. I've built internal deployment scripts for my own projects that handle multi-chain deploys. Grant will fund turning these into a polished, documented CLI tool.

Do you have a target audience? If so, which one.

Yes, two main groups:

Protocol teams deploying across One + Nova + Orbit chains - they waste hours on repetitive deployment tasks
Solo devs and hackathon participants who want to quickly ship on multiple Arbitrum chains without the config headache Secondary audience: Orbit chain teams who want to make their chain easier to deploy to.
