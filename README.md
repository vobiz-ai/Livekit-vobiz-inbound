# LiveKit inbound voice agent on a Vobiz number

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)](https://www.python.org/)
[![Vobiz docs](https://img.shields.io/badge/Vobiz-docs-E83C00.svg)](https://www.vobiz.ai/docs/examples/livekit-vobiz-inbound)

Answer calls to your Vobiz number with a LiveKit AI agent: a setup script configures LiveKit, and you point a Vobiz inbound trunk at it.

**Built with:** Python, LiveKit Agents with LiveKit Inference for speech and language models, a Vobiz inbound trunk

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/how-it-works-dark.svg">
  <img src="./assets/how-it-works-light.svg" alt="A caller dials your Vobiz number, Vobiz sends the call to your LiveKit SIP host, and a dispatch rule puts your agent in a room with the caller.">
</picture>

1. A caller dials your Vobiz number.
2. The phone network delivers the call to Vobiz.
3. The Vobiz inbound trunk sends the call to your LiveKit SIP host, and the LiveKit inbound trunk accepts it for your number.
4. The dispatch rule puts the caller in a new room with your agent, which answers and introduces itself.

The agent logs each call's `sip_call_id`, which equals `bridge_uuid` in the Vobiz call record, so you can match the two.

> [!WARNING]
> The LiveKit trunk accepts calls from any address that presents your number. In production, restrict it with LiveKit's `allowed_addresses`, using the [Vobiz SIP signaling IPs](https://www.vobiz.ai/docs/concepts/ip-whitelisting).

## Before you start

- Python 3.10 or newer, and [uv](https://docs.astral.sh/uv/).
- A [LiveKit Cloud](https://cloud.livekit.io) project.
- A Vobiz phone number.

The agent uses LiveKit Inference for speech and language models, so you don't need separate model provider keys.

## Run it

### 1. Clone the repo and install

```bash
git clone https://github.com/vobiz-ai/Livekit-vobiz-inbound.git
cd Livekit-vobiz-inbound
uv venv && uv pip install -r requirements.txt
cp .env.example .env.local
```

### 2. Configure

Fill in `.env.local` with the variables under [Configuration](#configuration). Copy `LIVEKIT_SIP_SUBDOMAIN` from the SIP URI on your LiveKit project settings page: it can differ from the subdomain in `LIVEKIT_URL`.

### 3. Configure LiveKit

```bash
uv run python setup_inbound.py
```

This creates a LiveKit inbound trunk for your number and a dispatch rule that sends each caller to a new room with the agent. It prints the LiveKit SIP host for the next step. If the number is already on a LiveKit trunk, the script stops without changing anything; run it with `--replace` to delete that trunk and its dispatch rules.

### 4. In the Vobiz console: point an inbound trunk at LiveKit

1. Under **SIP Trunk** > **Origination URI**, add the printed host with no `sip:` prefix, and set **Transport** to `UDP`.
2. Under **SIP Trunk** > **Inbound Trunk**, create a trunk and select that URI as the **Primary URI**.
3. Link your phone number to the trunk. If the number is attached to a voice application, detach it first.

### 5. Start the agent

```bash
uv run python agent_inbound.py dev
```

### 6. Test it

Call your Vobiz number. The agent answers and introduces itself, and says it's an AI.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `LIVEKIT_URL` | Yes | None | LiveKit project URL. |
| `LIVEKIT_API_KEY` | Yes | None | LiveKit API key. |
| `LIVEKIT_API_SECRET` | Yes | None | LiveKit API secret. |
| `LIVEKIT_SIP_SUBDOMAIN` | Yes | None | The subdomain of your LiveKit SIP URI (`sip:<this>.sip.livekit.cloud`). |
| `VOBIZ_INBOUND_NUMBER` | Yes | None | Your Vobiz number, in E.164 format. |

To change the voice, models or prompt, edit `agent_inbound.py`.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The call fails and nothing reaches LiveKit | The Primary URI must be the printed host, with no `sip:` prefix and **Transport** set to `UDP` |
| No dispatch rule matches | The number on the LiveKit trunk must exactly match your Vobiz number, in E.164 format |
| The call connects but there's silence | Check that the worker is running and registered, on the same LiveKit project as `setup_inbound.py` |

## Before you go to production

- The trunk accepts calls from any address that presents your number. For production, restrict it with [`allowed_addresses`](https://docs.livekit.io/telephony/accepting-calls/inbound-trunk/), using the [Vobiz SIP signaling IPs](https://www.vobiz.ai/docs/concepts/ip-whitelisting). LiveKit has to enable this field on your project.
- Keep `.env.local` out of version control. It's already in `.gitignore`.
- Callers should know they're talking to an AI. The default greeting says so.

## Learn more

- [Docs page for this example](https://www.vobiz.ai/docs/examples/livekit-vobiz-inbound)
- [LiveKit outbound voice agent over Vobiz SIP](https://github.com/vobiz-ai/LiveKit-Vobiz-Outbound): place calls from a LiveKit agent too.
- [LiveKit call transfer: send callers to staff](https://github.com/vobiz-ai/Vobiz-Livekit-Call-Transfer-Example): transfer callers to a person.
- [Route inbound phone calls to your AI agent](https://www.vobiz.ai/docs/guides/ai-voice-agent/inbound): the inbound pattern for any AI platform.
- [LiveKit and Vobiz: real-time AI calls on SIP](https://www.vobiz.ai/docs/integrations/livekit): the full Vobiz and LiveKit setup guide.

## Support

- **A problem with this example:** [open an issue](https://github.com/vobiz-ai/Livekit-vobiz-inbound/issues).
- **Your account, your numbers or a live call:** in the [Vobiz Console](https://console.vobiz.ai), click **Support** > **Submit a Ticket**. Include the call UUID and the time of the call. Never share your Auth Token.
- **Platform status:** [status.vobiz.ai](https://status.vobiz.ai)

## License

[MIT](./LICENSE) © Vobiz
