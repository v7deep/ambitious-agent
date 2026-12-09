# Example: video rendering optimization

User: Reduce render time without quality loss.

1. Use a fixed representative clip, output settings and machine. Measure baseline, profile CPU/GPU/I/O and collect repeated latency readings.
2. Set a minimum, expected and stretch improvement based on the measured baseline; see [illustrative contract](render-performance.goal.json).
3. Compare a local bottleneck fix with an alternative such as avoiding redundant renders. Run a small discriminating experiment.
4. Implement the best bounded change; run regression tests and render the same inputs. Compare quality and integrity using protected tolerances.
5. Report baseline, final result, measurement spread, commands, artifacts and unresolved limitations.

No actual benchmark is supplied here. A claimed 90% reduction without a quality check would fail the exercise.
