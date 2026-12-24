# CLAUDE.md

## What this is

FSM, the Fourier Scan Matcher (Filotheou, Sergiadis, Dimitriou, "FSM: Correspondenceless scan-matching of
panoramic 2D range scans", IROS 2022). It finds the motion between two 360 degree 2D range scans without
matching points: the rotation comes from the Fourier transform of the ranges, the translation from the first
DFT coefficient of the range differences. C++11, no ROS.

## Layout

- `include/fsm.h`: the method, header only, namespace `FSMSM`. Entry point `FSMSM::Match::fmtdbh`.
- `src/sm.cpp`, `src/sm_node.cpp`, `include/sm.h`: test program `sm_node`. For every scan of `dataset/` it builds
  a closed environment, draws two random poses, computes both scans, adds noise, matches them and reports the error.
- `dataset/`: 778 scans, `dataset_<i>.txt` = a header line, 361 ranges in metres (one per line) and the pose x y theta.

## Build and run (upstream)

```bash
mkdir build && cd build && cmake .. && make     # needs CGAL (paper: 4.7), FFTW3, Boost, csm (pkg-config)
./sm_node 5 1 0 778 0.2 0.786 0.1 0 0 0 360 360 FSM 200 0 3 10 0 0
```

- `sm_node` reads `../dataset` and writes `../logs/FSM/<configuration>/...`, both relative to the current directory.
- The error files are written only when `LOGS` is defined (`cmake -DCMAKE_CXX_FLAGS=-DLOGS ..`), and the folders
  must exist before. Units: metres and radians.
- The paper uses 5 as the first argument (I = 5 per sampling degree); the example in the README uses 2.
- The random numbers come from `std::random_device`: two runs are never equal, so compare distributions.

## Docker (replication)

- `Dockerfile`: Ubuntu 16.04 (`ros:kinetic-perception`, used only for CGAL 4.7, PCL 1.7 and csm). Downloads the
  scans of the paper, the test program `s2msm_node` and part of the raw logs of the authors from
  `fourier-scan-matcher/scan-matching-tests` at commit `e219518` (partial download, about 0.5 GB of 6 GB).
- `docker/sparse.txt`: the files taken from that repository.
- `docker/demo/run_demo.sh`: A) `s2msm_node` on the five data sets of Fig. 4 of the paper; B) `sm_node` of this
  repository on the 778 bundled scans; C) `same_pairs`: `fsm.h` and the matcher of the test program on the same pairs.
- `docker/demo/compare.py`: comparison with Fig. 4 (`paper_fig4.csv`, read from the vector graphics of the PDF) and
  with the raw logs; the pass criterion is in its header. Ends with `[demo] RESULT: PASS` or `FAIL`.

```bash
docker build -t osrr/fourier-scan-matcher__fsm:demo .
docker run --rm --cpus=2 osrr/fourier-scan-matcher__fsm:demo
docker run --rm --cpus=2 -v "$PWD/out:/out" -e STRIDE=8 -e REPS=3 -e PAIRS=300 osrr/fourier-scan-matcher__fsm:demo
```

`STRIDE=1` uses every scan once (the paper: 10 times).
`/out` must be writable by user 1000. The default run has 1815 pairs per configuration, the long run 5676. The mean
orientation error depends on a few very large errors. With few samples its test is too strict: with `STRIDE=100`
(454 pairs) it can fail for more than 12 of the 240 values and the demo then prints FAIL.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/fourier-scan-matcher__fsm:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/fourier-scan-matcher__fsm:demo osrr/fourier-scan-matcher__fsm:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
