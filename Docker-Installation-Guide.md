This guide will help you set up and run CFD-HOWL using Docker. Docker provides an isolated environment that ensures all dependencies are correctly installed, and the software runs consistently across different systems.

# Prerequisites

Before you begin, make sure you have Docker installed on your system. You can download and install Docker from the official website:

- **[Docker for Windows and macOS](https://www.docker.com/products/docker-desktop)**
- **[Docker for Linux](https://docs.docker.com/engine/install/)**

## Step 1: Clone the CFD-HOWL Repository

First, clone the CFD-HOWL repository to your local machine:

```bash
git clone https://github.com/RayanDhib/CFD-HOWL.git
cd CFD-HOWL
```

## Step 2: Build the Docker Image

Next, you can build the Docker image using the provided Dockerfile. This step will package the application along with all necessary dependencies:

```bash
docker build -t cfd-howl .
```
> **Note for Linux Users**: You may need to use `sudo` to run Docker commands. Alternatively, you can follow the steps in our [Troubleshooting Guide](https://github.com/RayanDhib/CFD-HOWL/wiki/Troubleshooting) to configure Docker to run without `sudo`.

## Step 3: Run the Docker Container

To run CFD-HOWL using Docker, use the following command. This command will start the container, execute the script, and ensure that the output is saved to your local file system:

```bash
docker run -it --rm -v $(pwd)/examples:/app/examples cfd-howl
```

## Step 4: Review the Output

After running the container, the output CGNS file will be available in your local machine's examples directory. To inspect the high-order data, you can open this file with visualization tools such as ParaView or Tecplot.

## Troubleshooting

If you encounter any issues, please refer to our [Troubleshooting](https://github.com/RayanDhib/CFD-HOWL/wiki/Troubleshooting) page for help.