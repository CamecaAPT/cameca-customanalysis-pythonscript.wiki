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

# 3D Plot
A simple emulation of the main top-level 3D plot. This demonstrates the capability of rending non-interactive matplotlib figures. It also demonstrates access of multiple sections of the injected `aps` object such as positions and ion types, and demonstrates access of standard ion type information for ion name and color information.
```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches

# Can't display all points, so only take a specified number of ions
sample_size = 200000

# Filter unranged ions
ranged_filter = (aps.ion_type < 255)[:,0]
ranged_pos = aps.position[ranged_filter]
ranged_types = aps.ion_type[ranged_filter]

# Filter position and ion type arrays
ranged_len = len(ranged_pos)
sample_idx = np.random.choice(np.arange(len(ranged_pos)), min(ranged_len, sample_size), replace=False)
sampled_pos = ranged_pos[sample_idx]
sampled_types = ranged_types[sample_idx]

# Create 3D plot figure
fig = plt.figure()
ax = fig.add_subplot(projection='3d')
ax.set_proj_type('ortho')

# Iterate through each ion type by ID
for ion_type_id in np.unique(sampled_types):
	# Get positions for this ion type
	sampled = sampled_pos[(sampled_types == ion_type_id)[:,0]]

	# Indexing into ion_type_info is safe as unknown ID=255 has been removed
	ion_info = aps.ion_type_info[ion_type_id]

	# Plot the ions by position with appropriate marker, color, and label
	ax.plot(
		sampled[:,0],
		sampled[:,1],
		sampled[:,2],
		marker=',',
		color=ion_info['color'],
		label=ion_info['name'],
		linestyle='None')

# Update legend to display color patch instead of pixel marker 
handles, labels =  ax.get_legend_handles_labels()
update_handles = [
	mpatches.Patch(
		color=handle.get_markerfacecolor(),
		label=handle.get_label())
	for handle in handles
]

# Plot configuration
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_zlabel('Z')
# Add legend with updated color patches
ax.legend(update_handles, labels)
# Set fixed aspect ratio
ax.set_box_aspect((np.ptp(ranged_pos[:,0]), np.ptp(ranged_pos[:,1]), np.ptp(ranged_pos[:,2])))

# Set View
ax.view_init(elev=30, azim=40)
```

# Mass Histogram

A simple emulation of the standard AP Suite Mass Spectrum Analysis. This demonstrates the capability of rending non-interactive matplotlib figures. Note that due to the default small bin sizes, the plot takes more time to render. It additionally may not be as responsive during resizing for the same reason. This demonstrates access of mass data of of the range information in the standard ion type info object.
```python
import matplotlib.pyplot as plt
import numpy as np
from matplotlib import colors
from matplotlib.ticker import PercentFormatter
from itertools import chain


# Customize parameters: set plot bounds and bin width
bin_width = 0.001
bounds = None        # If a tuple of form (min, max) is set, those bounds will be used
bounds_padding = 5   # If bounds = None, bounds will be calculated with the given padding



# Auto-calculate appropriate bound from identified ranges
if bounds is None:
	all_ranges = list(chain.from_iterable(i['ranges'] for i in aps.ion_type_info))
	min_mass = aps.mass.min()
	max_mass = aps.mass.max()
	lowest_range = min((r[0] for r in all_ranges), default=min_mass)
	highest_range = max((r[1] for r in all_ranges), default=max_mass)
	low = max(min_mass, lowest_range - bounds_padding)
	high = min(max_mass, highest_range + bounds_padding)
	bounds = (low, high)

# Set bounds from options or calculation
low_bound, high_bound = bounds

# Shape mass data array and filter by the bounds to be displayed
mass = aps.mass[:,0]
bounds_filtered = mass[(mass >= low_bound) & (mass <= high_bound)]

fig = plt.figure()
ax = fig.add_subplot()

# Calculate bin count and plot data. Save results need to fill under ranges
bins_cnt = int((high_bound - low_bound) / bin_width)
ns, bins, _ = ax.hist(
	bounds_filtered,
	bins=bins_cnt,
	color='black',
	histtype='step')

def fill_range(start, stop, color, ns, bins):
	"""Fills a solid color under the histogram between start and stop"""
	for n, l, r in zip(ns, bins, bins[1:]):
		if l > start:
			if r < stop:
				# these bins fall completely within the range
				ax.fill_between([l, r], 0, [n, n], color=color)
			elif l < stop < r:
				ax.fill_between([l, stop], 0, [n, n], color=color)  # partial fill
		elif l < start < r:
			ax.fill_between([start, r], 0, [n, n], color=color)  # partial fill

# Fill ranges with specified colors
for ion_info in aps.ion_type_info:
	for start, stop in ion_info['ranges']:
		fill_range(start, stop, ion_info['color'], ns, bins)

# Configure plot and axes
ax.set_yscale('log')
ax.set_ylabel('Count')
ax.set_xlabel('Mass to Charge State Ratio (Da)')
```