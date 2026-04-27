# Plugins

## [fasterizy](https://github.com/felipeinf/fasterizy)

Multi-agent skill to shorten the time between turns; tuned for Q&A, planning, and technical documentation.


| Target          | How                                                                                      |
| --------------- | ---------------------------------------------------------------------------------------- |
| **Claude Code** | `/plugin marketplace add felipeinf/fasterizy` then `/plugin install fasterizy@fasterizy` |


## [cursor-plugin-cc](https://github.com/felipeinf/cursor-plugin-cc)

Claude Code plugin: delegate work to local `cursor-agent` and track background jobs per repository (`/cursor:agent`, `/cursor:sessions`, etc.).


| Target          | How                                                                                                 |
| --------------- | --------------------------------------------------------------------------------------------------- |
| **Claude Code** | `/plugin marketplace add felipeinf/cursor-plugin-cc` then `/plugin install cursor@cursor-plugin-cc` |


Then run `/cursor:setup` to verify `cursor-agent` and auth (see [install](https://github.com/felipeinf/cursor-plugin-cc#install) if anything fails).