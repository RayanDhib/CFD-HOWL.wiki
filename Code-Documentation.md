This page provides a high-level overview of the core and support APIs implemented within the `writer` folder of CFD-HOWL. It is designed to help users understand the functionality of key modules and classes.

## 1 Core APIs

CFD-HOWL is written in Python and depends on several key libraries, including `pyCGNS`, which interfaces with the CGNS library to write output solution files. Other dependencies like `numpy` and `scipy` assist with I/O processes. Below is a description of the core APIs located in the `writer` folder.

### 1.1 Mesh Upgrade

The mesh upgrade logic is implemented in `writer/mesh_upgrade.py`. This module handles the upgrade of the mesh's geometric order, which is crucial for accurately representing high-order CFD solutions. 

- **Key Function**: `upgrade_geoOrder`
  - **Description**: Accepts original mesh data (nodes, connectivity, element type) and upgrades it to a specified geometric order.
  - **Internal Process**: 
    - Uses a KD-tree to verify node existence during the upgrade.
    - The function `compute_new_nodes_position` calculates the positions of new nodes using geometric shape functions.
    - The `clean_data` function removes unused nodes and updates connectivity indices to maintain the integrity of the upgraded mesh.

Together, these functions facilitate the conversion of a mesh to a higher geometric order, which will allow an enhanced representation of simulation data.

### 1.2 Mesh Data

The `writer/MeshData.py` file defines the `MeshData` class, which serves as a central repository for mesh data, including nodes, connectivity, and geometric and solution orders. 

- **Key Method**: `upgrade_mesh`
  - **Description**: Checks if the current geometric order is sufficient for the high-order CFD solution. If an upgrade is necessary, it calls the `upgrade_geoOrder` function to enhance the mesh resolution by refining connectivity and adding more nodes.

This ensures that the mesh can accurately represent higher-order solutions without compromising data integrity.

### 1.3 Solution Processing

The `solution_processing.py` file handles the transformation of element-based solution data into node-based data.

- **Key Function**: `interpolate_to_nodes`
  - **Description**: This function accepts a `MeshData` object and a list of solution data arrays for each element. It interpolates these data arrays to the nodes based on geometric and solution orders.
  - **Process**: 
    - Iterates over each element, retrieves the solution data, and computes interpolated values at the nodes using precomputed shape functions.
    - The accumulated values are normalized by the number of contributions to each node, finalizing the node-based solution data.

This ensures that the element-based solution data is accurately transformed into node-based data, ready for further analysis or visualization.

## 2 Support APIs

In addition to the core APIs, the `writer` folder contains several support APIs that assist in reading input data, managing CGNS operations, and computing solution shape functions.

- **`input_data.py`**: Reads input data from a file by choosing the appropriate reader based on the file extension. Currently, it supports COOLFluiD’s native `CFmesh`, but the function can be extended to other formats.
  
- **`cgns_operations.py`**: Manages CGNS protocol operations, including creating, modifying, and saving CGNS data structures.

- **`cgns_utils.py`**: Provides utility functions to integrate CFD data into CGNS files, assisting with various CGNS protocol-related tasks.

- **`utils.py`**: Contains the `compute_solShape_function`, which calculates solution shape functions based on their type and the specified solution order. This function transforms solution data from the computational model into a form that can be accurately represented on the mesh.
