This guide provides instructions on how to manually install and run CFD-HOWL without using Docker. This approach is suitable for users who prefer to manage dependencies directly on their system.

## Prerequisites

Before you begin, ensure that your system has the following installed:

- **Python 3.8** or higher
- **pip** (Python package installer)
- **git** (for cloning the repository)

## Step 1: Clone the CFD-HOWL Repository

First, clone the CFD-HOWL repository to your local machine:

```bash
git clone https://github.com/YourRepository/CFD-HOWL.git
cd CFD-HOWL
```

## Step 2: Install Python Dependencies

Next, install the required Python packages using `pip`. These dependencies include `numpy`, `scipy`, `vtk`, and `pyCGNS`:

```bash
pip install numpy scipy vtk
```

For `pyCGNS`, you will need to follow these steps:

1. Clone the `pyCGNS` repository:
   ```bash
   git clone https://github.com/pyCGNS/pyCGNS.git
   cd pyCGNS
   ```
2. Install `pyCGNS`:
   ```bash
   python setup.py install
   ```

## Step 3: Configure `config.json`

The `config.json` file in the root directory is already configured with the correct paths to run the provided example. It specifies the input directory where the CFmesh file is located and the output directory where the resulting CGNS files will be saved.

You generally do not need to modify this file unless you move the example files to different locations. However, it's a good idea to verify that the paths match your local setup.

## Step 4: Run CFD-HOWL

To run CFD-HOWL, execute the `main.py` script:

```bash
python main.py
```

This script will process the input data specified in `config.json` and generate a high-order CGNS file in the output directory.

## Step 5: Review the Output

After running the script, the output CGNS file will be available in the directory specified in `config.json`. You can open this file with visualization tools such as ParaView or Tecplot to inspect the high-order data.

## Troubleshooting

If you encounter any issues, please refer to our [Troubleshooting](#link-to-troubleshooting) page for help.
