# HRG Model: user guide (Windows)

HRG Model runs the SAFIRE hemispherical resonator gyroscope reduced-order model on your own PC. You do not need Python or anything else installed. Everything runs on your computer, and nothing is sent over the internet.

## 1. Get it and start it

1. Unzip `HRG-Model-<version>-windows.zip` anywhere, for example to your Desktop or Documents. Keep the **HRG Model** folder together, because the program needs every file in it.
2. Open the **HRG Model** folder and double-click **HRG Model.exe**.
3. A black window opens, and then the model opens in your web browser (Edge, Chrome or Firefox).

**The first time**, Windows may say *"Windows protected your PC"*. That's because the program isn't signed by a known publisher. Click **More info**, then **Run anyway**. Your antivirus may also take a few seconds to scan it.

**If the browser doesn't open**, copy the address shown in the black window into your browser. It looks like `http://127.0.0.1:8765/`.

**Keep the black window open** while you work. Closing it stops the model. If you double-click the exe again while it's running, the open copy comes back up in the browser.

## 2. A typical session

The tabs along the top follow the order of the work. You can skip any tab you don't need: the model always runs with whatever is loaded.

### Parameters

![Parameters tab](img/params.png)

- **Preset** loads a reference design. Pick one and press **Load preset**.
- Type over any value, then press **Apply changes**. The grey tag next to each value shows where it came from: default, preset, user, COMSOL or electronics.
- **Save session** downloads everything (values, imports and electronics) as one `.json` file. **Load session** restores it later, including on another PC.

### Modal (COMSOL M) and Electrostatics (COMSOL E)

These tabs import COMSOL results. Each tab has a **template** link that shows the expected file format, filled in with values for the current geometry. After an import, the tab lists any checks that failed, such as an unexpected symmetry or a sign convention.

### Electronics (SPICE)

![Electronics tab](img/el_spice.png)

Pick one way to work out each pad's readout and drive channels:

- **Analytic preamplifier** is quick and needs nothing else.
- **ngspice command line** runs the same circuit in ngspice, which is included in the app. The two methods agree to better than 0.001 %.
- **Import CSV** takes channels from another simulator or from bench measurements.

Leave **use these channels in the model** ticked to apply them. **Back to ideal channels** undoes that. The **PySpice** button only works when running from Python, not in the Windows app.

### Simulation

![Simulation tab with results](img/sim_result.png)

1. Choose the **Mode**: whole-angle tracking, free precession or force rebalance.
2. Choose the **Input profile**: constant rate, rate step, ramp-hold-ramp, sinusoid or your own time/rate table. Then fill in its times and rates.
3. Set **Duration** and the loop settings, then press **Run**. The bar shows progress, and **Cancel** stops the run.

The results are a summary table, plots, an optional Allan deviation, and **download time series (CSV)**. A yellow note means something worth checking, such as the drive hitting its limit.

As a guide, a 10 s run at a 1 ms step takes under a second, and 600 s at 10 ms takes about 2 s.

### Report

![Report tab](img/rep.png)

This tab shows the design calculations for whatever is loaded, with pass or fail checks. You can download it as Markdown.

## 3. Where files go

Every download (sessions, CSV results, reports, templates and the SPICE netlist) goes to your browser's **Downloads** folder. The app doesn't save anything by itself. Use **Save session** before closing if you want to come back to your work.

## 4. Stopping

Close the black window. Any run in progress is stopped, and the browser page stops responding. That's expected.

## 5. If something goes wrong

| What you see | What to do |
|---|---|
| "Windows protected your PC" | Click **More info**, then **Run anyway**. |
| The black window flashes and closes | Make sure you unzipped the whole download, rather than running the exe from inside the zip. If it still closes, run it again. The window now stays open with an error message, so you can copy that message to the developer. |
| The browser doesn't open | Copy the address from the black window into a browser. |
| The page says it can't connect | The black window was closed. Double-click **HRG Model.exe** again. |
| The address isn't port 8765 | Another program was already using that port, so the app picked a free one. Use the address shown. |
| Antivirus quarantines the exe | Restore it and allow it. Programs packaged this way are sometimes flagged by mistake. |
| SPICE says ngspice wasn't found | Use the full unzipped **HRG Model** folder. ngspice is inside `_internal\ngspice`. |

## 6. Version

The black window shows the app version and the model revision, for example `SAFIRE HRG Model 1.0.0 (model Rev K ...)`. Please quote both when you report a problem.
