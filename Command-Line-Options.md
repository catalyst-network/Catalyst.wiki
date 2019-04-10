```help
Catalyst.Cli 0.0.1
Copyright 2019 AtlasCity.io

USAGE:

VERSION:
0.0.1

COMMANDS:
  get        Gets information from a catalyst node
  connect    Connects the CLI to a catalyst node
  sign       Signs a message or a transaction
  help       Display more information on a specific command
  version    Display version information

CONNECT OPTIONS:
  -n value   Connects the CLI to a catalyst node. The value is the node id.

GET OPTIONS:
  -i value   Gets node configuration. Returns devnet.json file contents. The value is the node id.
  -v value   Gets the node version. The value is the node id.
  -m value   Get the contents of the node mempool. The value is the node id.

SIGN OPTIONS:
  -m "text message" -n value   Signs a message or a transaction. The value is the node id.
```