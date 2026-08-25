# Projects

---

## autograd

[![autograd](https://github.com/CDow87/autograd/raw/main/docs/images/backprop_hero.png)](https://github.com/CDow87/autograd)

A neural network framework built from scratch — no PyTorch, no TensorFlow. Implements automatic differentiation via a dynamic computation graph, a full layer library (Conv2d, BatchNorm, Dropout, residual blocks), and multiple optimizers (Adam, AdamW, 1cycle LR). GPU acceleration across three backends: NumPy (CPU), CuPy (CUDA), and Apple MLX (Metal). Demos: MNIST CNN (~99% in 12 epochs) and CIFAR-10 MiniResNet (~85% in 50 epochs).

`Python` &nbsp;·&nbsp; `automatic differentiation` &nbsp;·&nbsp; `deep learning` &nbsp;·&nbsp; `GPU`

**[→ View on GitHub](https://github.com/CDow87/autograd)**

---

## pgpEvo

[![pgpEvo](https://github.com/CDow87/pgpEvo/raw/main/docs/images/timeline.png)](https://github.com/CDow87/pgpEvo)

Five working implementations of encrypted messaging tracing the real history of the field — from PGP 1991 to post-quantum hybrid KEM. Each layer is written from scratch against raw cryptographic primitives: RSA + no integrity (classic), ECDH + MDC (RFC 4880), mandatory AEAD (RFC 9580), simplicity-first design (age v1), and X25519 + ML-KEM-768 (post-quantum). Each layer makes one or two targeted improvements over the previous, making the attack surface changes concrete.

`Python` &nbsp;·&nbsp; `cryptography` &nbsp;·&nbsp; `post-quantum` &nbsp;·&nbsp; `OpenPGP`

**[→ View on GitHub](https://github.com/CDow87/pgpEvo)**

---

## SnakeAI

[![SnakeAI](https://github.com/CDow87/SnakeAI/raw/main/docs/images/side.png)](https://github.com/CDow87/SnakeAI)

Trains and compares two DQN agents to play Snake on a headless 20×20 grid. The `PureDQNAgent` uses epsilon-greedy exploration, experience replay, and a target network. The `HeuristicDQNAgent` extends the same backbone with death masking (never pick an immediately lethal move if a safe one exists) and flood-fill bias (prefer moves with more open space, active once epsilon drops below 0.4). Includes a pygame side-by-side visual demo.

`Python` &nbsp;·&nbsp; `reinforcement learning` &nbsp;·&nbsp; `DQN` &nbsp;·&nbsp; `PyTorch`

**[→ View on GitHub](https://github.com/CDow87/SnakeAI)**

---

## PenTest

[![PenTest](docs/images/pentest.png)](https://github.com/CDow87/PenTest)

A personal reference collection of web application security payloads, bypasses, and penetration testing resources organized by vulnerability category. Covers 35+ categories: SQLi, XSS, SSRF, XXE, SSTI, JWT attacks, insecure deserialization, OAuth abuse, Kubernetes misconfigurations, SAML bypass, and more. Each category includes exploitation techniques, Burp Suite Intruder wordlists, and supporting files. Also covers AD, AWS/Azure cloud, Linux privesc, Docker, and Cobalt Strike methodology.

> For authorized security testing and educational purposes only.

`Python` &nbsp;·&nbsp; `web security` &nbsp;·&nbsp; `payloads` &nbsp;·&nbsp; `penetration testing`

**[→ View on GitHub](https://github.com/CDow87/PenTest)**

---

## golangScaffold &nbsp;&amp;&nbsp; PythonScaffold

[![Scaffolds](docs/images/unified.png)](https://github.com/CDow87/golangScaffold)

Production-ready backend scaffolds in Go and Python.

**[golangScaffold](https://github.com/CDow87/golangScaffold)** — `cmd` + `internal` layout, Go 1.22 pattern-based routing via `net/http`, versioned handlers, env-var config, OS-aware platform tuning.

**[PythonScaffold](https://github.com/CDow87/PythonScaffold)** — FastAPI + `uv`, `src` layout, versioned API routing, pydantic-settings config, auto asyncio/uvloop selection per platform.

`Go` &nbsp;·&nbsp; `Python` &nbsp;·&nbsp; `FastAPI` &nbsp;·&nbsp; `REST API` &nbsp;·&nbsp; `scaffold`

**[→ golangScaffold](https://github.com/CDow87/golangScaffold)** &nbsp;&nbsp; **[→ PythonScaffold](https://github.com/CDow87/PythonScaffold)**
