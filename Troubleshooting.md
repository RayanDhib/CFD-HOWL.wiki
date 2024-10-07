This page provides solutions to common issues you may encounter while installing or running CFD-HOWL. If you experience problems that are not covered here, please feel free to open an issue in the repository.

## Common Issues

### 1. **Permission Denied Errors (Linux)**

**Issue**: You receive a "Permission Denied" error when trying to run Docker commands.

- **Solution** 1: You can resolve this by using `sudo` with your Docker commands:

  ```bash
  sudo docker build -t cfd-howl .
  sudo docker run -it --rm -v $(pwd)/examples:/app/examples cfd-howl
  ```

- **Solution** 2: Alternatively, you can configure your system to allow Docker commands without `sudo` by adding your user to the `docker` group:

  1. Create the `docker` group (if it doesn't already exist):
     ```bash
     sudo groupadd docker
     ```

  2. Add your user to the `docker` group:
     ```bash
     sudo usermod -aG docker $USER
     ```

  3. Apply the group changes by logging out and back in, or by running:
     ```bash
     newgrp docker
     ```

  After this, you should be able to run Docker commands without needing to use `sudo`.

### 2. **`config.json` Not Found or Misconfigured**

**Issue**: The script fails to run because it cannot find the `config.json` file, or the paths inside `config.json` are incorrect.

**Solution**:
- Verify that the `config.json` file is located in the root directory of the CFD-HOWL repository.
- Ensure that `config.json` correctly references the desired configuration file (`config_COOLFluiD.json`, `config_PyFR.json`, or any other custom configuration).
- Check that the paths specified in the referenced configuration file (`active_config`) match the actual locations of your input and output files.
- Here’s a sample `config.json` configuration:
  ```json
  {
      "active_config": "./config/config_COOLFluiD.json"
  }
  ```
- Here’s a sample `config_COOLFluiD.json` configuration:
  ```json
  {
      "filename": "./examples/COOLFluiD/example1.CFmesh",
      "output_filename": "./examples/COOLFluiD/output1.cgns",
      "var_names": ["rho", "rhoU", "rhoV", "rhoE"]
  }
  ```
- Make sure that the filenames and paths provided in your configuration files (`config.json` and any referenced configurations) are correct and exist in the specified locations.

### 3. **CGNS File Not Generated**

**Issue**: After running the script, no CGNS file is generated in the output directory.

**Solution**:
- If you're running the script using Docker, ensure that you use the correct command to mount the examples directory to the container:
  ```bash
  docker run -it --rm -v $(pwd)/examples:/app/examples cfd-howl
  ```
  This command ensures that the output is saved to the correct local path.

- Double-check the `config.json` file to ensure the output path is correct.

---

If your issue isn’t listed here or if the provided solutions don’t resolve your problem, please [open an issue](https://github.com/RayanDhib/CFD-HOWL/issues) in the repository, and we’ll be happy to assist you.