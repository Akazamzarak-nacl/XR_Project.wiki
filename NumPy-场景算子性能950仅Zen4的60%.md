



# NumPy 场景算子性能950仅Zen4的60%

## 100 万数据量场景

numpy下存在大量基础运算的向量化算子，在百万数据量下，950 的性能仅达到 Zen4 的0.6倍。

| Benchmark                                                    | 53550c38 Zen4  (baseline) | 53550c38 950  (baseline) | 53550c38 Ratio  (Zen4/950) |
| ------------------------------------------------------------ | ------------------------- | ------------------------ | -------------------------- |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'B') | 32.4±0.4μs                | 56±1μs                   | 0.58                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'H') | 63±1μs                    | 115±2μs                  | 0.55                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'I') | 138±4μs                   | 233±4μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'L') | 283±8μs                   | 506±12μs                 | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'Q') | 282±8μs                   | 497±13μs                 | 0.57                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'b') | 32.5±0.4μs                | 55.9±0.8μs               | 0.58                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'h') | 64±2μs                    | 116±2μs                  | 0.55                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'i') | 137±4μs                   | 233±4μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'l') | 282±8μs                   | 498±18μs                 | 0.57                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'q') | 282±7μs                   | 491±13μs                 | 0.58                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'B') | 32.7±0.4μs                | 55.7±0.9μs               | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'H') | 63±1μs                    | 115.1±0.9μs              | 0.55                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'I') | 137±4μs                   | 232±4μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'L') | 280±8μs                   | 485±34μs                 | 0.58                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'Q') | 280±8μs                   | 500±16μs                 | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'b') | 32.6±0.4μs                | 55.7±0.9μs               | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'h') | 63±1μs                    | 115±2μs                  | 0.55                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'i') | 137±3μs                   | 233±4μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'l') | 280±8μs                   | 500±11μs                 | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'q') | 280±8μs                   | 497±10μs                 | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_or'>, 1, 1, 1, 'B') | 32.7±0.4μs                | 55.7±0.9μs               | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_or'>, 1, 1, 1, 'H') | 64±2μs                    | 115±1μs                  | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_or'>, 1, 1, 1, 'I') | 139±3μs                   | 232±4μs                  | 0.6                        |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_or'>, 1, 1, 1, 'L') | 282±7μs                   | 494±22μs                 | 0.57                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_or'>, 1, 1, 1, 'Q') | 282±8μs                   | 501±12μs                 | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_or'>, 1, 1, 1, 'b') | 32.9±0.4μs                | 55.8±0.7μs               | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_or'>, 1, 1, 1, 'h') | 64±2μs                    | 115±2μs                  | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_or'>, 1, 1, 1, 'i') | 138±4μs                   | 233±4μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_or'>, 1, 1, 1, 'l') | 280±7μs                   | 510±20μs                 | 0.55                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_or'>, 1, 1, 1, 'q') | 280±7μs                   | 482±16μs                 | 0.58                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_xor'>, 1, 1, 1, 'B') | 32.7±0.4μs                | 55.4±0.7μs               | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_xor'>, 1, 1, 1, 'H') | 63±1μs                    | 115±2μs                  | 0.55                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_xor'>, 1, 1, 1, 'I') | 137±4μs                   | 234±4μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_xor'>, 1, 1, 1, 'L') | 280±7μs                   | 500±15μs                 | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_xor'>, 1, 1, 1, 'Q') | 280±8μs                   | 495±16μs                 | 0.57                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_xor'>, 1, 1, 1, 'b') | 32.7±0.4μs                | 55.8±0.7μs               | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_xor'>, 1, 1, 1, 'h') | 63±1μs                    | 115±2μs                  | 0.55                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_xor'>, 1, 1, 1, 'i') | 137±4μs                   | 233±4μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_xor'>, 1, 1, 1, 'l') | 279±7μs                   | 497±15μs                 | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_xor'>, 1, 1, 1, 'q') | 280±7μs                   | 497±17μs                 | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'left_shift'>, 1, 1, 1, 'B') | 121±1μs                   | 163±1μs                  | 0.75                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'left_shift'>, 1, 1, 1, 'H') | 91±2μs                    | 154±3μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'left_shift'>, 1, 1, 1, 'I') | 142±4μs                   | 240±2μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'left_shift'>, 1, 1, 1, 'L') | 296±8μs                   | 499±13μs                 | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'left_shift'>, 1, 1, 1, 'Q') | 294±8μs                   | 512±10μs                 | 0.58                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'left_shift'>, 1, 1, 1, 'b') | 121±1μs                   | 163±1μs                  | 0.74                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'left_shift'>, 1, 1, 1, 'h') | 91±2μs                    | 155±3μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'left_shift'>, 1, 1, 1, 'i') | 142±4μs                   | 240±3μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'left_shift'>, 1, 1, 1, 'l') | 295±8μs                   | 500±24μs                 | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'left_shift'>, 1, 1, 1, 'q') | 294±7μs                   | 498±18μs                 | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_and'>, 1, 1, 1, 'B') | 36.2±0.4μs                | 53±1μs                   | 0.68                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_and'>, 1, 1, 1, 'H') | 54.3±0.7μs                | 94±2μs                   | 0.58                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_and'>, 1, 1, 1, 'I') | 106±1μs                   | 178±2μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_and'>, 1, 1, 1, 'L') | 241±3μs                   | 369±8μs                  | 0.65                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_and'>, 1, 1, 1, 'Q') | 241±3μs                   | 370±10μs                 | 0.65                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_and'>, 1, 1, 1, 'b') | 36.2±0.4μs                | 53±1μs                   | 0.69                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_and'>, 1, 1, 1, 'h') | 54.2±0.7μs                | 95±2μs                   | 0.57                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_and'>, 1, 1, 1, 'i') | 106±1μs                   | 176±2μs                  | 0.6                        |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_and'>, 1, 1, 1, 'l') | 241±3μs                   | 375±13μs                 | 0.64                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_and'>, 1, 1, 1, 'q') | 240±3μs                   | 370±6μs                  | 0.65                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_or'>, 1, 1, 1, 'B') | 32.7±0.4μs                | 56±1μs                   | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_or'>, 1, 1, 1, 'H') | 60.7±0.6μs                | 98.2±0.9μs               | 0.62                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_or'>, 1, 1, 1, 'I') | 103±1μs                   | 179±2μs                  | 0.58                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_or'>, 1, 1, 1, 'L') | 203±3μs                   | 366±7μs                  | 0.55                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_or'>, 1, 1, 1, 'Q') | 203±3μs                   | 373±7μs                  | 0.54                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_or'>, 1, 1, 1, 'b') | 32.9±0.4μs                | 56.0±0.8μs               | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_or'>, 1, 1, 1, 'h') | 60.7±0.7μs                | 99±2μs                   | 0.61                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_or'>, 1, 1, 1, 'i') | 103±1μs                   | 178±2μs                  | 0.58                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_or'>, 1, 1, 1, 'l') | 202±3μs                   | 375±7μs                  | 0.54                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_or'>, 1, 1, 1, 'q') | 203±3μs                   | 373±8μs                  | 0.54                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_xor'>, 1, 1, 1, 'B') | 36.1±0.3μs                | 50.7±0.5μs               | 0.71                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_xor'>, 1, 1, 1, 'H') | 54.0±0.7μs                | 96±2μs                   | 0.57                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_xor'>, 1, 1, 1, 'I') | 106±1μs                   | 179±2μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_xor'>, 1, 1, 1, 'L') | 240±3μs                   | 358±9μs                  | 0.67                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_xor'>, 1, 1, 1, 'Q') | 240±3μs                   | 372±14μs                 | 0.65                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_xor'>, 1, 1, 1, 'b') | 36.2±0.5μs                | 54±1μs                   | 0.67                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_xor'>, 1, 1, 1, 'h') | 54.0±0.7μs                | 96±1μs                   | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_xor'>, 1, 1, 1, 'i') | 106±1μs                   | 177±3μs                  | 0.6                        |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_xor'>, 1, 1, 1, 'l') | 241±3μs                   | 372±10μs                 | 0.65                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'logical_xor'>, 1, 1, 1, 'q') | 241±3μs                   | 371±10μs                 | 0.65                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'multiply'>, 1, 1, 1, 'B') | 33.6±0.5μs                | 56.0±0.9μs               | 0.6                        |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'multiply'>, 1, 1, 1, 'H') | 64±2μs                    | 115±2μs                  | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'multiply'>, 1, 1, 1, 'I') | 138±4μs                   | 235±4μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'multiply'>, 1, 1, 1, 'L') | 285±8μs                   | 523±33μs                 | 0.54                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'multiply'>, 1, 1, 1, 'Q') | 288±8μs                   | 500±18μs                 | 0.58                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'multiply'>, 1, 1, 1, 'b') | 33.9±0.4μs                | 56.0±0.8μs               | 0.6                        |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'multiply'>, 1, 1, 1, 'h') | 64±2μs                    | 116±1μs                  | 0.55                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'multiply'>, 1, 1, 1, 'i') | 137±4μs                   | 234±3μs                  | 0.58                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'multiply'>, 1, 1, 1, 'l') | 287±9μs                   | 526±23μs                 | 0.55                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'multiply'>, 1, 1, 1, 'q') | 288±7μs                   | 523±27μs                 | 0.55                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'right_shift'>, 1, 1, 1, 'B') | 121±1μs                   | 188±2μs                  | 0.65                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'right_shift'>, 1, 1, 1, 'H') | 92±2μs                    | 176±3μs                  | 0.52                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'right_shift'>, 1, 1, 1, 'I') | 142±4μs                   | 239±3μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'right_shift'>, 1, 1, 1, 'L') | 297±8μs                   | 489±18μs                 | 0.61                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'right_shift'>, 1, 1, 1, 'Q') | 295±7μs                   | 491±12μs                 | 0.6                        |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'right_shift'>, 1, 1, 1, 'b') | 127±1μs                   | 203±2μs                  | 0.63                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'right_shift'>, 1, 1, 1, 'h') | 101±2μs                   | 211±4μs                  | 0.48                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'right_shift'>, 1, 1, 1, 'i') | 144±4μs                   | 232±7μs                  | 0.62                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'right_shift'>, 1, 1, 1, 'l') | 291±8μs                   | 521±17μs                 | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'right_shift'>, 1, 1, 1, 'q') | 290±8μs                   | 512±15μs                 | 0.57                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'subtract'>, 1, 1, 1, 'B') | 32.4±0.4μs                | 55.5±0.3μs               | 0.58                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'subtract'>, 1, 1, 1, 'H') | 64±2μs                    | 115±1μs                  | 0.55                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'subtract'>, 1, 1, 1, 'I') | 136±4μs                   | 234±3μs                  | 0.58                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'subtract'>, 1, 1, 1, 'L') | 282±7μs                   | 506±13μs                 | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'subtract'>, 1, 1, 1, 'Q') | 283±7μs                   | 506±14μs                 | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'subtract'>, 1, 1, 1, 'b') | 32.7±0.4μs                | 55.6±1.0μs               | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'subtract'>, 1, 1, 1, 'h') | 64±2μs                    | 115±1μs                  | 0.55                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'subtract'>, 1, 1, 1, 'i') | 137±4μs                   | 234±4μs                  | 0.59                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'subtract'>, 1, 1, 1, 'l') | 283±8μs                   | 506±11μs                 | 0.56                       |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'subtract'>, 1, 1, 1, 'q') | 281±8μs                   | 493±10μs                 | 0.57                       |

```
/home/z00914484/DevKit/devkit tuner top-down -c 0-10 -d 30 -i 3 asv run HEAD^..HEAD -b "bench_ufunc_strides.BinaryIntContig.time_binary\(<ufunc 'bitwise_and'>. 1. 1. 1. 'l'\)" -a number=20000
warning: -c/--cpu will be invalid when collecting process or application.
warning: To generate a .tar package, specify the --package parameter.
· Creating environments
· Discovering benchmarks
· Running 1 total benchmarks (1 commits * 1 environments * 1 benchmarks)
[ 0.00%] · For numpy commit 5de291a6 <dev>:
[ 0.00%] ·· Benchmarking virtualenv-py3.14-Cython-build-packaging
[50.00%] ··· Running (bench_ufunc_strides.BinaryIntContig.time_binary--)
TOP-DOWN Summary Report-1                      Time:2026/05/28 15:40:48
=======================================================================

Top-down metrics of asv:
Cycles              7,419,217,164
Instructions        11,068,951,402
IPC                 1.49

────────────────────────────────────────────────────────────────────────────────
  Top-down Metrics                         Bound(%)    Preferred Sampling Event  
────────────────────────────────────────────────────────────────────────────────
  Bad Speculation                             1.98    --
  ├── Branch Mispredicts                      0.01    br_mis_pred
  │   ├── Indirect Branch                     0.00    --
  │   ├── Push Branch                         0.00    --
  │   ├── Pop Branch                          0.00    --
  │   └── Other Branch                        0.01    --
  └── Machine Clears                          1.97    --
      ├── Nuke Flush                          1.10    --
      └── Other Flush                         0.87    --

  Frontend Bound                             11.71    --
  ├── Fetch Latency Bound                     4.79    --
  │   ├── L1I TLB or Cache Miss               2.50    --
  │   │   ├── L1I TLB Miss                    0.05    --
  │   │   └── L1I Cache Miss                  2.45    --
  │   ├── OoO Flush                           0.00    --
  │   ├── SP Flush                            0.02    --
  │   ├── Bru Flush                           1.19    --
  │   ├── B5 Flush                            0.12    --
  │   ├── B4 Flush                            0.00    --
  │   ├── B3 Flush                            0.77    --
  │   ├── B2 Flush                            0.00    --
  │   └── BPU Q Stall                         0.19    --
  │       ├── Tgtfifo Stall                   0.00    --
  │       ├── BranchQ Stall                   0.13    --
  │       ├── RS Stall                        0.00    --
  │       └── CXT Stall                       0.06    --
  └── Fetch Bandwidth Bound                   6.92    --

  Retiring                                   18.64    inst_retired

  Backend Bound                              67.67    --
  ├── Core Bound                             16.47    --
  │   ├── FDIV Stall                          0.00    --
  │   ├── DIV Stall                           0.00    --
  │   ├── FSU Stall                           0.25    --
  │   ├── Resource Bound                      3.64    --
  │   │   ├── Rob_stall                       0.00    --
  │   │   ├── Ptag_stall                      2.57    --
  │   │   ├── MapQ_stall                      0.00    --
  │   │   ├── PCBuf_stall                     0.00    --
  │   │   └── DSP_stall                       1.07    --
  │   └── Exe Ports Util                     12.58    --
  │       ├── 0 ports serialize               0.04    --
  │       ├── 0 ports non serialize           7.42    --
  │       ├── 1 ports                         0.53    --
  │       ├── 2 ports                         0.46    --
  │       ├── 3 ports                         0.70    --
  │       ├── 4 ports                         0.94    --
  │       ├── 5 ports                         1.22    --
  │       ├── 6 ports                         0.79    --
  │       ├── 7 ports                         0.22    --
  │       └── 8 ports                         0.26    --
  └── Memory Bound                           51.20    --
      ├── L1 Bound                            6.77    --
      │   ├── DTLB                            0.69    --
      │   ├── Misalign                        0.04    --
      │   ├── Resource Full                   0.00    --
      │   ├── Instruction Type                0.00    --
      │   ├── Forward hazard                  2.04    --
      │   ├── Structure hazard                2.14    --
      │   └── Pipeline                        1.86    --
      ├── L2 Bound                            5.28    --
      │   ├── buffer pending                  0.00    --
      │   ├── snoop pending                   0.17    --
      │   ├── Arb idle                        0.03    --
      │   ├── Pipeline                        0.13    --
      │   ├── rsb full for dmd                1.45    --
      │   └── rsb full for pf                 3.50    --
      ├── L3 Bound                           26.60    --
      ├── Mem Bound                          12.53    --
      │   ├── Latency bound                  12.53    --
      │   └── Bandwidth bound                 0.00    --
      └── Store Bound                         0.02    --
          ├── SCA                             0.00    --
          ├── SCD                             0.00    --
          ├── Head                            0.00    --
          ├── Order                           0.00    --
          └── Other                           0.02    --
────────────────────────────────────────────────────────────────────────────────
3002 milliseconds time elapsed


TOP-DOWN Summary Report-2                      Time:2026/05/28 15:40:51
=======================================================================

Top-down metrics of asv:
Cycles              7,356,589,445
Instructions        10,798,441,220
IPC                 1.47

────────────────────────────────────────────────────────────────────────────────
  Top-down Metrics                         Bound(%)    Preferred Sampling Event  
────────────────────────────────────────────────────────────────────────────────
  Bad Speculation                             0.11    --
  ├── Branch Mispredicts                      0.00    br_mis_pred
  │   ├── Indirect Branch                     0.00    --
  │   ├── Push Branch                         0.00    --
  │   ├── Pop Branch                          0.00    --
  │   └── Other Branch                        0.00    --
  └── Machine Clears                          0.11    --
      ├── Nuke Flush                          0.01    --
      └── Other Flush                         0.10    --

  Frontend Bound                              6.51    --
  ├── Fetch Latency Bound                     0.07    --
  │   ├── L1I TLB or Cache Miss               0.07    --
  │   │   ├── L1I TLB Miss                    0.00    --
  │   │   └── L1I Cache Miss                  0.07    --
  │   ├── OoO Flush                           0.00    --
  │   ├── SP Flush                            0.00    --
  │   ├── Bru Flush                           0.00    --
  │   ├── B5 Flush                            0.00    --
  │   ├── B4 Flush                            0.00    --
  │   ├── B3 Flush                            0.00    --
  │   ├── B2 Flush                            0.00    --
  │   └── BPU Q Stall                         0.00    --
  │       ├── Tgtfifo Stall                   0.00    --
  │       ├── BranchQ Stall                   0.00    --
  │       ├── RS Stall                        0.00    --
  │       └── CXT Stall                       0.00    --
  └── Fetch Bandwidth Bound                   6.44    --

  Retiring                                   18.34    inst_retired

  Backend Bound                              75.04    --
  ├── Core Bound                             12.50    --
  │   ├── FDIV Stall                          0.00    --
  │   ├── DIV Stall                           0.00    --
  │   ├── FSU Stall                           0.34    --
  │   ├── Resource Bound                      3.82    --
  │   │   ├── Rob_stall                       0.00    --
  │   │   ├── Ptag_stall                      2.90    --
  │   │   ├── MapQ_stall                      0.00    --
  │   │   ├── PCBuf_stall                     0.00    --
  │   │   └── DSP_stall                       0.92    --
  │   └── Exe Ports Util                      8.34    --
  │       ├── 0 ports serialize               0.01    --
  │       ├── 0 ports non serialize           5.77    --
  │       ├── 1 ports                         0.29    --
  │       ├── 2 ports                         0.19    --
  │       ├── 3 ports                         0.36    --
  │       ├── 4 ports                         0.51    --
  │       ├── 5 ports                         0.74    --
  │       ├── 6 ports                         0.42    --
  │       ├── 7 ports                         0.00    --
  │       └── 8 ports                         0.05    --
  └── Memory Bound                           62.54    --
      ├── L1 Bound                            1.39    --
      │   ├── DTLB                            0.00    --
      │   ├── Misalign                        0.00    --
      │   ├── Resource Full                   0.00    --
      │   ├── Instruction Type                0.00    --
      │   ├── Forward hazard                  0.00    --
      │   ├── Structure hazard                1.10    --
      │   └── Pipeline                        0.29    --
      ├── L2 Bound                            4.60    --
      │   ├── buffer pending                  0.00    --
      │   ├── snoop pending                   0.12    --
      │   ├── Arb idle                        0.01    --
      │   ├── Pipeline                        0.05    --
      │   ├── rsb full for dmd                1.30    --
      │   └── rsb full for pf                 3.12    --
      ├── L3 Bound                           38.93    --
      ├── Mem Bound                          17.60    --
      │   ├── Latency bound                  17.60    --
      │   └── Bandwidth bound                 0.00    --
      └── Store Bound                         0.02    --
          ├── SCA                             0.00    --
          ├── SCD                             0.00    --
          ├── Head                            0.00    --
          ├── Order                           0.00    --
          └── Other                           0.02    --
────────────────────────────────────────────────────────────────────────────────
3000 milliseconds time elapsed


TOP-DOWN Summary Report-3                      Time:2026/05/28 15:40:54
=======================================================================

Top-down metrics of asv:
Cycles              7,810,738,660
Instructions        11,354,377,565
IPC                 1.45

────────────────────────────────────────────────────────────────────────────────
  Top-down Metrics                         Bound(%)    Preferred Sampling Event  
────────────────────────────────────────────────────────────────────────────────
  Bad Speculation                             0.00    --
  ├── Branch Mispredicts                      0.00    br_mis_pred
  │   ├── Indirect Branch                     0.00    --
  │   ├── Push Branch                         0.00    --
  │   ├── Pop Branch                          0.00    --
  │   └── Other Branch                        0.00    --
  └── Machine Clears                          0.00    --
      ├── Nuke Flush                          0.00    --
      └── Other Flush                         0.00    --

  Frontend Bound                              6.08    --
  ├── Fetch Latency Bound                     0.06    --
  │   ├── L1I TLB or Cache Miss               0.05    --
  │   │   ├── L1I TLB Miss                    0.00    --
  │   │   └── L1I Cache Miss                  0.05    --
  │   ├── OoO Flush                           0.00    --
  │   ├── SP Flush                            0.00    --
  │   ├── Bru Flush                           0.00    --
  │   ├── B5 Flush                            0.00    --
  │   ├── B4 Flush                            0.00    --
  │   ├── B3 Flush                            0.00    --
  │   ├── B2 Flush                            0.00    --
  │   └── BPU Q Stall                         0.01    --
  │       ├── Tgtfifo Stall                   0.00    --
  │       ├── BranchQ Stall                   0.00    --
  │       ├── RS Stall                        0.00    --
  │       └── CXT Stall                       0.01    --
  └── Fetch Bandwidth Bound                   6.02    --

  Retiring                                   18.04    inst_retired

  Backend Bound                              75.88    --
  ├── Core Bound                             13.08    --
  │   ├── FDIV Stall                          0.00    --
  │   ├── DIV Stall                           0.00    --
  │   ├── FSU Stall                           0.36    --
  │   ├── Resource Bound                      4.09    --
  │   │   ├── Rob_stall                       0.00    --
  │   │   ├── Ptag_stall                      3.08    --
  │   │   ├── MapQ_stall                      0.02    --
  │   │   ├── PCBuf_stall                     0.00    --
  │   │   └── DSP_stall                       0.99    --
  │   └── Exe Ports Util                      8.63    --
  │       ├── 0 ports serialize               0.03    --
  │       ├── 0 ports non serialize           5.95    --
  │       ├── 1 ports                         0.31    --
  │       ├── 2 ports                         0.21    --
  │       ├── 3 ports                         0.37    --
  │       ├── 4 ports                         0.53    --
  │       ├── 5 ports                         0.76    --
  │       ├── 6 ports                         0.43    --
  │       ├── 7 ports                         0.00    --
  │       └── 8 ports                         0.04    --
  └── Memory Bound                           62.80    --
      ├── L1 Bound                            0.00    --
      │   ├── DTLB                            0.00    --
      │   ├── Misalign                        0.00    --
      │   ├── Resource Full                   0.00    --
      │   ├── Instruction Type                0.00    --
      │   ├── Forward hazard                  0.00    --
      │   ├── Structure hazard                0.00    --
      │   └── Pipeline                        0.00    --
      ├── L2 Bound                            4.66    --
      │   ├── buffer pending                  0.00    --
      │   ├── snoop pending                   0.12    --
      │   ├── Arb idle                        0.01    --
      │   ├── Pipeline                        0.05    --
      │   ├── rsb full for dmd                1.31    --
      │   └── rsb full for pf                 3.17    --
      ├── L3 Bound                           39.86    --
      ├── Mem Bound                          18.26    --
      │   ├── Latency bound                  18.26    --
      │   └── Bandwidth bound                 0.00    --
      └── Store Bound                         0.02    --
          ├── SCA                             0.00    --
          ├── SCD                             0.00    --
          ├── Head                            0.00    --
          ├── Order                           0.00    --
          └── Other                           0.02    --
────────────────────────────────────────────────────────────────────────────────
3000 milliseconds time elapsed

```

通过devkit分析，发现这部分算子用例性能瓶颈主要在L3访存上。

## 1 万数据量场景

```
/home/z00914484/DevKit/devkit tuner top-down -c 0-10 -d 30 -i 3 asv run HEAD^..HEAD -b "bench_ufunc_strides.BinaryIntContig.time_binary\(<ufunc 'bitwise_and'>. 1. 1. 1. 'l'\)" -a number=2000000
warning: -c/--cpu will be invalid when collecting process or application.
warning: To generate a .tar package, specify the --package parameter.
· Creating environments
· Discovering benchmarks
· Running 1 total benchmarks (1 commits * 1 environments * 1 benchmarks)
[ 0.00%] · For numpy commit 65a0ec03 <dev>:
[ 0.00%] ·· Benchmarking virtualenv-py3.14-Cython-build-packaging
[50.00%] ··· Running (bench_ufunc_strides.BinaryIntContig.time_binary--)
TOP-DOWN Summary Report-1                      Time:2026/05/28 19:20:50
=======================================================================

Top-down metrics of asv:
Cycles              7,683,969,088
Instructions        41,919,538,117
IPC                 5.46

────────────────────────────────────────────────────────────────────────────────
  Top-down Metrics                         Bound(%)    Preferred Sampling Event  
────────────────────────────────────────────────────────────────────────────────
  Bad Speculation                             2.63    --
  ├── Branch Mispredicts                      0.03    br_mis_pred
  │   ├── Indirect Branch                     0.00    --
  │   ├── Push Branch                         0.00    --
  │   ├── Pop Branch                          0.00    --
  │   └── Other Branch                        0.03    --
  └── Machine Clears                          2.60    --
      ├── Nuke Flush                          1.01    --
      └── Other Flush                         1.59    --

  Frontend Bound                              6.96    --
  ├── Fetch Latency Bound                     4.16    --
  │   ├── L1I TLB or Cache Miss               1.85    --
  │   │   ├── L1I TLB Miss                    0.03    --
  │   │   └── L1I Cache Miss                  1.82    --
  │   ├── OoO Flush                           0.00    --
  │   ├── SP Flush                            0.06    --
  │   ├── Bru Flush                           1.13    --
  │   ├── B5 Flush                            0.11    --
  │   ├── B4 Flush                            0.00    --
  │   ├── B3 Flush                            0.82    --
  │   ├── B2 Flush                            0.00    --
  │   └── BPU Q Stall                         0.19    --
  │       ├── Tgtfifo Stall                   0.00    --
  │       ├── BranchQ Stall                   0.11    --
  │       ├── RS Stall                        0.00    --
  │       └── CXT Stall                       0.08    --
  └── Fetch Bandwidth Bound                   2.80    --

  Retiring                                   68.19    inst_retired

  Backend Bound                              22.22    --
  ├── Core Bound                             16.55    --
  │   ├── FDIV Stall                          0.00    --
  │   ├── DIV Stall                           0.00    --
  │   ├── FSU Stall                           0.00    --
  │   ├── Resource Bound                      1.82    --
  │   │   ├── Rob_stall                       0.01    --
  │   │   ├── Ptag_stall                      0.29    --
  │   │   ├── MapQ_stall                      0.03    --
  │   │   ├── PCBuf_stall                     0.00    --
  │   │   └── DSP_stall                       1.49    --
  │   └── Exe Ports Util                     14.73    --
  │       ├── 0 ports serialize               0.02    --
  │       ├── 0 ports non serialize           0.73    --
  │       ├── 1 ports                         0.38    --
  │       ├── 2 ports                         0.67    --
  │       ├── 3 ports                         0.90    --
  │       ├── 4 ports                         0.98    --
  │       ├── 5 ports                         1.31    --
  │       ├── 6 ports                         7.44    --
  │       ├── 7 ports                         1.65    --
  │       └── 8 ports                         0.65    --
  └── Memory Bound                            5.67    --
      ├── L1 Bound                            2.57    --
      │   ├── DTLB                            0.46    --
      │   ├── Misalign                        0.03    --
      │   ├── Resource Full                   0.00    --
      │   ├── Instruction Type                0.00    --
      │   ├── Forward hazard                  0.86    --
      │   ├── Structure hazard                0.50    --
      │   └── Pipeline                        0.72    --
      ├── L2 Bound                            2.26    --
      │   ├── buffer pending                  0.00    --
      │   ├── snoop pending                   1.29    --
      │   ├── Arb idle                        0.30    --
      │   ├── Pipeline                        0.55    --
      │   ├── rsb full for dmd                0.01    --
      │   └── rsb full for pf                 0.11    --
      ├── L3 Bound                            0.69    --
      ├── Mem Bound                           0.13    --
      │   ├── Latency bound                   0.13    --
      │   └── Bandwidth bound                 0.00    --
      └── Store Bound                         0.02    --
          ├── SCA                             0.00    --
          ├── SCD                             0.00    --
          ├── Head                            0.00    --
          ├── Order                           0.00    --
          └── Other                           0.02    --
────────────────────────────────────────────────────────────────────────────────
3003 milliseconds time elapsed


TOP-DOWN Summary Report-2                      Time:2026/05/28 19:20:53
=======================================================================

Top-down metrics of asv:
Cycles              7,831,773,329
Instructions        52,650,584,099
IPC                 6.72

────────────────────────────────────────────────────────────────────────────────
  Top-down Metrics                         Bound(%)    Preferred Sampling Event  
────────────────────────────────────────────────────────────────────────────────
  Bad Speculation                             0.67    --
  ├── Branch Mispredicts                      0.00    br_mis_pred
  │   ├── Indirect Branch                     0.00    --
  │   ├── Push Branch                         0.00    --
  │   ├── Pop Branch                          0.00    --
  │   └── Other Branch                        0.00    --
  └── Machine Clears                          0.67    --
      ├── Nuke Flush                          0.54    --
      └── Other Flush                         0.13    --

  Frontend Bound                              2.61    --
  ├── Fetch Latency Bound                     0.79    --
  │   ├── L1I TLB or Cache Miss               0.07    --
  │   │   ├── L1I TLB Miss                    0.00    --
  │   │   └── L1I Cache Miss                  0.07    --
  │   ├── OoO Flush                           0.00    --
  │   ├── SP Flush                            0.07    --
  │   ├── Bru Flush                           0.17    --
  │   ├── B5 Flush                            0.01    --
  │   ├── B4 Flush                            0.00    --
  │   ├── B3 Flush                            0.34    --
  │   ├── B2 Flush                            0.00    --
  │   └── BPU Q Stall                         0.13    --
  │       ├── Tgtfifo Stall                   0.00    --
  │       ├── BranchQ Stall                   0.13    --
  │       ├── RS Stall                        0.00    --
  │       └── CXT Stall                       0.00    --
  └── Fetch Bandwidth Bound                   1.82    --

  Retiring                                   84.03    inst_retired

  Backend Bound                              12.69    --
  ├── Core Bound                             10.45    --
  │   ├── FDIV Stall                          0.00    --
  │   ├── DIV Stall                           0.00    --
  │   ├── FSU Stall                           0.00    --
  │   ├── Resource Bound                      1.06    --
  │   │   ├── Rob_stall                       0.00    --
  │   │   ├── Ptag_stall                      0.23    --
  │   │   ├── MapQ_stall                      0.01    --
  │   │   ├── PCBuf_stall                     0.00    --
  │   │   └── DSP_stall                       0.82    --
  │   └── Exe Ports Util                      9.39    --
  │       ├── 0 ports serialize               0.00    --
  │       ├── 0 ports non serialize           0.10    --
  │       ├── 1 ports                         0.14    --
  │       ├── 2 ports                         0.32    --
  │       ├── 3 ports                         0.45    --
  │       ├── 4 ports                         0.46    --
  │       ├── 5 ports                         0.71    --
  │       ├── 6 ports                         5.74    --
  │       ├── 7 ports                         1.12    --
  │       └── 8 ports                         0.35    --
  └── Memory Bound                            2.24    --
      ├── L1 Bound                            0.91    --
      │   ├── DTLB                            0.14    --
      │   ├── Misalign                        0.00    --
      │   ├── Resource Full                   0.00    --
      │   ├── Instruction Type                0.00    --
      │   ├── Forward hazard                  0.12    --
      │   ├── Structure hazard                0.40    --
      │   └── Pipeline                        0.25    --
      ├── L2 Bound                            1.22    --
      │   ├── buffer pending                  0.00    --
      │   ├── snoop pending                   0.85    --
      │   ├── Arb idle                        0.13    --
      │   ├── Pipeline                        0.23    --
      │   ├── rsb full for dmd                0.00    --
      │   └── rsb full for pf                 0.01    --
      ├── L3 Bound                            0.08    --
      ├── Mem Bound                           0.00    --
      │   ├── Latency bound                   0.00    --
      │   └── Bandwidth bound                 0.00    --
      └── Store Bound                         0.03    --
          ├── SCA                             0.00    --
          ├── SCD                             0.00    --
          ├── Head                            0.00    --
          ├── Order                           0.00    --
          └── Other                           0.03    --
────────────────────────────────────────────────────────────────────────────────
2999 milliseconds time elapsed


TOP-DOWN Summary Report-3                      Time:2026/05/28 19:20:56
=======================================================================

Top-down metrics of asv:
Cycles              7,832,617,981
Instructions        53,169,893,699
IPC                 6.79

────────────────────────────────────────────────────────────────────────────────
  Top-down Metrics                         Bound(%)    Preferred Sampling Event  
────────────────────────────────────────────────────────────────────────────────
  Bad Speculation                             0.36    --
  ├── Branch Mispredicts                      0.00    br_mis_pred
  │   ├── Indirect Branch                     0.00    --
  │   ├── Push Branch                         0.00    --
  │   ├── Pop Branch                          0.00    --
  │   └── Other Branch                        0.00    --
  └── Machine Clears                          0.36    --
      ├── Nuke Flush                          0.33    --
      └── Other Flush                         0.03    --

  Frontend Bound                              2.65    --
  ├── Fetch Latency Bound                     0.79    --
  │   ├── L1I TLB or Cache Miss               0.01    --
  │   │   ├── L1I TLB Miss                    0.00    --
  │   │   └── L1I Cache Miss                  0.01    --
  │   ├── OoO Flush                           0.00    --
  │   ├── SP Flush                            0.07    --
  │   ├── Bru Flush                           0.16    --
  │   ├── B5 Flush                            0.01    --
  │   ├── B4 Flush                            0.00    --
  │   ├── B3 Flush                            0.32    --
  │   ├── B2 Flush                            0.00    --
  │   └── BPU Q Stall                         0.22    --
  │       ├── Tgtfifo Stall                   0.00    --
  │       ├── BranchQ Stall                   0.19    --
  │       ├── RS Stall                        0.00    --
  │       └── CXT Stall                       0.03    --
  └── Fetch Bandwidth Bound                   1.86    --

  Retiring                                   84.85    inst_retired

  Backend Bound                              12.14    --
  ├── Core Bound                             10.15    --
  │   ├── FDIV Stall                          0.00    --
  │   ├── DIV Stall                           0.00    --
  │   ├── FSU Stall                           0.00    --
  │   ├── Resource Bound                      0.96    --
  │   │   ├── Rob_stall                       0.00    --
  │   │   ├── Ptag_stall                      0.21    --
  │   │   ├── MapQ_stall                      0.01    --
  │   │   ├── PCBuf_stall                     0.00    --
  │   │   └── DSP_stall                       0.74    --
  │   └── Exe Ports Util                      9.19    --
  │       ├── 0 ports serialize               0.00    --
  │       ├── 0 ports non serialize           0.10    --
  │       ├── 1 ports                         0.13    --
  │       ├── 2 ports                         0.31    --
  │       ├── 3 ports                         0.43    --
  │       ├── 4 ports                         0.45    --
  │       ├── 5 ports                         0.70    --
  │       ├── 6 ports                         5.66    --
  │       ├── 7 ports                         1.07    --
  │       └── 8 ports                         0.34    --
  └── Memory Bound                            1.99    --
      ├── L1 Bound                            0.76    --
      │   ├── DTLB                            0.12    --
      │   ├── Misalign                        0.00    --
      │   ├── Resource Full                   0.00    --
      │   ├── Instruction Type                0.00    --
      │   ├── Forward hazard                  0.10    --
      │   ├── Structure hazard                0.31    --
      │   └── Pipeline                        0.23    --
      ├── L2 Bound                            1.18    --
      │   ├── buffer pending                  0.00    --
      │   ├── snoop pending                   0.81    --
      │   ├── Arb idle                        0.12    --
      │   ├── Pipeline                        0.23    --
      │   ├── rsb full for dmd                0.00    --
      │   └── rsb full for pf                 0.02    --
      ├── L3 Bound                            0.03    --
      ├── Mem Bound                           0.00    --
      │   ├── Latency bound                   0.00    --
      │   └── Bandwidth bound                 0.00    --
      └── Store Bound                         0.02    --
          ├── SCA                             0.00    --
          ├── SCD                             0.00    --
          ├── Head                            0.00    --
          ├── Order                           0.00    --
          └── Other                           0.02    --
────────────────────────────────────────────────────────────────────────────────
3001 milliseconds time elapsed
```

数据量为 1 W 时，数据主要在L1/L2上，算子性能在950上与Zen4基本持平：

| Benchmark                          | 53550c38 Zen4_B  (baseline) | 53550c38 950  (baseline) | 53550c38 Ratio  (Zen4_B/950) |
| ---------------------------------- | --------------------------- | ------------------------ | ---------------------------- |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'B') | 678±10ns    | 632±4ns     | 1.0722 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'H') | 950±1ns     | 909±3ns     | 1.0451 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'I') | 1.48±0.01μs | 1.57±0.02μs | 0.9465 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'L') | 2.50±0μs    | 2.44±0μs    | 1.0246 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'Q') | 2.49±0μs    | 2.44±0μs    | 1.0205 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'b') | 661±16ns    | 628±3ns     | 1.0526 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'h') | 946±2ns     | 907±11ns    | 1.0426 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'i') | 1.48±0.02μs | 1.54±0.02μs | 0.9653 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'l') | 2.51±0μs    | 2.44±0μs    | 1.0292 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'add'>, 1, 1, 1, 'q') | 2.50±0μs    | 2.52±0.04μs | 0.9941 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'B') | 696±14ns    | 630±4ns     | 1.1055 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'H') | 948±2ns     | 908±4ns     | 1.0439 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'I') | 1.49±0.02μs | 1.55±0.02μs | 0.9638 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'L') | 2.51±0.01μs | 2.45±0.02μs | 1.0216 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'Q') | 2.50±0μs    | 2.45±0.01μs | 1.0220 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'b') | 658±14ns    | 628±7ns     | 1.0486 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'h') | 951±2ns     | 904±3ns     | 1.0511 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'i') | 1.50±0.03μs | 1.57±0.01μs | 0.9530 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'l') | 2.49±0μs    | 2.45±0μs    | 1.0186 |
| bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc  'bitwise_and'>, 1, 1, 1, 'q') | 2.49±0μs    | 2.46±0.01μs | 1.0138 |

# Zen4_B vs 950 单核各级缓存/内存带宽测试报告

## 1. 测试环境

| 项目                  | Zen4_B                | 950                      |
| --------------------- | --------------------- | ------------------------ |
| **CPU**               | AMD EPYC 9654 (Genoa) | Kunpeng 950              |
| **架构**              | x86_64                | aarch64                  |
| **Socket数**          | 2                     | 2                        |
| **核心数/Socket**     | 96                    | 96                       |
| **线程数/核心**       | 2                     | 2                        |
| **L1d (per core)**    | 32 KB                 | 64 KB                    |
| **L2 (per core)**     | 1 MB                  | 1 MB                     |
| **L3 (per instance)** | 32 MB (24 instances)  | 22.75 MB (24 instances)  |
| **L3 per-core share** | 4 MB (32MB/8cores)    | 2.84 MB (22.75MB/8cores) |
| **L3 总量**           | 768 MB                | 546 MB                   |
| **NUMA节点**          | 2                     | 4                        |
| **IP**                | 80.48.23.136          | 141.61.19.52             |

## 2. 测试方法

### 2.1 测试原理

采用 **STREAM** 基准测试范式，通过4种经典内核操作测量各级缓存/内存带宽：

| 内核      | 操作                          | 字节/迭代     | 说明                   |
| --------- | ----------------------------- | ------------- | ---------------------- |
| **Copy**  | `c[i] = a[i]`                 | 16B (1读+1写) | 最基础的访存模式       |
| **Scale** | `b[i] = scalar * c[i]`        | 16B (1读+1写) | 加入标量乘法           |
| **Add**   | `c[i] = a[i] + b[i]`          | 24B (2读+1写) | 双源读取               |
| **Triad** | `a[i] = b[i] + scalar * c[i]` | 24B (2读+1写) | 综合测试，业界标准指标 |

带宽计算公式：

```
Bandwidth = (bytes_per_iteration × array_size) / min_time
```

### 2.2 多级缓存测试方法

通过**改变数组大小**使其落入不同缓存层级，从而分别测得各级带宽。单核测试时，数组大小不应超过单核在各层级的缓存份额，避免跨核干扰：

| 测试级别 | 数组大小 | 目标层级 | 原理                                    |
| -------- | -------- | -------- | --------------------------------------- |
| L1-16K   | 16 KB    | L1d 缓存 | < 两者 L1d (32KB/64KB)                  |
| L1-32K   | 32 KB    | L1d 边界 | = Zen4 L1d, < 950 L1d                   |
| L1-64K   | 64 KB    | L1d 上限 | > Zen4 L1d, = 950 L1d                   |
| L2-256K  | 256 KB   | L2 缓存  | > L1, < L2 (1MB)                        |
| L2-512K  | 512 KB   | L2 缓存  | < L2 (1MB)                              |
| L2-1M    | 1 MB     | L2 边界  | = 单核 L2 容量                          |
| L3-2M    | 2 MB     | L3 缓存  | > L2, < 单核 L3 份额 (4MB/2.84MB)       |
| L3-4M    | 4 MB     | L3 边界  | = Zen4 单核 L3 份额, > 950 单核 L3 份额 |

### 2.3 绑核方法

```bash
numactl --cpunodebind=0 --physcpubind=0 ./bw_test2
```

- `--physcpubind=0`：绑定到物理核心0，避免线程迁移
- `--cpunodebind=0`：绑定到 NUMA 节点0，确保本地内存访问
- 单线程运行，排除多线程干扰

### 2.4 测量方法

- 每个内核循环执行 **30 次**，取**最小耗时**（排除系统干扰）
- 编译优化：`-O3 -march=native`，确保向量化展开
- 数据类型：`double`（8字节）
- 计时方式：`clock_gettime(CLOCK_MONOTONIC)`，无 OpenMP 依赖

## 3. 测试代码

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <unistd.h>

#define NTIMES 30

typedef double REAL;

static inline double now_sec() {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return ts.tv_sec + ts.tv_nsec * 1e-9;
}

double bandwidth_test(long size_bytes, int ntimes, const char *level_name) {
    long N = size_bytes / sizeof(REAL);
    if (N < 1) return 0;

    REAL *a = (REAL *)malloc(N * sizeof(REAL));
    REAL *b = (REAL *)malloc(N * sizeof(REAL));
    REAL *c = (REAL *)malloc(N * sizeof(REAL));
    if (!a || !b || !c) { printf("  Alloc failed for %s\n", level_name); return 0; }

    for (long i = 0; i < N; i++) { a[i] = 1.0; b[i] = 2.0; c[i] = 0.0; }

    double scalar = 3.0;
    double times[4][NTIMES];

    /* Copy: c = a  (16 bytes/iter) */
    for (int t = 0; t < ntimes; t++) {
        double t0 = now_sec();
        for (long i = 0; i < N; i++) c[i] = a[i];
        times[0][t] = now_sec() - t0;
    }
    /* Scale: b = scalar*c  (16 bytes/iter) */
    for (int t = 0; t < ntimes; t++) {
        double t0 = now_sec();
        for (long i = 0; i < N; i++) b[i] = scalar * c[i];
        times[1][t] = now_sec() - t0;
    }
    /* Add: c = a+b  (24 bytes/iter) */
    for (int t = 0; t < ntimes; t++) {
        double t0 = now_sec();
        for (long i = 0; i < N; i++) c[i] = a[i] + b[i];
        times[2][t] = now_sec() - t0;
    }
    /* Triad: a = b + scalar*c  (24 bytes/iter) */
    for (int t = 0; t < ntimes; t++) {
        double t0 = now_sec();
        for (long i = 0; i < N; i++) a[i] = b[i] + scalar * c[i];
        times[3][t] = now_sec() - t0;
    }

    double min_time[4];
    for (int k = 0; k < 4; k++) {
        min_time[k] = times[k][0];
        for (int t = 1; t < ntimes; t++)
            if (times[k][t] < min_time[k]) min_time[k] = times[k][t];
    }

    double bpi[4] = {2, 2, 3, 3};
    long size = N * sizeof(REAL);
    const char *names[4] = {"Copy", "Scale", "Add", "Triad"};

    printf("  %-12s | %7.2f MB | ", level_name, (double)size / (1024*1024));
    for (int k = 0; k < 4; k++) {
        double bw = bpi[k] * size / min_time[k] / 1e9;
        printf("%s:%6.1f  ", names[k], bw);
    }
    printf("GB/s\n");

    free(a); free(b); free(c);
    return 3.0 * size / min_time[3] / 1e9;
}

int main() {
    char hostname[256];
    gethostname(hostname, sizeof(hostname));
    printf("=============================================================\n");
    printf("Single-Core Pinned Bandwidth Test (no OpenMP) | %s\n", hostname);
    printf("=============================================================\n");

    struct { const char *name; long size_kb; } levels[] = {
        {"L1-16K",      16},
        {"L1-32K",      32},
        {"L1-64K",      64},
        {"L2-256K",    256},
        {"L2-512K",    512},
        {"L2-1M",     1024},
        {"L3-2M",     2048},
        {"L3-4M",     4096},
    };
    int n = sizeof(levels) / sizeof(levels[0]);

    for (int i = 0; i < n; i++)
        bandwidth_test((long)levels[i].size_kb * 1024, NTIMES, levels[i].name);

    printf("=============================================================\n");
    return 0;
}
```

## 4. 编译与运行命令

```bash
# 编译
gcc -O3 -march=native -o bw_test2 bw_test2.c -lm

# 运行（单核绑核）
numactl --cpunodebind=0 --physcpubind=0 ./bw_test2
```

参数说明：

- `-O3`：最高优化等级，启用自动向量化
- `-march=native`：针对本机架构生成指令（Zen4 用 AVX-512，950 用 ARM SVE/NEON）
- `--cpunodebind=0`：绑定 NUMA 节点0，确保本地内存访问
- `--physcpubind=0`：绑定物理核心0，防止线程迁移

## 5. 测试结果

### 5.1 原始输出

**Zen4_B (EPYC 9654):**

```
=============================================================
Single-Core Pinned Bandwidth Test (no OpenMP) | node136
=============================================================
  L1-16K       |    0.02 MB | Copy: 141.9  Scale: 148.9  Add: 114.0  Triad: 116.8  GB/s
  L1-32K       |    0.03 MB | Copy: 100.7  Scale: 112.8  Add: 114.2  Triad: 114.2  GB/s
  L1-64K       |    0.06 MB | Copy:  98.4  Scale: 114.9  Add: 111.0  Triad: 114.8  GB/s
  L2-256K      |    0.25 MB | Copy: 108.2  Scale: 107.3  Add: 110.1  Triad: 110.3  GB/s
  L2-512K      |    0.50 MB | Copy: 104.1  Scale: 101.9  Add:  88.4  Triad:  88.6  GB/s
  L2-1M        |    1.00 MB | Copy:  82.6  Scale:  82.8  Add:  88.0  Triad:  87.1  GB/s
  L3-2M        |    2.00 MB | Copy:  82.3  Scale:  82.6  Add:  88.0  Triad:  88.0  GB/s
  L3-4M        |    4.00 MB | Copy:  80.6  Scale:  80.4  Add:  84.2  Triad:  83.7  GB/s
=============================================================
```

**950 (Kunpeng):**

```
=============================================================
Single-Core Pinned Bandwidth Test (no OpenMP) | localhost.localdomain
=============================================================
  L1-16K       |    0.02 MB | Copy:  80.0  Scale:  80.0  Add: 119.9  Triad: 119.9  GB/s
  L1-32K       |    0.03 MB | Copy:  80.9  Scale:  80.9  Add: 118.5  Triad: 118.5  GB/s
  L1-64K       |    0.06 MB | Copy:  81.4  Scale:  81.4  Add: 119.2  Triad: 121.4  GB/s
  L2-256K      |    0.25 MB | Copy:  81.8  Scale:  81.7  Add: 105.4  Triad: 101.7  GB/s
  L2-512K      |    0.50 MB | Copy:  77.4  Scale:  76.4  Add:  66.1  Triad:  63.2  GB/s
  L2-1M        |    1.00 MB | Copy:  59.6  Scale:  59.6  Add:  55.6  Triad:  52.5  GB/s
  L3-2M        |    2.00 MB | Copy:  51.0  Scale:  51.3  Add:  50.6  Triad:  50.6  GB/s
  L3-4M        |    4.00 MB | Copy:  47.2  Scale:  47.5  Add:  49.0  Triad:  48.5  GB/s
=============================================================
```

### 5.2 Triad 带宽对比

| 级别    | 数组大小 | Zen4_B (EPYC 9654) | 950 (Kunpeng) | 比值 (Zen4/950) |
| ------- | -------- | ------------------ | ------------- | --------------- |
| L1-16K  | 16 KB    | 116.8              | 119.9         | 0.97x           |
| L1-32K  | 32 KB    | 114.2              | 118.5         | 0.96x           |
| L1-64K  | 64 KB    | 114.8              | 121.4         | 0.95x           |
| L2-256K | 256 KB   | 110.3              | 101.7         | **1.08x**       |
| L2-512K | 512 KB   | 88.6               | 63.2          | **1.40x**       |
| L2-1M   | 1 MB     | 87.1               | 52.5          | **1.66x**       |
| L3-2M   | 2 MB     | 88.0               | 50.6          | **1.74x**       |
| L3-4M   | 4 MB     | 83.7               | 48.5          | **1.73x**       |

### 5.3 各级带宽分层汇总

| 缓存层级                 | Zen4_B 带宽范围 | 950 带宽范围 | Zen4_B 优势              |
| ------------------------ | --------------- | ------------ | ------------------------ |
| **L1** (≤64KB)           | 114-117 GB/s    | 119-121 GB/s | 950 略优 ~5%             |
| **L2** (256K-1M)         | 88-110 GB/s     | 53-102 GB/s  | Zen4 逐步领先 1.08-1.66x |
| **L3** (2M-4M, 单核份额) | 84-88 GB/s      | 49-51 GB/s   | Zen4 领先 ~1.74x         |

## 6. 结论

1. **L1 级别**：950 略优 ~5%，得益于 64KB L1d（Zen4 为 32KB），数据全部在 L1 内命中时 950 更有优势
2. **L2 级别**：随数组增大 Zen4 优势逐步显现（1.08x → 1.66x），950 的 L2 带宽衰减更快
3. **L3 级别**（单核份额内）：Zen4 稳定领先 ~1.74x，数据在 L3 内带宽差距明显
4. **整体趋势**：随着存储层级越深（L1→L2→L3），Zen4 的优势逐步放大，从 L1 略劣到 Memory 翻倍