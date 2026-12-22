# first-choice
An after-market marketplace for tech devices like tablets, laptops, mobiles, cameras and any other hardware device that can have a second life.
[README.md](https://github.com/user-attachments/files/36718422/README.md)
# Firstchoice

Firstchoice is an experimental, Back Market-like platform for refurbished goods, built on blockchain and smart contracts.

**Status:** concept stage.

## Participants

| Who | Role |
|---|---|
| Refurbishers | Multiple companies supply refurbished goods |
| Insurers | Offer guarantees based on pre-agreed conditions |
| Retail resellers | Boost sales through their points of sale, with trusted last-mile sales and customer contact |
| Buyers | Purchase with clear conditions and guarantees |

## How it could work

```mermaid
flowchart LR
  R[Refurbisher] -->|lists goods| P[Platform and smart contracts]
  I[Insurer] -->|guarantee terms| P
  S[Reseller] -->|point-of-sale orders| P
  B[Buyer] --> S
  B -->|online order| P
```

## Principles

- Full transparency for all market players
- Agreed rules applied by smart contracts

## About the build

This project is an experiment in building software with an AI-based factory.

## Open questions

- Which blockchain (public or permissioned)?
- What data stays off-chain (personal data in particular)?
- Who verifies the condition of goods and settles disputed claims?
- Which product category comes first?
