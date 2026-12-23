# Rooftop Solar in Islamabad: Real Monthly Output

**Question:** How much electricity would a typical 5 kW rooftop system in Islamabad actually generate each month, including monsoon cloud?

## Why this matters

Solar sellers quote peak output, but households need monthly generation including cloudy monsoon weeks and winter sun angles. This project estimates realistic monthly yield and bill offset for a 5 kW system.

## Method

Monthly irradiation, temperature derating, and cloud cover are combined into system yield. The script totals annual generation and estimates savings at a sample tariff.

## Data

`data/sample_data.csv` contains 36 months of **illustrative sample data**,
generated to demonstrate the method with realistic seasonal patterns. It is
not measured data and must not be quoted as a real finding.

To make this a real study, replace the sample with: NASA POWER solar data, AEDB net-metering guidance, and IESCO tariff schedules.

## Run it

```bash
python3 src/analysis.py
python3 -m pytest tests/ -q   # optional, if pytest is installed
```

Outputs are written to `results/summary.md` and `results/chart.svg`.
No third-party packages are required; the analysis uses only the Python
standard library.

## Limitations

Illustrative data only. Shading, panel orientation, dust, inverter losses, and net-metering rules change real returns.

## Author

Ali Muhammad, BSc Computer Science student at SZABIST University, Islamabad.
Part of a series of small real-world data projects about Pakistan.
