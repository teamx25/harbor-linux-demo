# Harbor · Linux dashboard demo

![Harbor dashboard with a storage warning](Harbor-dashboard.png)

Download this repository as a ZIP, extract it and open **index.html** in your browser. Switch between three simulated workloads. At 80% usage a reading turns amber. All data is fictional. The demo reads no system data and needs no server.

For example, select **Memory pressure**. The host has 1.4 GiB available. Compare that with **Typical load** before deciding whether one high reading warrants further investigation.

## Generate your own report

The [full Harbor toolkit ($19)](https://halfaoui.gumroad.com/l/albsk) includes Python source for generating static reports, checking a TLS certificate, writing an Nginx reverse proxy configuration and creating verified archives. The scenario buttons are exclusive to this demo.

Example with the paid toolkit on Linux and Python 3.11 or newer

~~~sh
python3 harbor.py report host-check.html --mount /
~~~

Keep real reports private. Portable tests passed on Windows. Live Linux, Nginx and systemd checks remain pending.
