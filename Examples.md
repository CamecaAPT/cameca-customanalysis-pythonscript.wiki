# Bulk Composition
A simple emulation of the standard AP Suite Bulk Composition Analysis
```python
import numpy as np

# Get unique ion types and their associated counts
unique, counts = np.unique(aps.ion_type, return_counts=True)

# Filter unranged ion (ID=255)
ranged_counts = counts[unique != 255]

# Calculate composition ratios
ratios = ranged_counts / ranged_counts.sum()

# Get ion names for display (ion type ID is index into this list)
names = [info['name'] for info in aps.ion_type_info]

# Format and display
name_fmt_len = max(map(len, names), default=0)
for name, ratio in zip(names, ratios):
	print(f"{name: >{name_fmt_len}}: {ratio: >8.3%}")
```