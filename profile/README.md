<p align="center">
  <a href="https://www.thewalletcrew.io/en"><img src="https://raw.githubusercontent.com/TheWalletCrew/.github/main/profile/images/banner.png" width="100%" alt="The Wallet Crew: loyalty cards, tickets and gift cards in Apple Wallet and Google Wallet, shown on three phones"></a>
</p>

<p align="center">
  <a href="https://docs.thewalletcrew.io"><b>Documentation</b></a> &nbsp;&nbsp;
  <a href="https://docs.thewalletcrew.io/api-reference"><b>API reference</b></a> &nbsp;&nbsp;
  <a href="https://docs.thewalletcrew.io/connectors/model-context-protocol-mcp"><b>MCP server</b></a> &nbsp;&nbsp;
  <a href="https://www.thewalletcrew.io/en/contact"><b>Talk to us</b></a>
</p>

The Wallet Crew puts loyalty cards, event tickets and gift cards in the wallet people already have on their phone. No extra app to install, and the pass updates by itself when something changes.

<p align="center">
  <a href="https://www.thewalletcrew.io/en/use-cases/digital-loyalty-card"><img src="https://raw.githubusercontent.com/TheWalletCrew/.github/main/profile/images/loyalty-cards.png" width="32%" alt="Loyalty card in Apple Wallet with points and tier"></a>
  <a href="https://www.thewalletcrew.io/en/use-cases/digital-tickets"><img src="https://raw.githubusercontent.com/TheWalletCrew/.github/main/profile/images/event-tickets.png" width="32%" alt="Event ticket in Apple Wallet with gate, section, row and seat"></a>
  <a href="https://www.thewalletcrew.io/en/use-cases/digital-gift-card"><img src="https://raw.githubusercontent.com/TheWalletCrew/.github/main/profile/images/gift-cards.png" width="32%" alt="Gift card in Apple Wallet with its balance"></a>
</p>

## Ask your assistant for a pass

Connect Claude, ChatGPT, Microsoft Copilot or VS Code to our MCP server. You see a preview, and nothing changes until you confirm.

<img src="https://raw.githubusercontent.com/TheWalletCrew/.github/main/profile/images/ask-your-assistant.gif" width="100%" alt="Example conversation: the assistant shows a loyalty card preview, creates it, then moves the member from Silver to Gold after confirmation">

In Claude Code, for example:

```bash
# Create and manage passes (needs an account)
claude mcp add --transport http thewalletcrew https://api.thewalletcrew.io/api/mcp

# Search our documentation (no account needed)
claude mcp add --transport http thewalletcrew-docs https://docs.thewalletcrew.io/~gitbook/mcp
```

Other assistants are covered in the [MCP guide](https://docs.thewalletcrew.io/connectors/model-context-protocol-mcp). Our plugin and skills are in [toolkit](https://github.com/TheWalletCrew/toolkit).

## Connected to the tools you already use

<img src="https://raw.githubusercontent.com/TheWalletCrew/.github/main/profile/images/how-it-works.png" width="100%" alt="CRM, point of sale, ticketing and gift card systems feed The Wallet Crew, which builds the pass on the phone">

## Design without code, or build with the API

<img src="https://raw.githubusercontent.com/TheWalletCrew/.github/main/profile/images/pass-editor.jpg" width="100%" alt="The pass editor in The Wallet Crew console, with a live phone preview">

| You want to | Start here |
| --- | --- |
| Issue passes from your own backend | [API reference](https://docs.thewalletcrew.io/api-reference) |
| Work with passes from an AI assistant | [MCP guide](https://docs.thewalletcrew.io/connectors/model-context-protocol-mcp) |
| Connect a CRM, till or ticketing system | [Integrations](https://www.thewalletcrew.io/en/integrations) |
| Offer wallet passes in your own product | [White label](https://www.thewalletcrew.io/en/use-cases/white-label-platform) |
| Get help as a customer | [Support](https://support.thewalletcrew.io) |

<sub>Brands and people shown in the images are invented.</sub>
