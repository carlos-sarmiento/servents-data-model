# servents-data-model

Typed data model shared by the Servents Home Assistant custom component and the
programs that create entities through it. Each entity type (sensor, binary
sensor, switch, number, select, button, climate, cover, and others) has a
config dataclass that serializes to and from JSON with
[pyserde](https://github.com/yukinarit/pyserde), and validates its fields against
the Home Assistant device classes, state classes and modes it allows.

## Quick start

Requires Python 3.14.2 or newer and [uv](https://docs.astral.sh/uv/).

```bash
uv venv --python 3.14
uv pip install "servents-data-model @ git+https://github.com/carlos-sarmiento/servents-data-model"
```

The release on PyPI (`servents-data-model` 0.6.0) is older than this source.

```python
from serde.json import from_json, to_json

from servents.data_model.entity_configs import DeviceConfig, SensorConfig

config = SensorConfig(
    servent_id="living_room_temperature",
    name="Living Room Temperature",
    device_class="temperature",
    unit_of_measurement="°C",
    state_class="measurement",
    device_definition=DeviceConfig(device_id="living_room", name="Living Room"),
)

payload = to_json(config)
assert from_json(SensorConfig, payload) == config
```

Run it with `uv run python example.py`. Invalid combinations raise
`ValueError` when the config is created, for example a `SensorConfig` with
`options` and a device class other than `enum`.

## Development

The dev dependency group installs Home Assistant, which the type checker and
the enum generator use.

```bash
git clone https://github.com/carlos-sarmiento/servents-data-model
cd servents-data-model
uv sync --all-groups --locked
uv run ruff check .
uv run pyright
uv run pytest
```

`servents/data_model/derived_consts.py` holds `Literal` types derived from
Home Assistant enums; `scripts/enum_to_literal.py` generated its first version.

## Security

See [SECURITY.md](SECURITY.md) for how to report a vulnerability.

## Licence

Copyright (C) Carlos G. Sarmiento.

servents-data-model is free software: you can redistribute it and/or modify it
under the terms of the GNU Lesser General Public License as published by the
Free Software Foundation, either version 3 of the License, or (at your option)
any later version (SPDX: `LGPL-3.0-or-later`). See [COPYING.LESSER](COPYING.LESSER)
and [COPYING](COPYING) for the GNU LGPL and GNU GPL texts.
