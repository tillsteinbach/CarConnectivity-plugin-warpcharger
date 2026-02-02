# CarConnectivity Plugin for Warp Charger

[![GitHub sourcecode](https://img.shields.io/badge/Source-GitHub-green)](https://github.com/tillsteinbach/CarConnectivity-plugin-warpcharger/)
[![GitHub release (latest by date)](https://img.shields.io/github/v/release/tillsteinbach/CarConnectivity-plugin-warpcharger)](https://github.com/tillsteinbach/CarConnectivity-plugin-warpcharger/releases/latest)
[![GitHub](https://img.shields.io/github/license/tillsteinbach/CarConnectivity-plugin-warpcharger)](https://github.com/tillsteinbach/CarConnectivity-plugin-warpcharger/blob/main/LICENSE)
[![GitHub issues](https://img.shields.io/github/issues/tillsteinbach/CarConnectivity-plugin-warpcharger)](https://github.com/tillsteinbach/CarConnectivity-plugin-warpcharger/issues)
[![PyPI - Downloads](https://img.shields.io/pypi/dm/carconnectivity-plugin-warpcharger?label=PyPI%20Downloads)](https://pypi.org/project/carconnectivity-plugin-warpcharger/)
[![PyPI - Python Version](https://img.shields.io/pypi/pyversions/carconnectivity-plugin-warpcharger)](https://pypi.org/project/carconnectivity-plugin-warpcharger/)
[![Donate at PayPal](https://img.shields.io/badge/Donate-PayPal-2997d8)](https://www.paypal.com/donate?hosted_button_id=2BVFF5GJ9SXAJ)
[![Sponsor at Github](https://img.shields.io/badge/Sponsor-GitHub-28a745)](https://github.com/sponsors/tillsteinbach)

[CarConnectivity](https://github.com/tillsteinbach/CarConnectivity) is a python API to connect to various car services. This plugin enables integration with [Warp Charger](https://warp-charger.com/) wallbox devices through their REST API, allowing you to retrieve charging session data and make it available through CarConnectivity's service infrastructure.

## Features

- Connect to Warp Charger wallbox via REST API
- Retrieve charging session history with detailed metrics
- Map vehicle VINs to Warp Charger users
- Query charging sessions by time range
- Access session start/end times, meter readings, costs per kWh, and total costs
- Secure credential management

## Installation

Install using pip:

```bash
pip3 install carconnectivity-plugin-warpcharger
```

after you have installed CarConnectivity:

```bash
pip3 install carconnectivity
```

## Configuration

Add a section for the Warp Charger plugin to your `carconnectivity.json`:

```json
{
  "carConnectivity": {
    "connectors": [
      ...
    ],
    "plugins": [
      {
        "type": "warpcharger",
        "config": {
          "host": "192.168.1.100",
          "port": 8080,
          "username": "admin",
          "password": "your_password",
          "vehicle_user_mapping": {
            "WVWZZZ3CZ9E123456": "user@example.com",
            "WVWZZZ3CZ9E789012": "user@example.com"
          },
          "interval": 300
        }
      }
    ]
  }
}
```

### Configuration Parameters

- **host** (required): Hostname or IP address of the Warp Charger wallbox
- **port** (optional): Port number for REST API (default: 8080)
- **username** (required): Username for REST API authentication
- **password** (required): Password for REST API authentication
- **vehicle_user_mapping** (required): Dictionary mapping vehicle VINs to Warp Charger user identifiers
- **interval** (optional): Update interval in seconds (default: 300)
- **use_https** (optional): Use HTTPS for API connection (default: false)
- **verify_ssl** (optional): Verify SSL certificates (default: true)

## Updating

To update the plugin:

```bash
pip3 install carconnectivity-plugin-warpcharger --upgrade
```

## Documentation

For detailed configuration options, see [Config.md](./doc/Config.md).

For information on using the charging session service, see [Service.md](./doc/Service.md).

## License

This plugin is licensed under the MIT License. See [LICENSE](./LICENSE) for details.

## Disclaimer

This plugin is an unofficial integration and is not affiliated with Warp Charger. Use at your own discretion.
