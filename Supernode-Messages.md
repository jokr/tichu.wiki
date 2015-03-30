This page documents the messages sent by supernodes to other supernodes.

## Connect

Upon connection to another supernode this message is sent to establish the identity of the node.

**Source:** Any supernode

**Destination:** Any supernode

### Fields

| name | description | Type | Example | required |
| ---- | ----------- | ---- | ------- | -------- |
| name | Name of the node. | String | Node 1 | true |