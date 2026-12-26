# AGI Mesh Benchmark Agent

A small, public GitHub Actions consumer for manually running the performance benchmarks in [`alexandrepedrosaai/Windows-AGI-Mesh`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh).

## Run a benchmark

Open **Actions → Run Windows AGI Mesh benchmark → Run workflow**. Choose `all`, `reasoning`, or `serialization`, then select an iteration count from 1 to 1,000,000. Runs are manual only; this repository does not schedule benchmarks or publish packages.

The called reusable workflow and source checkout are both pinned to the same immutable Windows-AGI-Mesh commit SHA. Results are performance measurements (such as elapsed time and throughput), not evaluations of AGI capability or intelligence. Each run uploads its log as a GitHub Actions artifact for 14 days.

## Source

Reusable workflow: [`agi-mesh-benchmark-agent.yml`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/595c78cfbce664decc78ca9f817a92cf2d5b3cf8/.github/workflows/agi-mesh-benchmark-agent.yml)
