This page provides solutions to common issues you may encounter while installing or running CFD-HOWL. If you experience problems that are not covered here, please feel free to open an issue in the repository.

## Common Issues

### 1. **Permission Denied Errors (Linux)**

**Issue**: You receive a "Permission Denied" error when trying to run Docker commands.

**Solution**: You can resolve this by using `sudo` with your Docker commands:
```bash
sudo docker build -t cfd-howl .
sudo docker run -it --rm -v $(pwd)/examples:/app/examples cfd-howl
```

### 2. **`config.json` Not Found or Misconfigured**

**Issue**: The script fails to run because it cannot find the `config.json` file, or the paths inside `config.json` are incorrect.

**Solution**:
- Verify that the `config.json` file is located in the root directory of the CFD-HOWL repository.
- Ensure that the paths specified in `config.json` match the actual locations of your input and output files.
- Here’s a sample `config.json` configuration:
  ```json
  {
      "filename": "./examples/example1.CFmesh",
      "output_filename": "./examples/output1.cgns",
      "var_names": ["rho", "rhoU", "rhoV", "rhoE"]
  }
  ```

### 3. **CGNS File Not Generated**

**Issue**: After running the script, no CGNS file is generated in the output directory.

**Solution**:
- If you're running the script using Docker, ensure that you use the correct command to mount the examples directory to the container:
  ```bash
  docker run -it --rm -v $(pwd)/examples:/app/examples cfd-howl
  ```
  This command ensures that the output is saved to the correct local path.

- Double-check the `config.json` file to ensure the output path is correct.
- Ensure that the input file path is correct and that the input file exists.
- Review the console output for any error messages that might indicate the cause of the issue.

---

If your issue isn’t listed here or if the provided solutions don’t resolve your problem, please [open an issue](https://github.com/RayanDhib/CFD-HOWL/issues) in the repository, and we’ll be happy to assist you.