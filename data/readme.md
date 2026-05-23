# Data

## IEEE 5-Bus Dataset
Download `TLFaultDataset.csv` from IEEE DataPort
The notebook expects it at: `data/TLFaultDataset.csv`

## IEEE 33-Bus Dataset
This dataset is **generated automatically** by running `02_ieee33bus_simulation_model.ipynb`.
The simulation uses backward-forward sweep load flow + symmetrical components fault simulation.
Output CSV will be saved to `data/ieee33_fault_dataset.csv` (~19 MB, 10,000 rows).

