The following shows how to add a new datastream on the example of MFRSR data that is added to the radiation mode

The cleanest local test is to create a station-specific override for the existing nil station and back it with a small CSV file. Later we generalize the settings and describe how to make it operational. This exercises the real Forge path:
Radiation group → radiation-mfrsr mode → overview view → irradiance data record → local CSV
The repository currently has no MFRSR implementation, so you will add all four pieces.

1. Create the local station override
From the repository root:
mkdir -p forge/vis/station/nil
touch forge/vis/station/nil/__init__.py
Using nil keeps this isolated from operational stations. Later, the same pattern can move into the default station or actual station directory.

2. Add the MFRSR mode under Radiation
Create forge/vis/station/nil/mode.py:

```python
import typing
from forge.vis.mode import Mode, ModeGroup, VisibleModes
from forge.vis.mode.viewlist import ViewList
from ..default.mode import detach, radiation_modes


station_modes = detach(radiation_modes)

mfrsr_mode = ViewList(
    "radiation-mfrsr",
    "MFRSR",
    [
        ViewList.Entry(
            "radiation-mfrsr-overview",
            "Spectral Irradiance",
        ),
    ],
)

# CSV-backed test data cannot be exported through the normal archive exporter.
mfrsr_mode.enable_export = False
station_modes[mfrsr_mode.mode_name] = mfrsr_mode


def get(station: str, mode_name: str) -> typing.Optional[Mode]:
    return station_modes.get(mode_name)


def visible(
    station: str,
    mode_name: typing.Optional[str] = None,
) -> VisibleModes:
    return VisibleModes([
        ModeGroup("Radiation", [
            station_modes["radiation-raw"],
            station_modes["radiation-editing"],
            station_modes["radiation-clean"],
            station_modes["radiation-mfrsr"],
        ]),
    ])
```

This override is needed because the Radiation group’s mode names are currently explicitly listed in [default/mode.py (line 296)](/Users/htelg/prog/forge/forge/vis/station/default/mode.py:296).

3. Define the plot

Create forge/vis/station/nil/mfrsr.py:
from forge.vis.view.timeseries import TimeSeries


class MFRSROverview(TimeSeries):
    WAVELENGTHS = (415, 500, 870)

    COLORS = {
        415: "#7b2cff",
        500: "#1a9c43",
        870: "#c62828",
    }

    MEASUREMENTS = (
        ("Global spectral irradiance", "global"),
        ("Diffuse spectral irradiance", "diffuse"),
        ("Direct-normal spectral irradiance", "direct"),
    )

    def __init__(self):
        super().__init__()
        self.title = "MFRSR Spectral Irradiance"

        for graph_title, field_prefix in self.MEASUREMENTS:
            graph = TimeSeries.Graph()
            graph.title = graph_title
            self.graphs.append(graph)

            irradiance = TimeSeries.Axis()
            irradiance.title = "W m⁻² nm⁻¹"
            irradiance.format_code = ".3f"
            graph.axes.append(irradiance)

            for wavelength in self.WAVELENGTHS:
                trace = TimeSeries.Trace(irradiance)
                trace.legend = f"{wavelength} nm"
                trace.color = self.COLORS[wavelength]
                trace.data_record = "radiation-mfrsr-irradiance"
                trace.data_field = f"{field_prefix}_{wavelength}"
                graph.traces.append(trace)
Forge joins plots to data through the two strings on each trace:
data_record = "radiation-mfrsr-irradiance"
data_field = "global_415", for example
This follows the same mechanism used by the existing shortwave plot in [shortwave.py (line 37)](/Users/htelg/prog/forge/forge/vis/station/default/radiation/shortwave.py:37).
Now create forge/vis/station/nil/view.py:
import typing

from forge.vis.view import View
from ..default.view import detach, radiation_views
from .mfrsr import MFRSROverview


station_views = detach(radiation_views)
station_views["radiation-mfrsr-overview"] = MFRSROverview()


def get(station: str, view_name: str) -> typing.Optional[View]:
    return station_views.get(view_name)
4. Add a CSV-backed data stream
Create forge/vis/station/nil/data.py:
import csv
import pathlib
import typing

from forge.vis.data.stream import DataStream, RecordStream


FIELDS = [
    "global_415",
    "global_500",
    "global_870",
    "diffuse_415",
    "diffuse_500",
    "diffuse_870",
    "direct_415",
    "direct_500",
    "direct_870",
]


class MFRSRCSVStream(RecordStream):
    def __init__(
        self,
        start_epoch_ms: int,
        end_epoch_ms: int,
        send: typing.Callable[
            [typing.Dict],
            typing.Awaitable[None],
        ],
    ):
        super().__init__(send, FIELDS)
        self.start_epoch_ms = start_epoch_ms
        self.end_epoch_ms = end_epoch_ms
        self.filename = pathlib.Path(__file__).with_name("mfrsr.csv")

    async def run(self) -> None:
        with self.filename.open(newline="") as source:
            rows = list(csv.DictReader(source))

        if not rows:
            return

        # The CSV uses offsets rather than fixed dates. Anchor its last point
        # at the end of the interval selected in Forge, so it always appears.
        duration_ms = int(float(rows[-1]["seconds"]) * 1000)
        origin_epoch_ms = max(
            self.start_epoch_ms,
            self.end_epoch_ms - duration_ms,
        )

        for row in rows:
            epoch_ms = (
                origin_epoch_ms
                + int(float(row["seconds"]) * 1000)
            )

            if not self.start_epoch_ms <= epoch_ms <= self.end_epoch_ms:
                continue

            values = {
                field: (
                    float(row[field])
                    if row[field].strip()
                    else None
                )
                for field in FIELDS
            }
            await self.send_record(epoch_ms, values)

        await self.flush()


def get(
    station: str,
    data_name: str,
    start_epoch_ms: int,
    end_epoch_ms: int,
    send: typing.Callable[
        [typing.Dict],
        typing.Awaitable[None],
    ],
) -> typing.Optional[DataStream]:
    if data_name == "radiation-mfrsr-irradiance":
        return MFRSRCSVStream(
            start_epoch_ms,
            end_epoch_ms,
            send,
        )
    return None
This is modeled on Forge’s existing local example stream in [data/example.py (line 8)](/Users/htelg/prog/forge/forge/vis/data/example.py:8). The important part is inheriting from RecordStream, calling send_record(), and finally calling flush().
5. Seed some test data
Create forge/vis/station/nil/mfrsr.csv:
seconds,global_415,global_500,global_870,diffuse_415,diffuse_500,diffuse_870,direct_415,direct_500,direct_870
0,0,0,0,0,0,0,0,0,0
14400,0.04,0.06,0.08,0.03,0.04,0.05,0.01,0.02,0.03
28800,0.42,0.63,0.78,0.12,0.18,0.24,0.30,0.45,0.54
43200,0.76,0.98,1.12,0.20,0.28,0.36,0.56,0.70,0.76
57600,0.48,0.69,0.83,0.16,0.22,0.29,0.32,0.47,0.54
72000,0.07,0.10,0.13,0.05,0.07,0.09,0.02,0.03,0.04
86400,0,0,0,0,0,0,0,0,0
The seconds column is an offset. The reader moves this synthetic day into whatever interval the browser requests, so you do not have to continuously update timestamps.
Add further wavelength columns by updating all three corresponding locations:
WAVELENGTHS in mfrsr.py
FIELDS in data.py
the CSV header and rows
6. Grant localhost access
Your current [settings.toml](/Users/htelg/prog/forge/forge/vis/settings.toml) only grants example-*. Append another static rule:
[[authentication.static]]
ip = [
    "127.0.0.0/8",
    "::1",
]
station = "nil"
mode = "radiation-mfrsr"
write = false
name = "Local MFRSR developer"
Use an exact mode name for this test. Granting radiation-* would also expose Raw, Editing, and Clean, which would then attempt to contact a real archive or CPD3 service.
7. Check and launch
First verify the new modules compile:
cd /Users/htelg/prog/forge
. venv/bin/activate
python -m compileall -q forge/vis/station/nil
Then restart Forge; imported station modules are cached, so a browser refresh alone is insufficient:
cd /Users/htelg/prog/forge/forge/vis
forge-vis
Open:
http://127.0.0.1:8000/station/nil/radiation-mfrsr
You should see:
mode: MFRSR
sidebar view: Spectral Irradiance
three plots: global, diffuse, and direct-normal
three wavelength traces on each plot
Moving from test CSV to real archive data
Once the display works, replace MFRSRCSVStream with a normal DataRecord, using archive metadata selections:
from ..default.data import DataRecord, Selection

mfrsr_record = DataRecord(
    {
        "global_415": [
            Selection(
                variable_name="spectral_global_irradiance",
                wavelength=415,
                instrument_code="mfrsr",
            ),
        ],
        # Additional fields...
    },
    archive="raw",
)
The explicit archive="raw" is important. Forge normally interprets the second component of a data name as the archive—radiation-raw-*, radiation-clean-*, and so on. For radiation-mfrsr-*, it would otherwise incorrectly interpret mfrsr as an archive name. Your real instrument files must also expose matching variable metadata, wavelengths, and an mfrsr instrument code for these selections to resolve.