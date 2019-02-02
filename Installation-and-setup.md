This is a dashboard built to control my **Ender3 3D printer**.
Since it is based upon [Octoprint](https://octoprint.org/), it could work, as it is, on other printers. But you need to check and eventually modify.

Steps:
1. On a RPI 3 install **Octoprint** using the **Octopi** distribution
2. Setup Octoprint for your printer
3. Connect to the printer with USB cable and verify that you can remotely manage the printer
4. Install **NodeRED** on the PI (see: https://nodered.org/docs/getting-started/)
5. Install the NodeRED flow from this repository
6. Change in the flow: **IP address** and **API key**

Should be all!