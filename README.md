# BenchmarkDotNetTest

A small playground for [BenchmarkDotNet](https://benchmarkdotnet.org/), comparing the performance of two classic sorting algorithms — **Bubble Sort** and **Insertion Sort** — on the same fixed input.

The goal here isn't the sorting algorithms themselves, but how to set up and run a micro-benchmark suite with BenchmarkDotNet: attribute-based benchmark methods, running in Release mode, and reading the generated summary table.

## What's benchmarked

`BenchmarkDotNet/BenchMarkTest.cs` defines two `[Benchmark]` methods, each sorting the same 7-element `int[]`:

```csharp
[Benchmark]
public int[] BubbleSort() { /* ... */ }

[Benchmark]
public int[] InsertionSort() { /* ... */ }
```

`Program.cs` just kicks off the run:

```csharp
var summary = BenchmarkRunner.Run<BenchMarkTest>();
```

## Running it

BenchmarkDotNet requires a **Release** build (it will refuse to produce meaningful numbers in Debug):

```bash
cd BenchmarkDotNet
dotnet run -c Release
```

The run takes about a minute — BenchmarkDotNet does pilot runs, warmup iterations, and then the actual measured iterations per method to produce statistically stable results.

### Sample output

```
| Method        | Mean     | Error    | StdDev   |
|-------------- |---------:|---------:|---------:|
| BubbleSort    | 39.77 ns | 0.872 ns | 0.856 ns |
| InsertionSort | 30.28 ns | 0.583 ns | 0.624 ns |
```

(Numbers will vary depending on your machine; a fresh HTML/CSV/Markdown report is also written to `BenchmarkDotNet.Artifacts/` after each run.)

For an input this small, Insertion Sort consistently edges out Bubble Sort — it does fewer comparisons/swaps on nearly-sorted or small sequences, which Bubble Sort's full double-loop doesn't take advantage of.

## Tech stack

- .NET 8
- [BenchmarkDotNet](https://www.nuget.org/packages/BenchmarkDotNet) 0.13.12
