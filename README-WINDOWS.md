### Windows

#### Install python + git
- Install python >= 3.9 and git
- If you install python from microsoft store, "python setup.py install" will fail, but that step isn't required.
- WIN+R ```cmd```

#### Install Winfsp (for fuse)
Download and install [here](https://winfsp.dev/rel/)

#### Grab files and install
```shell
git clone https://github.com/bkerler/mtkclient
cd mtkclient
pip3 install -r requirements.txt
```

#### USB driver (including USB 3.x ports)
USB 3.x ports are backward compatible with the USB 2/full-speed device used by
MediaTek bootroms; no USB 2 port is required. Install the normal MTK Serial
Port driver (or use the default Windows COM Port driver, with no warning icon).
The client now uses libusb's native Windows backend by default, which works
with xHCI/USB 3 controllers.

UsbDk is only needed if the native backend cannot claim the device. If you
install it, test with `UsbDkController -n` and check for `0x0E8D 0x0003`.
A different cable, avoiding an unpowered hub, and holding the device's boot
key while connecting are still important troubleshooting steps.

#### Building wheel issues (creds to @Oyoh-Edmond)
##### Download and Install the Build Tools:
    Go to the Visual Studio Build Tools [download](https://visualstudio.microsoft.com/visual-cpp-build-tools) page.
    Download the installer and run it.

###### Select the Necessary Workloads:
    In the installer, select the "Desktop development with C++" workload.
    Ensure that the "MSVC v142 - VS 2019 C++ x64/x86 build tools" (or later) component is selected.
    You can also check "Windows 10 SDK" if it’s not already selected.

###### Complete the Installation:
    Click on the "Install" button to begin the installation.
    Follow the prompts to complete the installation.
    Restart your computer if required.