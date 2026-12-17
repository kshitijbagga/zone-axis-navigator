# Finding the [110] zone axis of AlGaAs/GaAs from one Kikuchi pattern

Challenge 1.28, Machine Learning for Microscopy Hackathon 2026.

## Fastest way to try it
**Live app: https://kshitijbagga.github.io/zone-axis-navigator/** (no installation; the Claude agent there needs your own API key in Claude settings).

Walkthrough video: [`ZAN-walkthrough.mp4`](ZAN-walkthrough.mp4).

Open `Kikuchi_alignment_studio.html` in a web browser. Nothing to install, and it works without internet. Click an example, open your own FluCam image, and read whether it can be aligned, on which zone axis, and how to tilt. The Orientation tab shows the crystal in 3D; the practice microscope lets you align a simulated sample. `Kikuchi_tilt_assistant.html` is the smaller original app for [110].

## Claude agent (optional)
In the Zone Axis Navigator, switch the chat to **Claude agent**. Claude reads the current result, can look at the pattern view, and operates the app through tools: examples, overlays, the practice microscope, the tilt series, exports. Changes to the instrument settings wait for your approval. It needs internet and either a Claude API key pasted into Claude settings, or the local bridge, which uses this computer's Claude sign-in so no key reaches the browser:

```
cd gui/agent
npm install
ant auth login        # or set ANTHROPIC_API_KEY
node bridge.mjs       # then open http://127.0.0.1:8787
```

Messages, the app state and the pattern view are sent to Anthropic; image files are not. The default model is Claude Opus 5.5 at medium effort, with server-side refusal fallback.

## Run the full analysis
1. Keep all files of this folder together.
2. Open `Kikuchi_110_v2.ipynb` and set `DATA` in the first code cell to the folder with the FluCam `.tif` files.
3. Run all cells (a few minutes on a laptop, no GPU needed). Figures and tables are written to `results/`.

File names must contain the tilt in hundredths of a degree, for example `FluCam CCD -077 +288 no haadf.tif` for alpha = -0.77 and beta = +2.88.

## Files
| File | Content |
|---|---|
| `Kikuchi_alignment_studio.html` | the Zone Axis Navigator (the file keeps its old name). It runs both notebooks in the browser: the all-zone-axes model (full orientation, alignability, every zone axis within the holder limits, 3D orientation view, digital-twin practice) and the [110] model with a larger interface, uncertainties, a tilt-series and calibration view, a user manual, the notebook's neural network running in the browser beside the dictionary fit, and a chat with two modes: an offline assistant, and an optional Claude agent that operates the app |
| `gui/` | sources of the Zone Axis Navigator, with its own guide in `gui/README.md`. `gui/sources.json` names the pipeline files the page is built from; `python gui/build.py` rebuilds the page from them. `gui/agent/` bundles the Anthropic SDK (`npm install && npm run build`) and holds the optional local bridge (`node bridge.mjs`) |
| `Kikuchi_tilt_assistant.html` | the Tilt Assistant, a browser app with the same dictionary search and fit |
| `Kikuchi_110_v2.ipynb` | the complete [110] pipeline |
| `Kikuchi_GaAs_all_zone_axes.ipynb` | the all-zone-axes pipeline: orientation from any pattern, tilt to every reachable zone axis, digital twin |
| `abtem_patches.npz.zip`, `cnn_all_orientations.pt.zip`, `abtem_test_patterns.npz.zip` | its abTEM patches (the master pattern is stitched from them), its trained network and its 56 held-out test patterns. Plain `.npz` / PyTorch files despite the `.zip` name |
| `GaAs_001.xsf` … `GaAs_123.xsf` | its GaAs cells for the seven simulated zone axes |
| `AlGaAs_110.xsf` | AlGaAs crystal built with Atomsk, beam along [110], for the [110] notebook. Its GaAs crystal is `dump/GaAs_110_v2.xsf`: the name `GaAs_110.xsf` is now taken by the all-zone-axes unit cell |
| `kikuchi_masters.npz` | dynamical master patterns from abTEM (frozen phonons, 300 kV, 48 nm) |
| `kikuchi_cnn.pt` | weights of the neural network, trained only on simulated patterns |
| `kikuchi_abtem_test.npz` | 36 separate abTEM patterns with known tilt, up to 8.3 degrees, used only for testing |
| `dump/` | files no longer used (earlier notebook versions, identical `_v2` copies); see `dump/README.md` |

## Repeat the simulations or the training
Set `RUN_ATOMSK`, `RUN_ABTEM` or `RUN_TRAIN` to `True` in the first code cell. This overwrites the supplied files, so keep a copy.

## Limits
- The beta measurement is repeatable, but the beta labels in the file names do not match the pole movement, so the absolute beta is provisional.
- The layer composition (x = 0.3) and thickness (48 nm) are assumed.
- The closed loop and the practice microscope are simulations.
- The holder limits used to decide which zone axes are reachable (±30° in α and β) are assumed; set them in the studio's Instrument settings.
- The offline assistant of the Zone Axis Navigator matches questions and commands and searches its manual; it is not an AI chat. The Claude agent is an AI chat, but needs internet and a key, and takes its numbers from the app's analysis.

## Software
Atomsk, abTEM, ASE, orix, PyTorch, NumPy, SciPy, pandas, Matplotlib, tifffile.
