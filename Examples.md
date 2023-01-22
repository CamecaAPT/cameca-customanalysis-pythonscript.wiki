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