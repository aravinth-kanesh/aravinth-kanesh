<h1 align="center">Aravinth Kaneshalingam</h1>

<p align="center">
  I like taking things apart until I understand exactly how they work.<br>
  For my final year project that was a compiler, now it's LLMs.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/aravinth-kaneshalingam">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="mailto:aravinth_kanesh@hotmail.com">aravinth_kanesh@hotmail.com</a>
</p>

---

## Projects

### [Fuzzing the Poly/ML Compiler](https://github.com/aravinth-kanesh/polyml-fuzz)

`C` `AFL++` `LLVM` `AWS Graviton`

The first systematic coverage-guided fuzzing framework for Poly/ML on ARM64, testing the compiler in the trusted core of the Isabelle/HOL proof assistant.

- Ran 23M compiler executions over 7 days with ASan and UBSan, including a campaign with my own grammar-aware mutator.
- Uncovered 3 distinct defects, including a type-safety bug that ran integer machine code on floats, [confirmed and fixed upstream](https://github.com/polyml/polyml/issues/272).
- Traced an ARM64-only pointer overflow to a signed/unsigned conversion and [proposed a one-line fix](https://github.com/polyml/polyml/pull/294).
- Awarded 84% as my final-year dissertation.

### [DCache](https://github.com/aravinth-kanesh/distributed-cache)

`Go` `Redis protocol` `Prometheus`

A Redis-compatible in-memory cache with 80+ commands, serving 120,000+ GETs a second over TCP at under 1ms p99. It recovers from an append-only log and checksummed snapshots, restoring 100,000 keys in under a second after a forced kill.

### [Crux](https://github.com/aravinth-kanesh/crux)

`C++` `CMake`

A Rubik's cube solver that always finds the shortest solution, typically cracking 12-move scrambles in about 10ms. It precomputes 215M cube positions into four pattern databases (about 100MB) to prune a multithreaded IDA* search.

### [Crunchyroll Speed Controller](https://github.com/aravinth-kanesh/crunchyroll-speed-controller)

`JavaScript` `Chrome Extension`

Plays Crunchyroll at up to 16x speed, with per-show memory and custom shortcuts. It finds the video in three stages and restores your speed when the player resets it, backed by 98 automated tests.

### [Auteur](https://github.com/aravinth-kanesh/auteur)

`Python` `FastAPI` `React` `ChromaDB`

An AI film buff that's seen everything you have. Log and rate films, then ask it anything about your taste: a local LLM streams answers grounded in your watch history.

## Experience

**Graduate Software Engineer, UnderwriteMe** · Sep 2026 - Present

Building and evaluating the LLM pipelines behind AI Engine. Give it hundreds of pages of medical records and it pulls out what matters, catches what doesn't add up and suggests a decision for every product applied for.

**Research Fellow, King's College London** · Jun 2026 - Sep 2026

- Built [Ante](https://github.com/aravinth-kanesh/ante), a full-stack AI mock interview platform (FastAPI, React, TypeScript, PostgreSQL) now being evaluated by the university's careers service.
- Engineered an LLM interviewer that asks adaptive follow-ups based on each answer, the student's CV, the job description and company research.
- Grounded delivery feedback in real measurements, using Whisper for pace and filler words, and in-browser computer vision for eye contact and posture.
- Backed it with 300+ automated tests in CI.

**Software Engineer Intern, The Kusp Hub** · Jun 2025 - Sep 2025

- Built and deployed [Career Pathways](https://discover.thekusphub.com/), a live web app (Python, Flask) that matches your CV to creative industry jobs.
- Cut matching time from 75 seconds to under 2 (-97%) with a two-stage semantic search and precomputed job vectors.
- Built the LLM pipeline that turns CVs into structured data, extracting skills at 97%+ accuracy, even from messy multi-column PDFs.
