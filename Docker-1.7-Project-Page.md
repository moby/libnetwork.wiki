## Features

The following features will be shipped in the Docker 1.7 release

- "Network" will be a first class object in Docker Engine
- Multiple networks can be created on a Docker Engine
- The "overlay" driver can be used to span networks across more than one Engine
- Support for Docker Plugins using the Network Extension Point

## Requirements

### Functional

- A Docker Engine MAY have more than one Network
- Each Network MAY be backed by a different driver
- Containers MAY be attached to multiple networks
- A network MAY be identified by an auto-generated or user-specified name
- Each network MUST be given a UUID when it is created. This can be used interchangeably with the name.
- Containers CANNOT have more than one endpoint on a single network. Attempting to do this will result in an error.
- Users SHOULD be able to attach/detach containers to/from networks after the container has been created
- The network MUST be available before the container entry point is run
- Drivers MUST be able to offer defaults for the default gateway, search domain, name server etc...

### Non-Functional

- Changes to the Docker CLI will be clearly documented including any constraints
- User experience will be preserved for existing functionality (e.g daemon flags) *only* on the "bridge" network
- New features do not need to be backwards compatible