# Week 9: Measuring Cloud Emissions

## Setup

- Google Colab, 30 November 2026; NVIDIA Tesla T4, 70 W power limit, 2 vCPUs.
- CPU reported as `Intel(R) Xeon(R) CPU @ 2.00GHz`, with no model number. Google Cloud's CPU platform documentation lists a 2.0 GHz base clock for the Skylake Xeon Platinum 8173M, so I assumed this chip (28 cores, 56 threads). Its TDP is listed as 205 W by WikiChip and 165 W by PassMark; I used 205 W. Estimated VM CPU power was therefore 205 × 2 / 56 = 7.32 W (5.89 W with 165 W). The chip identity is an inference, not something the VM reports.

## 1. GPU start-up cost

| Operation | Time (s) |
|-----------|---------:|
| Check GPU availability | 0.13383 |
| First GPU allocation | 0.25964 |
| Second GPU allocation | 0.00046 |

These start-up costs were measured once because the first CUDA initialisation only happens once per session; repeating the cell in the same session would measure an already-initialised GPU.

GPU state changed from P8 at 12 W to P0 at 28.92 W. Initialising CUDA added start-up time, and the allocated GPU consumed power even without training.

## 2. CPU vs. GPU performance

Matrix size: 5,000 × 5,000. Each run performed 10 multiplications on CPU (2.5 TFLOP) and 100 on GPU (25 TFLOP), with warm-up and GPU synchronisation.

### All runs

| Device | Run | Time (s) | GFLOP/s | Energy (J) | mJ/GFLOP |
|--------|----:|---------:|--------:|-----------:|---------:|
| CPU | 1 | 24.034 | 104 | 176 | 70.39 |
| CPU | 2 | 22.051 | 113 | 161 | 64.58 |
| CPU | 3 | 21.534 | 116 | 158 | 63.06 |
| GPU | 1 | 6.494 | 3,850 | 443 | 17.72 |
| GPU | 2 | 7.492 | 3,337 | 503 | 20.11 |
| GPU | 3 | 7.605 | 3,287 | 508 | 20.31 |

### Mean ± sample SD

Statistics use the rounded output values, n = 3.

| Device | Time (s) | GFLOP/s | Energy (J) | mJ/GFLOP |
|--------|---------:|--------:|-----------:|---------:|
| CPU | 22.540 ± 1.320 | 111.0 ± 6.2 | 165.0 ± 9.6 | 66.01 ± 3.87 |
| GPU | 7.197 ± 0.611 | 3,491.3 ± 311.6 | 484.7 ± 36.2 | 19.38 ± 1.44 |

The GPU achieved about 31.5 times the throughput and used about 71% less energy per GFLOP. Its higher total energy reflects ten times more work. GPU average power was 67.37 ± 0.74 W, about 96% of its 70 W limit.

CPU energy was estimated assuming full vCPU utilisation; GPU energy was measured by its hardware counter. Neither covers the whole VM.

Week 5's M1 GPU achieved about 800 GFLOP/s and 3.19 mJ/GFLOP. Colab had higher throughput but higher reported energy per GFLOP; matrix sizes and measurement scopes differed.

## 3. VM location

IP geolocation reported Las Vegas, Nevada, US. The notebook matched this to Google Cloud region `us-west4`.

## 4. Carbon intensity

Google's 2025 regional data:

| Region | Location | Grid intensity (gCO₂e/kWh) |
|--------|----------|---------------------------:|
| northamerica-northeast1 | Montréal: lowest | 11.36 |
| africa-south1 | Johannesburg: highest | 641.42 |
| europe-west8 | Milan: closest listed region to Slovenia | 202.03 |
| us-west4 | Las Vegas: this session | 360.00 |

The highest and lowest differed by 630.06 gCO₂e/kWh, about 56.5 times. Las Vegas had 65% Google carbon-free energy; this is separate from grid carbon intensity.

Using mean energy across three runs and 360 gCO₂e/kWh:

- CPU: 165.0 / 3,600,000 × 360 ≈ 0.0165 gCO₂e.
- GPU: 484.7 / 3,600,000 × 360 ≈ 0.0485 gCO₂e.

The CPU and GPU runs performed different amounts of work and measured different components. For comparison, my Week 2 notes used 198 gCO₂e/kWh for Slovenia in 2025.

### Live electricity comparison

Electricity Maps was checked on 30 November 2026, around 14:20–14:25 CET.

| Area | Live intensity (gCO₂e/kWh) | Annual reference | Main displayed generation |
|------|---------------------------:|-----------------:|---------------------------|
| Nevada Power Company | 510 | 360 | Gas: 2.1 GW |
| Slovenia | 314 | 198 | Nuclear: 0.7 GW; hydro and coal: 0.5 GW each |

Nevada also received 1.5 GW of imports. Its live carbon intensity was about 42% above the annual reference, while Slovenia's was about 59% higher. Slovenia's live intensity was lower than Nevada's.

These snapshots show why annual averages do not describe every hour. The live values were checked after the experiments, so they illustrate hourly variability rather than the intensity during the runs. The comparison is approximate because the annual references and live values use different data sources and, for Nevada, different regional boundaries.

## 5. Data transfer

MNIST file size: 11,490,434 bytes, approximately 11.5 MB.

### Transfer results

Values separated by slashes represent runs 1, 2 and 3.

| Transfer | Time (s) | Speed (MB/s) |
|----------|----------|--------------|
| Original storage → local | 8.264 / 5.709 / 2.154 | 1.390 / 2.013 / 5.334 |
| Local → Colab | 129.17 / 42.96 / 38.96 | 0.09 / 0.27 / 0.29 |
| Colab → local | approximately 2–3, visually observed | not measured |
| Original storage → Colab | 0.04 / 0.04 / 0.04 | 253 / 289 / 249 |

Mean ± sample SD, n = 3:

- Original storage → local: **5.376 ± 3.068 s**, **2.912 ± 2.120 MB/s**.
- Local → Colab: **70.36 ± 50.97 s**, **0.22 ± 0.11 MB/s**. Upload rates were **0.7 / 2.1 / 2.4 Mbit/s**, averaging **1.73 ± 0.91 Mbit/s**.
- Original storage → Colab: **263.7 ± 22.0 MB/s**. All three displayed transfer times were **0.04 s**; finer timing differences were hidden by rounding.

Direct storage-to-Colab downloading was fastest in these observations. For this task, downloading directly into Colab avoids the local upload step.

### Latency

Colab ping showed mean RTT **0.306 ms**, range **0.231–0.430 ms**, and **0% packet loss**.

| Traceroute origin | Destination hop | Final-hop RTTs (ms) |
|-------------------|----------------:|--------------------|
| Colab | 14 | 0.226, 0.216, 0.179 |
| Local computer | 13 | 19.012, 20.398, 21.236 |

The local route passed through university and ARNES routers. Mean final-hop RTT was approximately **20.22 ms locally**, compared with **0.21 ms from Colab**.

The routes resolved different destination IPs. Anycast means these results indicate proximity to responding Google endpoints, not the dataset's physical location. A `*` indicates an unanswered probe.

## 6. ML model training energy consumption

### Dataset preparation

Downloading took 7.2 s; decompression and CSV loading took 10.47 s. Loading was about 1.45 times slower, suggesting that improving decompression and parsing could reduce preparation time. Both steps occurred outside the training measurement window, and notebook output during each run was kept to a minimum.

ResourceLogger sampled CPU utilisation and GPU utilisation/power approximately every 0.2 s. CPU energy was estimated from utilisation; GPU energy was calculated by integrating measured power.

Idle baseline over 20 s: CPU 0.9 W (estimated), GPU 32.2 W (measured).

### All runs

| Loading | Device | Run | Epochs | Time (s) | Total energy (Wh) | Above idle (Wh) |
|---------|--------|----:|-------:|---------:|------------------:|----------------:|
| dataloader | CPU | 1 | 10 | 32.9158 | 0.3371 | 0.0344 |
| dataloader | CPU | 2 | 10 | 30.8195 | 0.3105 | 0.0271 |
| dataloader | CPU | 3 | 10 | 30.6588 | 0.3122 | 0.0302 |
| dataloader | GPU | 1 | 10 | 35.3777 | 0.3635 | 0.0382 |
| dataloader | GPU | 2 | 10 | 35.0970 | 0.3641 | 0.0413 |
| dataloader | GPU | 3 | 10 | 35.1029 | 0.3636 | 0.0408 |
| slices | CPU | 1 | 100 | 30.0173 | 0.3012 | 0.0252 |
| slices | CPU | 2 | 100 | 29.9313 | 0.3034 | 0.0281 |
| slices | CPU | 3 | 100 | 30.6666 | 0.3131 | 0.0311 |
| slices | GPU | 1 | 100 | 17.8537 | 0.1852 | 0.0210 |
| slices | GPU | 2 | 100 | 17.7093 | 0.1853 | 0.0225 |
| slices | GPU | 3 | 100 | 18.3214 | 0.1888 | 0.0203 |

### Carbon emissions comparison

Values are mean ± SD in gCO₂e, n = 3.

| Loading | Device | Las Vegas (360 gCO₂e/kWh) | Slovenia reference (198 gCO₂e/kWh) |
|---------|--------|-------------------------:|----------------------------------:|
| dataloader | CPU | 0.1152 ± 0.0054 | 0.0633 ± 0.0030 |
| dataloader | GPU | 0.1309 ± 0.0001 | 0.0720 ± 0.0001 |
| slices | CPU | 0.1101 ± 0.0023 | 0.0606 ± 0.0013 |
| slices | GPU | 0.0671 ± 0.0007 | 0.0369 ± 0.0004 |

Using Slovenia's reference intensity, the same energy would produce 45% lower emissions than in Las Vegas.

### Summary

Values are mean ± sample SD, n = 3.

| Loading | Device | Time (s) | Total energy (Wh) | Energy/epoch (mWh) | GPU utilisation (%) |
|---------|--------|---------:|------------------:|-------------------:|--------------------:|
| dataloader | CPU | 31.465 ± 1.259 | 0.3199 ± 0.0149 | 31.9933 ± 1.4930 | 0.03 ± 0.02 |
| dataloader | GPU | 35.193 ± 0.160 | 0.3637 ± 0.0003 | 36.3738 ± 0.0285 | 17.40 ± 0.41 |
| slices | CPU | 30.205 ± 0.402 | 0.3059 ± 0.0063 | 3.0588 ± 0.0632 | 0.04 ± 0.02 |
| slices | GPU | 17.962 ± 0.320 | 0.1864 ± 0.0020 | 1.8642 ± 0.0204 | 13.75 ± 0.24 |

The `dataloader` runs used 10 epochs and the `slices` runs 100, so total energy is not comparable between them; energy per epoch is the fair comparison. The GPU's idle draw (12 W in P8 and 28.92 W after CUDA initialisation in section 1, 32.2 W as the baseline measured here) explains why the unused GPU accounted for about 88% of total energy in the CPU runs.

### Observations

- With dataloader, the GPU was slower and used more energy per epoch. Low GPU utilisation suggests that feeding batches through Python limited performance.
- Slices reduced time per epoch by about 10.4 times on CPU and 19.6 times on GPU. Energy per epoch fell by about 90% and 95%, respectively. With slices, the GPU used about 39% less energy per epoch than CPU.
- In CPU runs, the unused GPU consumed about 87–88% of total energy, consistent with its high idle power. I would report total energy for the allocated resources, with above-idle energy as a supplementary measure of additional workload consumption.
- Mean emissions in Las Vegas were 0.1152 gCO₂e (dataloader CPU), 0.1309 (dataloader GPU), 0.1101 (slices CPU), and 0.0671 (slices GPU). At Montréal's 11.36 gCO₂e/kWh, the same energy would produce about 97% lower emissions.

## Limitations

- CPU energy depends on the assumed host model, TDP and equal power allocation across threads. These assumptions do not establish actual CPU power consumption.
- GPU measurements cover the GPU board. DRAM, SSD/NVMe storage, CPU package components (not visible through utilisation), networking, cooling and other infrastructure are excluded, so the results are estimates for a virtualised VM and do not represent whole-system energy or ground truth.
- Shared hardware and clock behaviour may affect results, but the causes of variation were not isolated. Three repeats provide only limited evidence.
- Logging adds overhead, and 0.2 s sampling misses faster power changes.
- Annual and live carbon intensities differ in time, methodology and geographical boundaries. Hardware manufacturing emissions are excluded.
- Upload timing includes file selection, and the return download was visually timed. Rounded wget times hide finer timing differences; curl and wget also use different timing windows, and wget's MB/s may be MiB/s, so transfer comparisons are approximate. Network energy was not measured.
- CPU/GPU workloads and Week 5 measurements differ in work or scope. Results from this session should not be generalised to other workloads.