# Fibuchat for sevdesk

Connect Claude to your sevdesk bookkeeping through Fibuchat. You can look up invoices and vouchers, inspect existing payments, and analyze open receivables and recorded expenses. The bundled sevdesk analysis skill helps Claude select the right tool and explain the scope and limits of its results.

## Connect

You need a Fibuchat account and a sevdesk account with API access. Connect sevdesk on the Fibuchat account page, then enable the plugin in Claude and authorize the Fibuchat connector in your browser. The connector uses OAuth with the hosted MCP server at `https://fibuchat.de/mcp/sevdesk`. You can manage the access mode and revoke access in your Fibuchat account.

## Data handling

Claude receives the sevdesk data needed to answer your request. If you enable read and write access in Fibuchat, Claude can also request supported bookkeeping changes on your instructions. The plugin does not run local programs or ask for your sevdesk API token in chat.

[Website](https://fibuchat.de/) · [Privacy policy](https://fibuchat.de/datenschutz) · [Support](mailto:info@fibuchat.de)

## License

The files in this plugin repository are available under the [MIT License](LICENSE).
