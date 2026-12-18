# LeakHunter

LeakHunter is the research implementation accompanying **Exposing
Resource-Exhaustion DoS Vulnerabilities with Leak-Oriented Minimum Path Covers**,
published at the 35th USENIX Security Symposium (USENIX Security 2026).
Read the paper on the [USENIX website](https://www.usenix.org/conference/usenixsecurity26/presentation/zhan),
where the artifact appendix is also available.

## Download

**This repository does not contain the code.** To download the source code,
datasets and Docker image, go to Zenodo:

**[https://doi.org/10.5281/zenodo.21164022](https://doi.org/10.5281/zenodo.21164022)**

The record contains one archive, `LeakHunter_upload.zip` (about 4.6 GB), which
unpacks into two directories:

```text
Docker/leakhunter-ae-docker.tar   Prebuilt Docker image (about 4.5 GB)
source/                           Source code, datasets, runnable demo, Dockerfile
```

## Overview

Resource leaks are failures to release scarce resources that the garbage
collector does not manage, such as file descriptors, sockets and database
connections. They are a pervasive root cause of resource-exhaustion DoS risks
in Java programs.

Prior approaches typically enumerate execution paths to identify resources that
are not properly released. However, exceptions can trigger non-local control
transfers that bypass resource releases, and exhaustive path enumeration can
cause path explosion, which significantly reduces the practicality of existing
methods.

LeakHunter is a Java resource leak detector. For each method, it uses an LLM to
extract resource operations (acquire, release, validate, throw), builds an
iCFG of the method that includes exception flows,
selects paths with a leak-oriented minimum path cover (LMPC), and checks the
selected paths for resources that are not released. For more details, please
read our paper.

## Requirements

**Docker run** (recommended): Docker only. No additional environment setup is
required. As defined in `source/Dockerfile`, the image is based on
`python:3.9-slim` and contains the Python dependencies, Graphviz and OpenJDK 21.

**Native run**:

- **Python 3.9+**. A virtual environment (venv or conda) is recommended.
- The Python packages in `source/requirements.txt`, plus `openpyxl` for reading
  the JLeaks Excel table (`run.py` installs both).
- Optional: Graphviz, with `dot` on `PATH`, for CFG visualization.

**LLM API key**: the full DroidLeaks and JLeaks benchmarks need at least one
valid API key. The runnable demo does not; see [Runnable demo](#runnable-demo).

## Configure the LLM API key

The keys are set in `src/llms.py`:

```python
OPENAI_KEY = "YOUR KEY"
ANTHROPIC_KEY = "YOUR KEY"
HUGGINGFACE_KEY = "YOUR KEY"
```

Replace at least one `"YOUR KEY"` with a valid key before running the full
benchmarks. If all three are left as `"YOUR KEY"`, the DroidLeaks and JLeaks
scripts print an `[ERROR]` message and stop.

## Run with Docker

Download and unzip `LeakHunter_upload.zip` from Zenodo, enter the `Docker/`
directory, and load the image:

```sh
docker load -i leakhunter-ae-docker.tar
```

A successful import prints output similar to `Loaded image: leakhunter-ae:latest`.
Confirm that the image is available:

```sh
docker images leakhunter-ae
```

Start a container. It opens a bash shell in the LeakHunter directory
(`/leakhunter`):

```sh
docker run -it --rm leakhunter-ae:latest
```

Inside the container, run the demo or the benchmarks:

```sh
python runnableDEMO/scan_droidleaks_demo.py   # DroidLeaks demo, no API key needed
python src/scan_droidleaks_mpc.py             # DroidLeaks, needs an API key
python src/scan_jleaks_mpc.py                 # JLeaks, needs an API key
```

For the full benchmarks, set a key in `src/llms.py` inside the container
first, for example:

```sh
sed -i 's/^OPENAI_KEY = "YOUR KEY"/OPENAI_KEY = "<your-openai-key>"/' src/llms.py
```

With `--rm`, the container and any change made in it are discarded when you
exit.

## Run natively

From the unpacked `source/` directory:

```sh
python -m venv .venv
. .venv/bin/activate              # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip install openpyxl
```

Configure an API key as described above, then run:

```sh
python runnableDEMO/scan_droidleaks_demo.py   # DroidLeaks demo
python src/scan_droidleaks_mpc.py             # DroidLeaks
python src/scan_jleaks_mpc.py                 # JLeaks
```

Alternatively, `run.py` installs the dependencies (including `openpyxl`) and
runs the selected scans. The flags can be combined:

| Command | Effect |
| --- | --- |
| `python run.py` | Install dependencies only |
| `python run.py --droidleaks-demo` | Install dependencies and run the DroidLeaks demo |
| `python run.py --droidleaks` | Install dependencies and run DroidLeaks |
| `python run.py --jleaks` | Install dependencies and run JLeaks |
| `python run.py --droidleaks --jleaks` | Install dependencies and run both benchmarks |

## Runnable demo

`runnableDEMO/` contains a small, curated subset of DroidLeaks for a quick
functional check of the detection pipeline. It has 10 cases: 5 buggy methods
that leak a resource and the 5 corresponding fixed methods.

- Buggy code is expected to be reported as `LEAK` (true positive).
- Fixed code is expected to be reported as `NO LEAK` (true negative).

The demo replays pre-recorded LLM answers from
`runnableDEMO/DroidLeaks-refined_demo.csv`, so it makes no API call and runs
without an API key.

## Output

- Each script runs these steps: load the dataset entries; extract resource
  operations with the LLM; build and analyze the iCFG; apply LMPC; check the
  selected paths for leaks; and report results and metrics.
- The detection result for each case is printed to the console as it is
  produced, and the same output is written to a timestamped log file in the
  working directory.
- After the run completes, the detection metrics are calculated and printed.
- CFG visualizations are off by default. Set `DEBUG_VISUALIZE = True` in
  `src/llm4leak.py` to save them to `cfg_output-debug/` (requires Graphviz).

## Datasets

The Zenodo archive includes the datasets used in our evaluation:

- **JLeaks**: bug-fix method pairs from real-world Java projects, covering
  resource types such as `InputStream`, `OutputStream`, `Cursor` and `Socket`.
- **DroidLeaks**: Android-specific resource leak cases.

## Source layout (in the Zenodo archive)

```text
source/
|-- Dockerfile                  Definition of the Docker image
|-- requirements.txt            Required Python packages
|-- run.py                      Unified runner (install + run scans)
|-- src/
|   |-- llm4leak.py             Core detection pipeline (LLM extraction + iCFG + LMPC)
|   |-- mpc.py                  LMPC: minimum path cover and leak-path detection
|   |-- cfg2.py                 iCFG construction from Java method code
|   |-- cfgGraph.py             iCFG analysis: resources, exception flows, branches, loops, pruning
|   |-- llms.py                 Unified LLM interface (OpenAI, Anthropic, Hugging Face) and API keys
|   |-- intention.py            Resource operation types (acquire/release/validate/throw)
|   |-- prompts.py              LLM prompt templates
|   |-- prompt_pure_code.py     Code repair prompt templates
|   |-- scan_droidleaks_mpc.py  DroidLeaks evaluation script
|   `-- scan_jleaks_mpc.py      JLeaks evaluation script
|-- dataset/
|   |-- DroidLeaks/
|   |   |-- DroidLeaks.csv      DroidLeaks dataset table
|   |   `-- files/              Java samples (bug-*.java / fix-*.java)
|   `-- JLeaks/JLeaksDataset/
|       |-- JLeaks.xlsx         JLeaks annotation table
|       |-- all_bug_files/      Buggy files
|       |-- all_fix_files/      Fixed files
|       |-- bug_method/         Buggy methods
|       `-- fix_method/         Fixed methods
`-- runnableDEMO/
    |-- scan_droidleaks_demo.py     Demo script
    `-- DroidLeaks-refined_demo.csv Demo subset with pre-recorded LLM answers
```

## Patches

Upstream patches that fix resource leaks:

| Project | Fix | Leaks fixed |
| --- | --- | --- |
| AntennaPod/AntennaPod | [8a14c6e](https://github.com/AntennaPod/AntennaPod/commit/8a14c6e1fe6ca6d3aa0d34c6499ff42eab67c21e) | 4 |
| sadicii/afwall | [eadf5e4](https://github.com/sadicii/afwall/commit/eadf5e48b8c27c207a8349ab2e5c7d02a6ec2c57) | 2 |
| MuntashirAkon/AppManager | [401b1c0](https://github.com/MuntashirAkon/AppManager/commit/401b1c02548c7da48c3b97af2d215d107afa8991) | 1 |
| nhirokinet/bluelineconsole | [PR #430](https://github.com/nhirokinet/bluelineconsole/pull/430/changes/1c210928b373b5a642a98e8c6ffc4565782ad902) | 6 |
| billybox1926-jpg/termux-app | [a8390f9](https://github.com/billybox1926-jpg/termux-app/commit/a8390f92ce60c7c777055758968f0a062642bdfb) | 1 |

## License

The Zenodo record ([10.5281/zenodo.21164022](https://doi.org/10.5281/zenodo.21164022))
is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
