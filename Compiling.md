
 * [Using espQToggle Builder](#using-espqtoggle-builder)
 * [Manual Compiling](#manual-compiling)

---


## Using espQToggle Builder

[espQToggle Builder](https://hub.docker.com/repository/docker/qtoggle/espqtoggle-builder) is a specially crafted Docker image that contains everything needed to build espQToggle.

### Requirements

 * a Linux or Unix-like machine (Windows may work but commands may need to be adjusted)
 * Docker engine
 * git

### Steps

 1. Clone the source code:

        git clone https://github.com/qtoggle/espqtoggle.git /path/to/espqtoggle

 2. Run the `espqtoggle-builder` Docker container:

        docker run -it --rm -v /path/to/espqtoggle:/src qtoggle/espqtoggle-builder

 3. It should generate the following files:

        /path/to/espqtoggle/build/user{1,2}.bin
        /path/to/espqtoggle/build/firmware-${flash_mode}-${flash_freq}.bin

## Manual Compiling

### Requirements

### Steps
