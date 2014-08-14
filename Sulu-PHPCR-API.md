This document aims to describe a node API which will combine the currently separate PHPCR NodeInterface and Sulu Structure classes into one class.

This will make mapping PHPCR nodes to structures a non-issue and additionally enable us to cast different classes depending on their role, so for example `content` nodes can be of a certain class, whilst `route` nodes could be of another.

## Wrapping

One of the aims of this refactoring is to enable domain specific classes - i.e. we should cast a specific class for a spefici *type* of node.

PHPCR is an interface. The objects that we receieve from PHPCR are concrete instances of vendor-specific implementations of the PHCPR interface, therefore we cannot simply *extend* these classes - doing so would bind us completely to a specific PHPCR vendor.

We are therefore forced to wrap these vendor objects.

## Replacing the Structure class

Structures are g
