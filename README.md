## Priyanshi Sharma

B.Tech CSE (AI & ML), 3rd year, Lloyd Institute of Engineering and Technology, Greater Noida. Google Summer of Code 2026 contributor with the STE||AR Group (HPX).

I work on two things: C++26 reflection for a distributed runtime, and what public data can and cannot reveal about the batteries of 2026 Formula 1 cars.

### ERS-Lens: the hidden batteries of 2026 Formula 1 cars

Almost half of a 2026 F1 car's power comes from a battery that the public data never shows. ERS-Lens asks what can be known at all, measures that, and writes its predictions down before the data that tests them.

- Shows that speed alone cannot reveal battery use: two legal cars can drive the same straight at the same speed with 2.53 MJ of difference, 63% of the battery window
- Tested blind on a real electric car (public Laguna Seca recording, estimate sealed first): median error 6.7% on battery energy per lap; one of three laps fell outside its range
- Two independent solvers: dynamic programming in C++, CUDA and JAX, checked by a whole-lap nonlinear program
- Every hypothesis, mistake and withdrawn claim stays in a public log; about 500 tests, including tests of the numbers in the text
- The whole 2027 season is forecast under a protocol fixed in advance ([OSF registration](https://osf.io/fh6mx), [Zenodo](https://doi.org/10.5281/zenodo.24238738))

Repo: [github.com/Priyanshi507/ers-lens](https://github.com/Priyanshi507/ers-lens) · Live site: [priyanshi507.github.io/ers-lens](https://priyanshi507.github.io/ers-lens/)

### GSoC 2026: C++26 reflection for HPX

Replacing the macro boilerplate for HPX actions with static reflection.

```cpp
// Before
HPX_PLAIN_ACTION(app::compute, compute_action)
HPX_REGISTER_ACTION_DECLARATION(compute_action)
HPX_REGISTER_ACTION(compute_action)

// After: one line, auto-registration
using compute_action = hpx::actions::reflect_action<^^app::compute>;
```

- Merged PRs: `reflect_action`, `reflect_component_action`, `reflect_component_direct_action`, `reflect_direct_action`, compile-time benchmarks, CI workflow fixes, migration guide
- Reflection path about 1.2-1.4x faster than macro expansion at runtime (Release, GCC 16.0.1 trunk)
- Fully backwards compatible: existing `HPX_PLAIN_ACTION` code needs no changes

Repo: [github.com/Priyanshi507/hpx-gsoc-2026](https://github.com/Priyanshi507/hpx-gsoc-2026)

### Other open source

- **Spack** (HPC package manager): merged PRs in [spack-packages](https://github.com/spack/spack-packages) (#7204, #7205); reviewed the PURL support for SPDX SBOMs in spack/spack#53193
- **RISC-V Unified Database:** documented the `sext` IDL function (riscv-unified-db#2260, merged)

### Skills

**Languages:** Python, C++20/26, SQL, PHP, JavaScript
**C++ depth:** templates, CRTP, consteval, C++26 reflection (`std::meta`, P2996)
**Systems and tools:** distributed computing (HPX), JAX, CUDA, CMake, Docker, GitHub Actions

### Contact

GitHub: [Priyanshi507](https://github.com/Priyanshi507) · LinkedIn: [priyanshi-sharma](https://linkedin.com/in/priyanshi-sharma-62a431337)
