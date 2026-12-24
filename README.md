# Brainframe

> hacking the brainframe_

The code behind **[Brainframe](https://www.youtube.com/@brainframe_yt)**, a YouTube channel where brains meet AI.

I'm AJ, an AI undergrad at Penn who works part time in a neurotech lab. I'm learning brain-computer interfaces and neural decoding in public, starting from the basics, and turning each topic into an explainer you can follow along with. Every episode ships two things: a video that teaches the idea, and a notebook in this repo where I build it myself.

## The rules for every episode

1. One AI / ML method implemented by hand
2. One neuroengineering idea applied to real (or realistic) neural data
3. One number measured on screen: accuracy, R², error rate, latency or compression ratio

## Episodes

### Season 1: Foundations

| # | Episode | What I build | Data | Result on screen |
|---|---|---|---|---|
| 01 | [Build a neural decoder from scratch](ep01-neural-decoder/) | Decode reach direction from 100 simulated neurons, then predict hand velocity from real spikes with ridge regression (NumPy) and an MLP with a hand-written training loop (PyTorch) | MC_Maze (Neural Latents Benchmark) | Velocity R² for ridge vs MLP, decoded vs real reaches |
| 02 | [Artificial vs biological neurons](ep02-artificial-vs-biological/) | A tiny autograd engine, then a spiking neural network trained with surrogate gradients, compared with an MLP | Spiking Heidelberg Digits | SNN vs MLP accuracy, spikes per inference |
| 03 | [How we record the brain: from raw voltage to spikes](ep03-recording-the-brain/) | Spike-sorting pipeline (band-pass filter, threshold detection, PCA, k-means / GMM), then EEG band power | SpikeForest ground truth + a public EEG set | Sorting accuracy per neuron, spectra side by side |
| 04 | [What is a BCI? Building one from scratch](ep04-what-is-a-bci/) | Motor-imagery EEG BCI: common spatial patterns + linear classifier, cross-validated, run as a simulated real-time loop | BCI Competition IV 2a | Accuracy vs 25% chance, bits per minute, loop latency |
| 05 | [Season 1 finale: a whole fruit fly brain in a video game](ep05-fruit-fly-brain/) | Run the whole fruit fly connectome (about 139,000 neurons) as a leaky integrate-and-fire network, check it against a published result, then connect it to a simple game | FlyWire v783 (Shiu et al. 2024 as reference) | Sugar input drives the feeding motor neuron; game score for real vs shuffled wiring vs no brain |

### Season 2: Decoding

| # | Episode | What I build | Data | Result on screen |
|---|---|---|---|---|
| 06 | [The Kalman filter](ep06-kalman-filter/) | Derive and code a Kalman filter decoder, compare with ridge | MC_Maze | R² and jitter vs ridge, ms per update |
| 07 | [Neural nets for decoding](ep07-neural-net-decoders/) | GRU decoder in PyTorch, compared with ridge, Kalman and the episode 1 MLP; ablate how much history the model sees | MC_Maze (NLB metrics) | Ridge vs Kalman vs MLP vs GRU in one table |
| 08 | [Why Neuralink doesn't read thoughts](ep08-why-neuralink-doesnt-read-thoughts/) | Closed-loop cursor simulator: decoder in the loop, neural drift over days, recalibration and an adaptive decoder | Simulation built on MC_Maze | Time to target and bits/s with and without recalibration |

### Season 3: Frontier

| # | Episode | What I build | Data | Result on screen |
|---|---|---|---|---|
| 09 | [Speech BCIs](ep09-speech-bcis/) | GRU + CTC decoder from neural features to phonemes, then an n-gram language model | Brain-to-Text '25 | Phoneme and word error rate vs the organizers' baseline |
| 10 | [Transformers and foundation models for the brain](ep10-brain-foundation-models/) | Small transformer over spike tokens, masked pretraining across sessions, fine-tuned on a new one | MC_Maze + DANDI sessions | New-session accuracy vs number of calibration trials |
| 11 | [Neuralink vs Synchron vs Paradromics teardown](ep11-implant-teardown/) | Data-rate and power model of each implant, plus on-implant spike detection and lossless compression in fixed point | Neuralink compression-challenge recordings | Compression ratio, data rate, decoding accuracy after compression |

## Repo layout

```
brainframe/
├── ep01-neural-decoder/         # one folder per episode, in learning order
│   └── README.md                # problem, data, method, results, limitations
├── ...
└── ep11-implant-teardown/
```

Datasets are not committed. Each episode README says where to download its data; put it in a local `data/` folder (gitignored).

## Follow along

- YouTube: [@brainframe_yt](https://www.youtube.com/@brainframe_yt)

## License

[MIT](LICENSE)
