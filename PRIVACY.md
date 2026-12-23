# Privacy: what leaves your machine

Madstack runs on your own machine and stores its data in your own PostgreSQL database. It has **no telemetry**,
no analytics and no account with us; the people who make Madstack do not receive your data or know that you
run it.

Madstack only connects to other services when you set up a feature that needs them:

| Feature | Where it connects | What is sent |
|---|---|---|
| AI queries (off unless a provider is chosen in Settings, Integrations, AI, or `ANTHROPIC_API_KEY` is set) | The AI provider you choose: the Anthropic API, OpenAI, Ollama at the address you set, or the OpenAI-compatible endpoint whose address you set (for example a gateway in front of a model on your own network). **A cloud provider (Anthropic, OpenAI, or an endpoint on the internet) receives the question and the data below. A local one (an endpoint on your own machine or network, such as Ollama directly or behind a gateway) receives the same, but nothing leaves your network.** Madstack never decides this by itself: the provider you choose is where it goes, and *Runs on my own machine or network* only records what you set | Your question and the project information needed to answer it (names, descriptions, stacks, ports, repository and hosting links, notes). Nothing is sent until you ask a question. **Data about this machine is not sent unless you turn it on** (Settings, Integrations, AI, "Let AI questions use data about this machine"; off by default, also after an update). When on, a question may send: numbers (memory, swap, load, temperature, disk use of the folders and drives you watch), kinds of event with their time and count, short kernel messages cut to a short length (for example "mmc0: error -110 whilst initialising SD card"), active alert titles, and program names with their memory (a name cut at the first "/"). Never sent: log files, full command lines, environment variables, access tokens, passwords or file contents. Madstack keeps a local record of each question for 30 days (who asked, which provider and model answered, which lookups ran, token counts and whether the provider reported them, a cost estimate from the prices you typed, how it ended; never the question or the answer). **Before sending, Madstack checks the question fits the model's context size** and leaves out the oldest data about the machine first; it never sends more than the model can read. **Where the key is stored:** a key (or a custom header's value) entered in Settings, Integrations, AI is stored in Madstack's database, encrypted (AES-256-GCM with `MADSTACK_ENCRYPTION_KEY`, like integration tokens, and re-encrypted by key rotation); it is used only for the requests to that provider, and never shown again, returned by the API, logged or written to the activity log (which records only that a key was saved, replaced or removed). `ANTHROPIC_API_KEY` stays in the API's `.env` file and is never copied into the database. To switch the feature off, choose no provider in Settings and leave `ANTHROPIC_API_KEY` empty. |
| Status checks | The ports and URLs you register | A connection or a request to each address you registered. |
| Hosting integrations (Vercel, Netlify, Render, Railway, Fly, Cloudflare) | The provider's API | Your API token, to read project and deployment information. Tokens are stored encrypted. |
| GitHub deployment reporting (off by default) | GitHub's API | Your token, and deployment status for the repositories you configure. |
| Git Sync | Your own repositories | The machine pulls from your repositories with git, as you configured. GitHub sends push notifications to the webhook address you set up. |

Backups contain your data but not the encryption key. They stay where you put them (default: the `backups` folder of
the installation).

Questions: support@widgemo.com.
