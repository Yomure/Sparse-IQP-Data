# Sample records

Resolve each `raw_file` in the three GHZ tables relative to this directory. Load the NPZ files with `numpy.load(path, allow_pickle=False)`.

* `samples/` contains paired SparseIQP measurements, SHH records and extra gate counts. Filenames include the qubit count and setting. The SHH direct count equals `physical_cz - ancillas`.
* `auxiliary_x/` contains packed auxiliary measurement bits in little-endian order. For draw i use the byte range from `byte_offsets[i]` up to `byte_offsets[i+1]` and retain the first `ancillas[i]` bits.
* `variance_600q.npz` contains `gamma` and `nullity`. The axes of nullity are density, basis and state ID (6 × 5,000 × 50). These arrays were regenerated with the original seeds and checked against the two archived data tables. The single-shot fidelity score is $(1+2^{-n})2^{\mathrm{nullity}}-1$.
* `depth_samples/` and `depth_96.csv` contain the additional 96-qubit CZ scheduling data. `variance_paired.csv` gives standard errors accounting for shared bases.
