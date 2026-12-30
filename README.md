
# OB_GiveAdmin

### Oblivion Studio — FiveM Administration Tools

![FiveM](https://img.shields.io/badge/FiveM-Resource-orange)
![Lua](https://img.shields.io/badge/Language-Lua-blue)
![ox_inventory](https://img.shields.io/badge/Dependency-ox__inventory-green)
![Open Source](https://img.shields.io/badge/Open%20Source-Yes-brightgreen)
![Claude AI](https://img.shields.io/badge/AI%20Assisted-Claude-orange)

## Overview

OB_GiveAdmin is an open-source administration resource for FiveM, developed by Oblivion Studio.

The resource integrates directly with ox_inventory, allowing authorized administrators to browse and give available inventory items through a dedicated command.

Its purpose is to simplify item management, reduce administrative workload, and improve the overall experience of FiveM server administrators.

## Features

- Direct integration with ox_inventory.
- Access to registered inventory items.
- Dedicated `/giveadmin` command.
- Restricted access for authorized administrators.
- Simplified item management.
- Support for custom items registered in ox_inventory.
- Open-source and customizable resource.

## Requirements

- FiveM Server
- ox_inventory
- Any additional dependencies specified in the resource's `fxmanifest.lua`.

## Installation

1. Download or clone this repository.
2. Place the `OB_GiveAdmin` folder inside your server's resources directory.
3. Make sure ox_inventory is installed and running.
4. Add the following lines to your `server.cfg`:

```cfg
ensure ox_inventory
ensure OB_GiveAdmin
```

5. Configure administrator permissions according to your server configuration.
6. Restart your server or start the resource manually.

## Usage

Use the following command in-game:

```text
/giveadmin
```

This command allows authorized administrators to access the item management interface and give available inventory items.

## Permissions and Security

This resource is intended exclusively for authorized server administrators.

Server owners should ensure that:

- Administrator permissions are correctly configured.
- Item distribution is validated server-side.
- Unauthorized players cannot access administrative functionality.
- Administrative actions are monitored where possible.

Always review and test the resource before deploying it on a production server.

## Compatibility

OB_GiveAdmin is designed for FiveM servers using ox_inventory.

Compatibility with specific frameworks may depend on the server's permission system and resource configuration.

## Contributing

Community contributions are welcome!

You can contribute by:

- Reporting bugs.
- Suggesting new features.
- Improving performance.
- Improving security.
- Submitting pull requests.
- Improving documentation.
- Adding framework compatibility.

Please provide clear descriptions when submitting issues or pull requests.

## Roadmap

Potential future improvements include:

- Advanced item search and filtering.
- Item categories.
- Administrative action logs.
- Discord webhook integration.
- Configurable permission levels.
- Additional framework compatibility.
- Interface improvements.

## Credits & Contributors

### IproXDev

- Project owner
- Developer
- Maintainer

GitHub: https://github.com/IproXDev1

### Oblivion Studio

- Project development
- Resource maintenance
- FiveM development

### Claude — Anthropic

- AI-assisted development
- Code generation assistance
- Technical assistance

This project was developed with the assistance of Claude, an AI assistant created by Anthropic.

Claude is credited as an AI development assistant, not as a human contributor or official project maintainer.

### Overextended

Special thanks to the ox_inventory developers and the open-source community for providing the inventory framework used by this resource.

https://github.com/overextended/ox_inventory

## License

Please refer to the LICENSE file included in this repository for licensing information.

Third-party dependencies remain subject to their respective licenses.

## Disclaimer

This project is an independent community resource.

It is not officially affiliated with Rockstar Games, Cfx.re, Overextended, or Anthropic.

The resource is provided without warranty. Server owners are responsible for its configuration, security, and usage.

---

Developed by Oblivion Studio.

Maintained by IproXDev / VantraX.

Built with the assistance of Claude AI.

Copyright © 2026 Oblivion Studio.
