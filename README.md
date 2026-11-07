# Pantry Cart

A browser-only shopping basket for a fictional pantry. Open `index.html` in a current browser. The project has no installation step or external dependencies.

- Browse six illustrated pantry items.
- Adjust quantities and check the running total in euros.
- Reopen the page to retrieve the basket when browser storage is available.

Pantry Cart is an independent implementation of a general shopping-cart idea. Its code, product names, text and package illustrations were created for this project. [Project that inspired the topic](https://github.com/YildizDikme/Javascript-Shopping-Card).

## Local server and agent connection

Install Node 22 or newer and Git. From this repository run:

```sh
npm ci
npm start
```

Open the loopback URL printed by the command. The runtime is pinned to a specific revision of [Project Agent Bridge](https://github.com/Mert-Oezdemir/project-agent-bridge).

To connect an MCP-compatible agent, run `npm run mcp:config --silent` and add its `mcpServers` entry to your host. Run `npm run doctor` to see local project and account configuration.

Chrome or Edge is needed for agent browser controls. You can set `CHROME` in `.env`, or run `npx playwright install chromium` to install a browser.

Copy `.env.example` to `.env` before adding account settings. Keep `.env` local. Restart the runtime after changing it.
