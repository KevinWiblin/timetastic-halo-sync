# Timetastic to HaloPSA Sync

A small PHP script that copies staff leave from Timetastic into HaloPSA, so agents on leave are marked as unavailable in Halo without anyone updating their status by hand each morning.

## Features

- **Sync agent status:** marks HaloPSA agents as off when Timetastic shows them on leave.
- **Half-day leave:** handles half-day bookings.
- **Simple setup:** plain PHP, no other dependencies.

## Installation

1. Clone the repository:

```sh
git clone https://github.com/KevinWiblin/timetastic-halo-sync.git
cd timetastic-halo-sync
```

2. Make sure PHP is installed. Nothing else is needed.

## Configuration

1. Use `config/config-example.php` as the template for your Timetastic and HaloPSA settings.
2. Set up the mappings in the `mappings` directory to match leave types and user/agent IDs between Timetastic and HaloPSA.

## Usage

Run the sync script:

```sh
php sync-status.php
```

To keep statuses up to date, run it on a schedule with cron or Windows Task Scheduler.

## Known issues

1. Only the first 99 Timetastic entries are processed. It was written for a 35-user business.
2. All agents on leave are set to status 5 in HaloPSA.

## Contributing

Issues and pull requests are welcome.

## Licence

MIT. See the LICENSE file for details.

## Disclaimer

This project is not affiliated with [Timetastic](https://timetastic.co.uk/) or [HaloPSA](https://halopsa.com/). It was written to replace a manual morning job of copying leave from one system to the other.
