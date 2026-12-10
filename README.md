# Mesh Potato

Mesh Potato answers questions over [MeshCore](https://meshcore.co.uk) LoRa radio.
Around Madison, Wisconsin, you can talk to it on `#ai`. A USB companion radio
receives your question, a language model on the attached computer writes an
answer, and the radio sends it back. An ordinary reply fits in one 160-byte
packet, including your name.

![Mesh Potato's terminal monitor showing three radio channels](docs/tui.svg)

## Try it on the air

Add `#ai` by name in the MeshCore app and ask “How did my message reach you?”
Mesh Potato can read the hop count and signal strength from the packet you
just sent. It remembers recent exchanges by sender name, so you can follow
up with “What does that signal strength mean?” Everyone on the channel can
read the conversation.

Try “What's the weather in Madison?” or “When do the Brewers play next?”
Mesh Potato looks up forecasts and scores automatically. You can also ask it
to search with `/web` followed by a question. If it can't verify an answer,
it tells you. Send `/help` for more things to try.

The usual voice is friendly. Try `/haiku` for a change, or `/reset` to switch
back. The change applies to everyone on the channel. By default, Mesh Potato
sends a fortune a little after six each morning and one usage tip around
10 a.m. local time. It skips the tip if the channel stays busy.

## Run your own

You'll need a Mac or Linux computer you can leave on. Allow 32 GB of RAM for
the default model. The commands below use Git, Python 3.12, [uv](https://docs.astral.sh/uv/)
and [Ollama](https://ollama.com). Start Ollama before pulling the model.

Connect a MeshCore companion radio over USB. It needs the Companion Radio USB
firmware, your region's radio preset and the channel where you want the bot
to answer. [Radio setup instructions](docs/manual.md#prepare-the-radio)

```bash
git clone https://github.com/mhcoen/meshpotato.git
cd meshpotato
uv venv --python 3.12
uv pip install -e '.[dev]'
ollama pull qwen3:30b-a3b-instruct-2507-q4_K_M
cp config.example.toml config.toml
```

In `config.toml`, set `port` to the radio's USB serial port and `channel_idx`
to the channel's numbered slot on that radio. Set `bot_name` to the radio's
node name so the bot recognizes its own transmissions. Replace the example
`facts` with a description of your own station and set `web_location` to
your town. Then start the monitor.

```bash
.venv/bin/meshpotato --config config.toml
```

Send `/help` from another radio on the channel. You'll see the message and
the bot's reply in the monitor. Press `q` to quit, or start the bot with
`--headless` to run without the monitor. By default, ordinary replies are
at least 15 seconds apart. The bot slows down when the channel gets busy.

## Chess and traffic

If you run a `#chess` channel, send `new beginner` to start a game against
Stockfish, then `e4` to make your first move. Each player has a saved game
and can pick it up later. [Chess setup and commands](docs/chess/README.md)

On an optional `#traffic` channel, “How's the Beltline?” gets travel times
for the Madison Beltline. Send `/reports` for road incidents and closures.
The bot draws on Wisconsin 511 and, for Dane County, Madison's street
closure notices. [Traffic setup and coverage](bot/traffic/README.md)

## Documentation

- [Operator manual](docs/manual.md) for radio setup and troubleshooting.
- [Configuration reference](docs/configuration.md) and [example configuration](config.example.toml).
- [Offline experiments](experiments/intent_pipeline/README.md) on how local models handle follow-up questions.

## License

Mesh Potato uses the [MIT license](LICENSE). The search and extraction code
adapted from [Episodic](https://github.com/mhcoen/episodic) retains its
[Apache 2.0 license](bot/EPISODIC-LICENSE).

Michael H. Coen, W1MHC/WRYV459 · mhcoen@gmail.com · mhcoen@alum.mit.edu
