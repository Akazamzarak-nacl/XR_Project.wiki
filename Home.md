# 920B SVE 向量化后对比NEON

| Change | Before [8bcb2e72] <v2.4.3^0> | After [959e0ac1] <master> | Ratio | Benchmark (Parameter)                                        |
| ------ | ---------------------------- | ------------------------- | ----- | ------------------------------------------------------------ |
| -      | 205±9μs                      | 186±2μs                   | 0.91  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_or'>, 1, 1, 1, 'i') |
| -      | 53.7±0.8μs                   | 48.6±2μs                  | 0.91  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'add'>, 1, 1, 1, 'h') |
| -      | 237±7μs                      | 215±2μs                   | 0.91  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_or'>, 1, 1, 1, 'L') |
| -      | 243±10μs                     | 220±2μs                   | 0.91  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'q') |
| -      | 115±0.8μs                    | 104±2μs                   | 0.91  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_and'>, 1, 1, 1, 'I') |
| -      | 239±3μs                      | 216±4μs                   | 0.91  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_and'>, 1, 1, 1, 'q') |
| -      | 240±5μs                      | 218±4μs                   | 0.91  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_or'>, 1, 1, 1, 'Q') |
| -      | 33.2±0.4μs                   | 30.2±1μs                  | 0.91  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_or'>, 1, 1, 1, 'b') |
| -      | 25.1±0.4μs                   | 22.8±0.6μs                | 0.91  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'subtract'>, 1, 1, 1, 'B') |
| -      | 242±5μs                      | 220±2μs                   | 0.91  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'subtract'>, 1, 1, 1, 'Q') |
| -      | 479±20μs                     | 433±1μs                   | 0.9   | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_xor'>, 1, 1, 1, 'L') |
| -      | 53.1±1μs                     | 47.6±2μs                  | 0.9   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'add'>, 1, 1, 1, 'H') |
| -      | 115±3μs                      | 103±0.5μs                 | 0.9   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'add'>, 1, 1, 1, 'I') |
| -      | 52.9±1μs                     | 47.6±3μs                  | 0.9   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_or'>, 1, 1, 1, 'h') |
| -      | 114±2μs                      | 102±3μs                   | 0.9   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_xor'>, 1, 1, 1, 'I') |
| -      | 24.8±0.6μs                   | 22.3±0.2μs                | 0.9   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_xor'>, 1, 1, 1, 'b') |
| -      | 31.9±0.7μs                   | 28.7±0.3μs                | 0.9   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_or'>, 1, 1, 1, 'b') |
| -      | 61.8±0.4μs                   | 55.5±0.4μs                | 0.9   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_or'>, 1, 1, 1, 'h') |
| -      | 115±0.9μs                    | 104±4μs                   | 0.9   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'I') |
| -      | 247±8μs                      | 221±1μs                   | 0.9   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'Q') |
| -      | 116±2μs                      | 105±2μs                   | 0.9   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_or'>, 1, 1, 1, 'I') |
| -      | 52.7±0.3μs                   | 47.6±4μs                  | 0.9   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_xor'>, 1, 1, 1, 'h') |
| -      | 116±4μs                      | 104±0.7μs                 | 0.9   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'subtract'>, 1, 1, 1, 'I') |
| -      | 246±8μs                      | 218±4μs                   | 0.89  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_and'>, 1, 1, 1, 'l') |
| -      | 117±4μs                      | 104±1μs                   | 0.89  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_or'>, 1, 1, 1, 'I') |
| -      | 243±10μs                     | 216±1μs                   | 0.89  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_xor'>, 1, 1, 1, 'Q') |
| -      | 54.9±1μs                     | 48.7±2μs                  | 0.89  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'h') |
| -      | 117±3μs                      | 105±2μs                   | 0.89  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'i') |
| -      | 114±1μs                      | 102±5μs                   | 0.89  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_or'>, 1, 1, 1, 'i') |
| -      | 25.5±1μs                     | 22.7±0.3μs                | 0.89  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'multiply'>, 1, 1, 1, 'b') |
| -      | 206±0.5μs                    | 181±3μs                   | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'right_shift'>, 1, 1, 1, 'b') |
| -      | 225±0.9μs                    | 198±0.9μs                 | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'right_shift'>, 1, 1, 1, 'h') |
| -      | 25.3±0.7μs                   | 22.4±0.7μs                | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'add'>, 1, 1, 1, 'B') |
| -      | 243±5μs                      | 214±6μs                   | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_xor'>, 1, 1, 1, 'L') |
| -      | 60.2±2μs                     | 52.7±0.5μs                | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_and'>, 1, 1, 1, 'H') |
| -      | 25.2±0.2μs                   | 22.3±0.5μs                | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'multiply'>, 1, 1, 1, 'B') |
| -      | 25.1±0.5μs                   | 21.9±0.8μs                | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'multiply'>, 1, 1, 1, 'b') |
| -      | 25.4±0.4μs                   | 22.2±0.6μs                | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'subtract'>, 1, 1, 1, 'b') |
| -      | 25.4±0.2μs                   | 22.3±1μs                  | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'B') |
| -      | 54.2±0.5μs                   | 47.9±3μs                  | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'H') |
| -      | 25.8±0.7μs                   | 22.8±0.5μs                | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_and'>, 1, 1, 1, 'b') |
| -      | 61.2±0.5μs                   | 54.1±1μs                  | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_and'>, 1, 1, 1, 'H') |
| -      | 60.7±0.2μs                   | 53.7±0.3μs                | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_and'>, 1, 1, 1, 'h') |
| -      | 25.6±1μs                     | 22.5±0.6μs                | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'multiply'>, 1, 1, 1, 'B') |
| -      | 118±4μs                      | 103±1μs                   | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'multiply'>, 1, 1, 1, 'I') |
| -      | 476±3μs                      | 416±1μs                   | 0.87  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_or'>, 1, 1, 1, 'Q') |
| -      | 528±0.8μs                    | 459±10μs                  | 0.87  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'multiply'>, 1, 1, 1, 'l') |
| -      | 25.8±0.8μs                   | 22.5±0.3μs                | 0.87  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_and'>, 1, 1, 1, 'b') |
| -      | 249±10μs                     | 217±1μs                   | 0.87  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_and'>, 1, 1, 1, 'q') |
| -      | 25.5±0.3μs                   | 22.1±0.5μs                | 0.87  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'subtract'>, 1, 1, 1, 'B') |
| -      | 25.6±0.5μs                   | 22.2±1μs                  | 0.87  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_or'>, 1, 1, 1, 'B') |
| -      | 54.9±0.8μs                   | 47.6±4μs                  | 0.87  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_or'>, 1, 1, 1, 'h') |
| -      | 536±1μs                      | 459±10μs                  | 0.86  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'multiply'>, 1, 1, 1, 'Q') |
| -      | 26.5±0.4μs                   | 22.9±0.5μs                | 0.86  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'add'>, 1, 1, 1, 'b') |
| -      | 25.2±0.1μs                   | 21.6±0.9μs                | 0.86  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_and'>, 1, 1, 1, 'B') |
| -      | 25.8±0.6μs                   | 22.1±0.7μs                | 0.86  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_or'>, 1, 1, 1, 'b') |
| -      | 148±0.07μs                   | 128±0.8μs                 | 0.86  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'B') |
| -      | 146±0.8μs                    | 125±2μs                   | 0.86  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'h') |
| -      | 26.1±0.2μs                   | 22.3±1μs                  | 0.86  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_or'>, 1, 1, 1, 'b') |
| -      | 25.9±0.3μs                   | 22.2±0.8μs                | 0.86  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_xor'>, 1, 1, 1, 'B') |
| -      | 54.2±0.5μs                   | 46.8±4μs                  | 0.86  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_xor'>, 1, 1, 1, 'H') |
| -      | 26.2±0.4μs                   | 22.5±0.8μs                | 0.86  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_xor'>, 1, 1, 1, 'b') |
| -      | 33.1±0.3μs                   | 28.6±0.3μs                | 0.86  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_and'>, 1, 1, 1, 'b') |
| -      | 32.9±1μs                     | 27.9±0.2μs                | 0.85  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_and'>, 1, 1, 1, 'b') |
| -      | 26.0±0.4μs                   | 22.2±1μs                  | 0.85  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'b') |
| -      | 26.2±0.5μs                   | 22.3±0.4μs                | 0.85  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_and'>, 1, 1, 1, 'B') |
| -      | 33.0±0.3μs                   | 28.0±0.8μs                | 0.85  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_and'>, 1, 1, 1, 'B') |
| -      | 559±5μs                      | 468±10μs                  | 0.84  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'right_shift'>, 1, 1, 1, 'l') |
| -      | 33.0±0.3μs                   | 27.8±0.2μs                | 0.84  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_and'>, 1, 1, 1, 'B') |
| -      | 149±0.3μs                    | 125±0.6μs                 | 0.84  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'b') |
| -      | 146±0.2μs                    | 121±3μs                   | 0.83  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'H') |
| -      | 157±0.5μs                    | 128±3μs                   | 0.82  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'left_shift'>, 1, 1, 1, 'H') |
| -      | 154±0.3μs                    | 126±2μs                   | 0.82  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'left_shift'>, 1, 1, 1, 'h') |
| -      | 536±5μs                      | 439±10μs                  | 0.82  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'multiply'>, 1, 1, 1, 'L') |
| -      | 141±3μs                      | 117±2μs                   | 0.82  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'i') |
| -      | 306±3μs                      | 252±10μs                  | 0.82  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'l') |
| -      | 535±4μs                      | 436±20μs                  | 0.81  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'multiply'>, 1, 1, 1, 'q') |
| -      | 251±3μs                      | 203±4μs                   | 0.81  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'right_shift'>, 1, 1, 1, 'i') |
| -      | 306±4μs                      | 245±8μs                   | 0.8   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'q') |
| -      | 141±2μs                      | 111±0.2μs                 | 0.79  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'I') |
| -      | 306±3μs                      | 241±4μs                   | 0.79  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'Q') |
| -      | 154±3μs                      | 121±2μs                   | 0.79  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'i') |
| -      | 564±6μs                      | 436±2μs                   | 0.77  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'right_shift'>, 1, 1, 1, 'q') |
| -      | 161±0.6μs                    | 121±2μs                   | 0.75  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'left_shift'>, 1, 1, 1, 'B') |
| -      | 161±0.1μs                    | 120±2μs                   | 0.75  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'left_shift'>, 1, 1, 1, 'b') |
| -      | 307±4μs                      | 231±2μs                   | 0.75  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'L') |
| -      | 155±2μs                      | 117±2μs                   | 0.75  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'I') |
| -      | 345±1μs                      | 258±6μs                   | 0.75  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'q') |
| -      | 361±3μs                      | 251±4μs                   | 0.7   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'l') |
| -      | 184±0.7μs                    | 124±2μs                   | 0.68  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'right_shift'>, 1, 1, 1, 'H') |
| -      | 344±3μs                      | 229±1μs                   | 0.67  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'Q') |
| -      | 360±1μs                      | 233±4μs                   | 0.65  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'L') |
| -      | 192±0.1μs                    | 121±1μs                   | 0.63  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'right_shift'>, 1, 1, 1, 'B') |
| -      | 409±4μs                      | 232±10μs                  | 0.57  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'multiply'>, 1, 1, 1, 'l') |
| -      | 404±0.3μs                    | 222±3μs                   | 0.55  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'multiply'>, 1, 1, 1, 'l') |
| -      | 404±1μs                      | 223±3μs                   | 0.55  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'multiply'>, 1, 1, 1, 'q') |
| -      | 90.5±0.6μs                   | 49.1±4μs                  | 0.54  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_and'>, 1, 1, 1, 'h') |
| -      | 404±0.3μs                    | 218±7μs                   | 0.54  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'multiply'>, 1, 1, 1, 'L') |
| -      | 404±1μs                      | 219±2μs                   | 0.54  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'multiply'>, 1, 1, 1, 'Q') |
| -      | 408±3μs                      | 218±6μs                   | 0.53  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'multiply'>, 1, 1, 1, 'L') |
| -      | 408±5μs                      | 218±0.8μs                 | 0.53  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'multiply'>, 1, 1, 1, 'Q') |
| -      | 409±7μs                      | 218±0.8μs                 | 0.53  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'multiply'>, 1, 1, 1, 'q') |
| -      | 45.6±0.1μs                   | 21.7±0.9μs                | 0.48  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_xor'>, 1, 1, 1, 'B') |

**920 B 切换SVE向量化后，多数用例性能提升明显，且无性能劣化。**

```shell
perf record -g -D 800 asv run v2.4.3..HEAD -b "bench_ufunc_strides.BinaryIntContig.time_binary\(<ufunc 'multiply'>, 1, 1, 1, 'l'\)"

       │474:   cntd    x1
       │       whilelo p0.d, xzr, x6
       │       ptrue   p1.b
 14.30 │480:   ld1d    {z1.d}, p0/z, [x4, x0, lsl #3]                                                                    
 38.34 │       ld1d    {z0.d}, p0/z, [x5, x0, lsl #3]                                                                    
       │       mul     z0.d, p1/m, z0.d, z1.d
 47.36 │       st1d    {z0.d}, p0, [x3, x0, lsl #3]                                                                      
       │       add     x0, x0, x1
       │       whilelo p0.d, x0, x6
       │     ↑ b.ne    480
       │     ← ret
```



# 950 SVE 向量化后对比NEON性能劣化

| Change | Before [8bcb2e72] <v2.4.3^0> | After [94143059] | Ratio | Benchmark (Parameter)                                        |
| ------ | ---------------------------- | ---------------- | ----- | ------------------------------------------------------------ |
| +      | 28.2±0.2μs                   | 42.6±3μs         | 1.51  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_and'>, 1, 1, 1, 'b') |
| +      | 27.7±0.3μs                   | 41.2±2μs         | 1.49  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'add'>, 1, 1, 1, 'b') |
| +      | 27.6±0.4μs                   | 40.7±1μs         | 1.48  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_or'>, 1, 1, 1, 'B') |
| +      | 28.2±0.09μs                  | 41.1±2μs         | 1.46  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_and'>, 1, 1, 1, 'B') |
| +      | 28.1±0.4μs                   | 41.0±2μs         | 1.46  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'multiply'>, 1, 1, 1, 'B') |
| +      | 27.6±0.2μs                   | 40.4±0.3μs       | 1.46  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_and'>, 1, 1, 1, 'B') |
| +      | 28.3±0.1μs                   | 40.6±0.3μs       | 1.44  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_and'>, 1, 1, 1, 'B') |
| +      | 28.1±0.2μs                   | 40.5±0.2μs       | 1.44  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_and'>, 1, 1, 1, 'b') |
| +      | 28.1±0.2μs                   | 40.6±1μs         | 1.44  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'subtract'>, 1, 1, 1, 'b') |
| +      | 27.7±0.2μs                   | 40.0±0.2μs       | 1.44  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'subtract'>, 1, 1, 1, 'b') |
| +      | 27.8±0.3μs                   | 39.6±0.2μs       | 1.43  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_and'>, 1, 1, 1, 'b') |
| +      | 27.6±0.2μs                   | 39.4±0.2μs       | 1.43  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_or'>, 1, 1, 1, 'B') |
| +      | 28.0±0.3μs                   | 39.9±0.2μs       | 1.43  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_xor'>, 1, 1, 1, 'b') |
| +      | 27.6±0.3μs                   | 39.6±0.3μs       | 1.43  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'B') |
| +      | 28.0±0.2μs                   | 39.9±0.3μs       | 1.43  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_or'>, 1, 1, 1, 'B') |
| +      | 27.9±0.4μs                   | 39.7±0.2μs       | 1.42  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'add'>, 1, 1, 1, 'B') |
| +      | 27.9±0.2μs                   | 39.6±0.3μs       | 1.42  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_xor'>, 1, 1, 1, 'B') |
| +      | 27.7±0.2μs                   | 39.3±0.5μs       | 1.42  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'subtract'>, 1, 1, 1, 'B') |
| +      | 27.5±0.2μs                   | 39.2±0.2μs       | 1.42  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_xor'>, 1, 1, 1, 'B') |
| +      | 28.0±0.4μs                   | 39.8±0.6μs       | 1.42  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'multiply'>, 1, 1, 1, 'b') |
| +      | 27.9±0.2μs                   | 39.6±0.7μs       | 1.42  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'right_shift'>, 1, 1, 1, 'b') |
| +      | 28.1±0.5μs                   | 39.5±0.2μs       | 1.41  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'b') |
| +      | 27.9±0.2μs                   | 39.3±3μs         | 1.41  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_and'>, 1, 1, 1, 'b') |
| +      | 28.2±0.3μs                   | 39.7±0.2μs       | 1.41  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_xor'>, 1, 1, 1, 'b') |
| +      | 28.3±0.5μs                   | 39.8±0.2μs       | 1.41  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'multiply'>, 1, 1, 1, 'B') |
| +      | 28.7±0.8μs                   | 40.2±3μs         | 1.4   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_xor'>, 1, 1, 1, 'b') |
| +      | 28.2±0.2μs                   | 39.5±0.2μs       | 1.4   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'subtract'>, 1, 1, 1, 'B') |
| +      | 28.4±0.5μs                   | 39.5±0.2μs       | 1.39  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_or'>, 1, 1, 1, 'b') |
| +      | 28.3±0.3μs                   | 39.4±0.6μs       | 1.39  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_or'>, 1, 1, 1, 'b') |
| +      | 28.7±0.2μs                   | 40.0±0.4μs       | 1.39  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_or'>, 1, 1, 1, 'b') |
| +      | 467±2μs                      | 640±10μs         | 1.37  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_or'>, 1, 1, 1, 'L') |
| +      | 28.2±0.4μs                   | 38.2±2μs         | 1.36  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_or'>, 1, 1, 1, 'B') |
| +      | 28.1±0.2μs                   | 38.1±1μs         | 1.36  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_xor'>, 1, 1, 1, 'B') |
| +      | 28.3±0.1μs                   | 38.2±1μs         | 1.35  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_or'>, 1, 1, 1, 'b') |
| +      | 27.8±0.08μs                  | 37.4±1μs         | 1.35  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_xor'>, 1, 1, 1, 'b') |
| +      | 27.9±0.2μs                   | 37.4±1μs         | 1.34  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_xor'>, 1, 1, 1, 'B') |
| +      | 28.1±0.5μs                   | 37.4±1μs         | 1.33  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_and'>, 1, 1, 1, 'B') |
| +      | 465±7μs                      | 613±10μs         | 1.32  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'add'>, 1, 1, 1, 'l') |
| +      | 28.2±0.2μs                   | 37.1±1μs         | 1.32  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'multiply'>, 1, 1, 1, 'b') |
| +      | 468±6μs                      | 613±8μs          | 1.31  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_or'>, 1, 1, 1, 'q') |
| +      | 467±1μs                      | 609±6μs          | 1.31  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_xor'>, 1, 1, 1, 'L') |
| +      | 480±10μs                     | 627±20μs         | 1.31  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_xor'>, 1, 1, 1, 'l') |
| +      | 479±20μs                     | 624±20μs         | 1.3   | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'add'>, 1, 1, 1, 'q') |
| +      | 50.5±0.2μs                   | 65.9±0.9μs       | 1.3   | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_xor'>, 1, 1, 1, 'B') |
| +      | 54.6±0.07μs                  | 70.8±4μs         | 1.3   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_and'>, 1, 1, 1, 'h') |
| +      | 482±6μs                      | 621±20μs         | 1.29  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_xor'>, 1, 1, 1, 'Q') |
| +      | 486±10μs                     | 625±2μs          | 1.29  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'multiply'>, 1, 1, 1, 'l') |
| +      | 482±1μs                      | 615±10μs         | 1.28  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_or'>, 1, 1, 1, 'l') |
| +      | 489±9μs                      | 624±6μs          | 1.28  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'multiply'>, 1, 1, 1, 'Q') |
| +      | 488±3μs                      | 624±10μs         | 1.28  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'subtract'>, 1, 1, 1, 'Q') |
| +      | 491±10μs                     | 630±20μs         | 1.28  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'subtract'>, 1, 1, 1, 'l') |
| +      | 489±9μs                      | 625±20μs         | 1.28  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'subtract'>, 1, 1, 1, 'q') |
| +      | 492±7μs                      | 622±3μs          | 1.27  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_and'>, 1, 1, 1, 'L') |
| +      | 492±10μs                     | 622±10μs         | 1.27  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_and'>, 1, 1, 1, 'Q') |
| +      | 485±1μs                      | 615±5μs          | 1.27  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_and'>, 1, 1, 1, 'l') |
| +      | 487±20μs                     | 618±5μs          | 1.27  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_and'>, 1, 1, 1, 'q') |
| +      | 309±2μs                      | 391±20μs         | 1.27  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_or'>, 1, 1, 1, 'l') |
| +      | 488±10μs                     | 615±10μs         | 1.26  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'add'>, 1, 1, 1, 'Q') |
| +      | 494±20μs                     | 623±10μs         | 1.26  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_xor'>, 1, 1, 1, 'q') |
| +      | 504±20μs                     | 633±20μs         | 1.26  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'subtract'>, 1, 1, 1, 'L') |
| +      | 54.1±1μs                     | 67.4±3μs         | 1.25  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_xor'>, 1, 1, 1, 'b') |
| +      | 496±10μs                     | 616±4μs          | 1.24  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_or'>, 1, 1, 1, 'Q') |
| +      | 93.4±0.5μs                   | 115±0.2μs        | 1.24  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_and'>, 1, 1, 1, 'H') |
| +      | 94.7±0.4μs                   | 117±0.3μs        | 1.24  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_xor'>, 1, 1, 1, 'H') |
| +      | 481±4μs                      | 593±6μs          | 1.23  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'left_shift'>, 1, 1, 1, 'q') |
| +      | 54.0±0.1μs                   | 66.7±2μs         | 1.23  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_and'>, 1, 1, 1, 'B') |
| +      | 505±20μs                     | 624±7μs          | 1.23  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'multiply'>, 1, 1, 1, 'L') |
| +      | 308±1μs                      | 379±20μs         | 1.23  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_xor'>, 1, 1, 1, 'L') |
| +      | 308±3μs                      | 378±20μs         | 1.23  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_xor'>, 1, 1, 1, 'q') |
| +      | 54.4±0.09μs                  | 66.7±0.7μs       | 1.23  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_and'>, 1, 1, 1, 'H') |
| +      | 54.4±0.06μs                  | 66.9±1μs         | 1.23  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_and'>, 1, 1, 1, 'H') |
| +      | 486±2μs                      | 595±10μs         | 1.22  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'left_shift'>, 1, 1, 1, 'L') |
| +      | 93.5±0.2μs                   | 114±0.8μs        | 1.22  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_and'>, 1, 1, 1, 'h') |
| +      | 94.4±0.3μs                   | 115±3μs          | 1.22  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_xor'>, 1, 1, 1, 'h') |
| +      | 54.5±0.05μs                  | 66.5±7μs         | 1.22  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_xor'>, 1, 1, 1, 'h') |
| +      | 308±3μs                      | 374±10μs         | 1.21  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_and'>, 1, 1, 1, 'q') |
| +      | 313±3μs                      | 378±20μs         | 1.21  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_or'>, 1, 1, 1, 'L') |
| +      | 311±1μs                      | 376±20μs         | 1.21  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_xor'>, 1, 1, 1, 'Q') |
| +      | 145±0.7μs                    | 176±3μs          | 1.21  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'I') |
| +      | 54.5±0.05μs                  | 66.0±0.4μs       | 1.21  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_and'>, 1, 1, 1, 'h') |
| +      | 53.7±0.2μs                   | 64.4±2μs         | 1.2   | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_and'>, 1, 1, 1, 'b') |
| +      | 313±5μs                      | 376±20μs         | 1.2   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_or'>, 1, 1, 1, 'Q') |
| +      | 54.4±0.05μs                  | 65.2±5μs         | 1.2   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_xor'>, 1, 1, 1, 'H') |
| +      | 305±3μs                      | 365±10μs         | 1.2   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'subtract'>, 1, 1, 1, 'Q') |
| +      | 517±20μs                     | 615±10μs         | 1.19  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'add'>, 1, 1, 1, 'L') |
| +      | 487±1μs                      | 579±7μs          | 1.19  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'left_shift'>, 1, 1, 1, 'l') |
| +      | 523±10μs                     | 625±0.5μs        | 1.19  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'multiply'>, 1, 1, 1, 'q') |
| +      | 508±3μs                      | 607±5μs          | 1.19  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'right_shift'>, 1, 1, 1, 'q') |
| +      | 299±1μs                      | 356±0.8μs        | 1.19  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'l') |
| +      | 306±3μs                      | 365±3μs          | 1.19  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'L') |
| +      | 312±0.8μs                    | 370±8μs          | 1.19  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'L') |
| +      | 176±2μs                      | 207±2μs          | 1.18  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_xor'>, 1, 1, 1, 'i') |
| +      | 493±10μs                     | 583±10μs         | 1.18  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'right_shift'>, 1, 1, 1, 'Q') |
| +      | 231±0.8μs                    | 272±1μs          | 1.18  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'right_shift'>, 1, 1, 1, 'i') |
| +      | 514±9μs                      | 608±6μs          | 1.18  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'right_shift'>, 1, 1, 1, 'l') |
| +      | 303±4μs                      | 358±6μs          | 1.18  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'q') |
| +      | 311±0.7μs                    | 367±6μs          | 1.18  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'q') |
| +      | 310±0.9μs                    | 367±10μs         | 1.18  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'subtract'>, 1, 1, 1, 'L') |
| +      | 97.4±0.8μs                   | 114±0.6μs        | 1.17  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_or'>, 1, 1, 1, 'H') |
| +      | 229±0.3μs                    | 269±4μs          | 1.17  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'multiply'>, 1, 1, 1, 'i') |
| +      | 497±20μs                     | 583±7μs          | 1.17  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'right_shift'>, 1, 1, 1, 'L') |
| +      | 309±0.6μs                    | 363±10μs         | 1.17  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'add'>, 1, 1, 1, 'l') |
| +      | 304±5μs                      | 355±4μs          | 1.17  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'L') |
| +      | 308±4μs                      | 361±2μs          | 1.17  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'Q') |
| +      | 304±1μs                      | 356±4μs          | 1.17  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'q') |
| +      | 313±3μs                      | 365±20μs         | 1.17  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'subtract'>, 1, 1, 1, 'L') |
| +      | 310±0.7μs                    | 362±4μs          | 1.17  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'subtract'>, 1, 1, 1, 'l') |
| +      | 54.3±1μs                     | 62.9±0.5μs       | 1.16  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_or'>, 1, 1, 1, 'b') |
| +      | 230±0.2μs                    | 266±3μs          | 1.16  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_xor'>, 1, 1, 1, 'I') |
| +      | 56.4±0.2μs                   | 65.7±1μs         | 1.16  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_or'>, 1, 1, 1, 'B') |
| +      | 57.2±0.4μs                   | 66.1±0.2μs       | 1.16  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_or'>, 1, 1, 1, 'b') |
| +      | 150±0.7μs                    | 175±0.5μs        | 1.16  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'i') |
| +      | 314±5μs                      | 364±10μs         | 1.16  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_xor'>, 1, 1, 1, 'l') |
| +      | 491±5μs                      | 566±4μs          | 1.15  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'left_shift'>, 1, 1, 1, 'Q') |
| +      | 176±0.8μs                    | 203±2μs          | 1.15  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_or'>, 1, 1, 1, 'I') |
| +      | 310±0.7μs                    | 356±10μs         | 1.15  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'add'>, 1, 1, 1, 'q') |
| +      | 308±9μs                      | 355±4μs          | 1.15  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_and'>, 1, 1, 1, 'l') |
| +      | 154±2μs                      | 177±0.5μs        | 1.15  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'I') |
| +      | 306±0.9μs                    | 352±0.4μs        | 1.15  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'l') |
| +      | 317±5μs                      | 366±0.4μs        | 1.15  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_and'>, 1, 1, 1, 'q') |
| +      | 74.8±2μs                     | 86.3±0.5μs       | 1.15  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'right_shift'>, 1, 1, 1, 'h') |
| +      | 230±4μs                      | 262±4μs          | 1.14  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'add'>, 1, 1, 1, 'I') |
| +      | 178±1μs                      | 203±0.6μs        | 1.14  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_or'>, 1, 1, 1, 'i') |
| +      | 176±1μs                      | 201±0.3μs        | 1.14  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_xor'>, 1, 1, 1, 'I') |
| +      | 230±0.6μs                    | 262±5μs          | 1.14  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'multiply'>, 1, 1, 1, 'I') |
| +      | 55.2±0.4μs                   | 63.0±0.3μs       | 1.14  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'multiply'>, 1, 1, 1, 'b') |
| +      | 312±2μs                      | 355±0.7μs        | 1.14  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'add'>, 1, 1, 1, 'L') |
| +      | 310±1μs                      | 355±7μs          | 1.14  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'add'>, 1, 1, 1, 'Q') |
| +      | 308±2μs                      | 350±10μs         | 1.14  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'subtract'>, 1, 1, 1, 'q') |
| +      | 309±0.5μs                    | 352±2μs          | 1.14  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_and'>, 1, 1, 1, 'l') |
| +      | 308±0.8μs                    | 351±3μs          | 1.14  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_or'>, 1, 1, 1, 'Q') |
| +      | 154±1μs                      | 176±0.5μs        | 1.14  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'right_shift'>, 1, 1, 1, 'i') |
| +      | 54.9±1μs                     | 61.9±0.8μs       | 1.13  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'add'>, 1, 1, 1, 'b') |
| +      | 55.6±0.2μs                   | 62.7±0.3μs       | 1.13  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_and'>, 1, 1, 1, 'B') |
| +      | 113±1μs                      | 128±0.3μs        | 1.13  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_and'>, 1, 1, 1, 'h') |
| +      | 180±1μs                      | 204±0.6μs        | 1.13  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_and'>, 1, 1, 1, 'I') |
| +      | 101±0.8μs                    | 114±1μs          | 1.13  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_or'>, 1, 1, 1, 'h') |
| +      | 232±2μs                      | 263±5μs          | 1.13  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'subtract'>, 1, 1, 1, 'I') |
| +      | 74.5±0.5μs                   | 84.1±0.7μs       | 1.13  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'add'>, 1, 1, 1, 'h') |
| +      | 316±4μs                      | 357±6μs          | 1.13  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'l') |
| +      | 313±2μs                      | 355±4μs          | 1.13  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_or'>, 1, 1, 1, 'L') |
| +      | 312±2μs                      | 352±5μs          | 1.13  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_xor'>, 1, 1, 1, 'L') |
| +      | 311±4μs                      | 353±6μs          | 1.13  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_xor'>, 1, 1, 1, 'Q') |
| +      | 312±4μs                      | 353±1μs          | 1.13  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'right_shift'>, 1, 1, 1, 'q') |
| +      | 232±2μs                      | 260±3μs          | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_and'>, 1, 1, 1, 'I') |
| +      | 56.0±0.7μs                   | 62.9±0.2μs       | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_and'>, 1, 1, 1, 'b') |
| +      | 234±8μs                      | 262±2μs          | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_and'>, 1, 1, 1, 'i') |
| +      | 232±4μs                      | 259±0.3μs        | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_or'>, 1, 1, 1, 'i') |
| +      | 56.0±0.4μs                   | 62.4±0.4μs       | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_xor'>, 1, 1, 1, 'B') |
| +      | 357±3μs                      | 401±6μs          | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_and'>, 1, 1, 1, 'L') |
| +      | 178±3μs                      | 200±2μs          | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_and'>, 1, 1, 1, 'i') |
| +      | 362±1μs                      | 406±2μs          | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_xor'>, 1, 1, 1, 'Q') |
| +      | 56.0±0.3μs                   | 62.9±0.1μs       | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'multiply'>, 1, 1, 1, 'B') |
| +      | 115±0.7μs                    | 128±3μs          | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'multiply'>, 1, 1, 1, 'h') |
| +      | 116±0.5μs                    | 130±2μs          | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'subtract'>, 1, 1, 1, 'H') |
| +      | 74.5±1μs                     | 83.3±0.9μs       | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_and'>, 1, 1, 1, 'h') |
| +      | 322±6μs                      | 362±20μs         | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_or'>, 1, 1, 1, 'q') |
| +      | 74.2±0.8μs                   | 83.5±1μs         | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_xor'>, 1, 1, 1, 'h') |
| +      | 310±0.9μs                    | 348±6μs          | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_xor'>, 1, 1, 1, 'l') |
| +      | 73.9±0.4μs                   | 82.7±2μs         | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'multiply'>, 1, 1, 1, 'H') |
| +      | 315±3μs                      | 353±10μs         | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'Q') |
| +      | 154±0.5μs                    | 172±2μs          | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_and'>, 1, 1, 1, 'i') |
| +      | 152±7μs                      | 170±2μs          | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_or'>, 1, 1, 1, 'I') |
| +      | 74.3±0.4μs                   | 83.6±2μs         | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_xor'>, 1, 1, 1, 'H') |
| +      | 314±3μs                      | 354±2μs          | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_xor'>, 1, 1, 1, 'q') |
| +      | 73.5±1μs                     | 82.6±0.6μs       | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'multiply'>, 1, 1, 1, 'h') |
| +      | 311±5μs                      | 347±5μs          | 1.12  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'right_shift'>, 1, 1, 1, 'l') |
| +      | 115±0.7μs                    | 128±2μs          | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'add'>, 1, 1, 1, 'H') |
| +      | 231±2μs                      | 257±0.7μs        | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'add'>, 1, 1, 1, 'i') |
| +      | 56.5±0.8μs                   | 62.6±0.8μs       | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_or'>, 1, 1, 1, 'B') |
| +      | 233±1μs                      | 259±0.4μs        | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_or'>, 1, 1, 1, 'I') |
| +      | 115±0.3μs                    | 128±0.4μs        | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_xor'>, 1, 1, 1, 'H') |
| +      | 55.8±0.2μs                   | 62.1±0.1μs       | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_xor'>, 1, 1, 1, 'b') |
| +      | 230±0.7μs                    | 256±2μs          | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_xor'>, 1, 1, 1, 'i') |
| +      | 364±4μs                      | 402±6μs          | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_or'>, 1, 1, 1, 'L') |
| +      | 154±0.7μs                    | 170±1μs          | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'add'>, 1, 1, 1, 'i') |
| +      | 74.8±2μs                     | 82.9±0.2μs       | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_and'>, 1, 1, 1, 'H') |
| +      | 311±5μs                      | 343±3μs          | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_and'>, 1, 1, 1, 'L') |
| +      | 154±2μs                      | 170±0.3μs        | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_and'>, 1, 1, 1, 'i') |
| +      | 74.9±2μs                     | 82.8±0.3μs       | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_or'>, 1, 1, 1, 'H') |
| +      | 153±0.6μs                    | 170±0.8μs        | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'multiply'>, 1, 1, 1, 'I') |
| +      | 75.0±0.6μs                   | 83.0±0.2μs       | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'bitwise_and'>, 1, 1, 1, 'H') |
| +      | 75.0±1μs                     | 83.1±0.6μs       | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'multiply'>, 1, 1, 1, 'H') |
| +      | 155±0.8μs                    | 172±3μs          | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'multiply'>, 1, 1, 1, 'I') |
| +      | 74.5±0.2μs                   | 82.9±0.4μs       | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'subtract'>, 1, 1, 1, 'h') |
| +      | 314±3μs                      | 349±3μs          | 1.11  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'subtract'>, 1, 1, 1, 'q') |
| +      | 116±1μs                      | 128±1μs          | 1.1   | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'add'>, 1, 1, 1, 'h') |
| +      | 116±0.7μs                    | 128±1μs          | 1.1   | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_and'>, 1, 1, 1, 'H') |
| +      | 115±0.8μs                    | 127±2μs          | 1.1   | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_or'>, 1, 1, 1, 'H') |
| +      | 114±0.2μs                    | 126±1μs          | 1.1   | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'bitwise_or'>, 1, 1, 1, 'h') |
| +      | 362±6μs                      | 399±9μs          | 1.1   | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'logical_xor'>, 1, 1, 1, 'L') |
| +      | 56.4±0.2μs                   | 62.0±0.3μs       | 1.1   | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'subtract'>, 1, 1, 1, 'B') |
| +      | 56.1±0.6μs                   | 61.9±0.2μs       | 1.1   | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'subtract'>, 1, 1, 1, 'b') |
| +      | 75.1±0.9μs                   | 83.0±0.9μs       | 1.1   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'add'>, 1, 1, 1, 'H') |
| +      | 310±3μs                      | 343±3μs          | 1.1   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'bitwise_and'>, 1, 1, 1, 'Q') |
| +      | 310±2μs                      | 342±3μs          | 1.1   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'subtract'>, 1, 1, 1, 'Q') |
| +      | 75.0±0.5μs                   | 82.8±0.4μs       | 1.1   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'H') |
| +      | 75.1±0.2μs                   | 82.8±0.1μs       | 1.1   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'add'>, 1, 1, 1, 'h') |
| +      | 75.8±0.7μs                   | 83.6±0.7μs       | 1.1   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'subtract'>, 1, 1, 1, 'H') |
| +      | 154±2μs                      | 171±2μs          | 1.1   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'subtract'>, 1, 1, 1, 'I') |
| +      | 316±3μs                      | 348±0.9μs        | 1.1   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'subtract'>, 1, 1, 1, 'l') |
| -      | 112±0.2μs                    | 100±2μs          | 0.9   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'b') |
| -      | 116±0.2μs                    | 105±1μs          | 0.9   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_and'>, 1, 1, 1, 'i') |
| -      | 111±0.09μs                   | 98.6±0.7μs       | 0.89  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'B') |
| -      | 389±2μs                      | 346±3μs          | 0.89  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'multiply'>, 1, 1, 1, 'Q') |
| -      | 411±10μs                     | 364±7μs          | 0.89  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'multiply'>, 1, 1, 1, 'q') |
| -      | 154±0.2μs                    | 137±1μs          | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'left_shift'>, 1, 1, 1, 'h') |
| -      | 105±0.04μs                   | 92.5±1μs         | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'h') |
| -      | 117±0.09μs                   | 102±0.6μs        | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_xor'>, 1, 1, 1, 'i') |
| -      | 116±0.2μs                    | 102±0.9μs        | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_xor'>, 1, 1, 1, 'I') |
| -      | 116±0.3μs                    | 102±0.6μs        | 0.88  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_xor'>, 1, 1, 1, 'i') |
| -      | 155±0.5μs                    | 134±1μs          | 0.87  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'left_shift'>, 1, 1, 1, 'H') |
| -      | 117±0.07μs                   | 102±0.5μs        | 0.87  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_xor'>, 1, 1, 1, 'I') |
| -      | 244±0.4μs                    | 212±8μs          | 0.87  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_xor'>, 1, 1, 1, 'Q') |
| -      | 106±0.7μs                    | 90.0±1μs         | 0.85  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'left_shift'>, 1, 1, 1, 'H') |
| -      | 124±0.2μs                    | 105±5μs          | 0.85  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_or'>, 1, 1, 1, 'I') |
| -      | 411±20μs                     | 350±4μs          | 0.85  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'multiply'>, 1, 1, 1, 'Q') |
| -      | 414±20μs                     | 350±2μs          | 0.85  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'multiply'>, 1, 1, 1, 'l') |
| -      | 245±0.9μs                    | 205±5μs          | 0.84  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_xor'>, 1, 1, 1, 'l') |
| -      | 244±0.3μs                    | 202±3μs          | 0.83  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_xor'>, 1, 1, 1, 'L') |
| -      | 245±1μs                      | 204±6μs          | 0.83  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_xor'>, 1, 1, 1, 'L') |
| -      | 124±0.4μs                    | 101±0.7μs        | 0.82  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_or'>, 1, 1, 1, 'i') |
| -      | 124±0.2μs                    | 100.0±0.9μs      | 0.81  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_or'>, 1, 1, 1, 'I') |
| -      | 123±0.1μs                    | 99.7±0.09μs      | 0.81  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_or'>, 1, 1, 1, 'i') |
| -      | 246±1μs                      | 198±0.9μs        | 0.81  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_xor'>, 1, 1, 1, 'Q') |
| -      | 245±0.9μs                    | 199±0.3μs        | 0.81  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_xor'>, 1, 1, 1, 'l') |
| -      | 246±0.8μs                    | 200±2μs          | 0.81  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_xor'>, 1, 1, 1, 'q') |
| -      | 175±0.4μs                    | 139±0.4μs        | 0.8   | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'right_shift'>, 1, 1, 1, 'H') |
| -      | 244±0.3μs                    | 196±2μs          | 0.8   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_and'>, 1, 1, 1, 'Q') |
| -      | 243±1μs                      | 194±1μs          | 0.8   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_and'>, 1, 1, 1, 'l') |
| -      | 246±0.6μs                    | 194±0.2μs        | 0.79  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_xor'>, 1, 1, 1, 'q') |
| -      | 244±0.7μs                    | 192±1μs          | 0.79  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_and'>, 1, 1, 1, 'q') |
| -      | 245±0.9μs                    | 191±2μs          | 0.78  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_and'>, 1, 1, 1, 'L') |
| -      | 244±0.6μs                    | 189±2μs          | 0.78  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_and'>, 1, 1, 1, 'l') |
| -      | 252±0.2μs                    | 196±10μs         | 0.78  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_or'>, 1, 1, 1, 'q') |
| -      | 244±0.5μs                    | 190±2μs          | 0.78  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_and'>, 1, 1, 1, 'L') |
| -      | 243±1μs                      | 188±2μs          | 0.77  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_and'>, 1, 1, 1, 'Q') |
| -      | 244±0.9μs                    | 188±2μs          | 0.77  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_and'>, 1, 1, 1, 'q') |
| -      | 253±0.2μs                    | 196±10μs         | 0.77  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_or'>, 1, 1, 1, 'Q') |
| -      | 253±1μs                      | 190±1μs          | 0.75  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_or'>, 1, 1, 1, 'L') |
| -      | 251±0.4μs                    | 190±1μs          | 0.75  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_or'>, 1, 1, 1, 'Q') |
| -      | 252±0.6μs                    | 189±0.3μs        | 0.75  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_or'>, 1, 1, 1, 'l') |
| -      | 251±0.3μs                    | 189±2μs          | 0.75  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in1(<ufunc 'logical_or'>, 1, 1, 1, 'q') |
| -      | 252±0.4μs                    | 187±2μs          | 0.74  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_or'>, 1, 1, 1, 'L') |
| -      | 252±0.5μs                    | 185±0.2μs        | 0.73  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'logical_or'>, 1, 1, 1, 'l') |
| -      | 140±0.2μs                    | 99.3±0.7μs       | 0.71  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'B') |
| -      | 141±0.1μs                    | 99.1±0.3μs       | 0.7   | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'b') |
| -      | 134±0.2μs                    | 90.4±0.8μs       | 0.68  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'H') |
| -      | 134±0.1μs                    | 90.6±0.8μs       | 0.68  | bench_ufunc_strides.BinaryIntContig.time_binary_scalar_in0(<ufunc 'right_shift'>, 1, 1, 1, 'h') |
| -      | 162±0.08μs                   | 108±2μs          | 0.67  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'left_shift'>, 1, 1, 1, 'B') |
| -      | 163±0.5μs                    | 108±0.4μs        | 0.66  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'left_shift'>, 1, 1, 1, 'b') |
| -      | 187±0.2μs                    | 107±1μs          | 0.57  | bench_ufunc_strides.BinaryIntContig.time_binary(<ufunc 'right_shift'>, 1, 1, 1, 'B') |

**950 切换SVE向量化后，一大部分用例性能劣化明显，超20%。**

# autovec 性能测试对比

## 测试代码

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <time.h>

#if defined(__GNUC__)
#define NOINLINE __attribute__((noinline))
#else
#define NOINLINE
#endif

/*
 * 防止编译器优化掉结果
 */
volatile double global_sink = 0.0;

/*
 * aligned alloc
 */
static void *aligned_malloc(size_t alignment, size_t size)
{
    void *ptr = NULL;

    int ret = posix_memalign(&ptr, alignment, size);

    if (ret != 0 || ptr == NULL) {
        fprintf(stderr, "posix_memalign failed\n");
        exit(EXIT_FAILURE);
    }

    return ptr;
}

static double now_sec(void)
{
    struct timespec ts;

    clock_gettime(CLOCK_MONOTONIC, &ts);

    return (double)ts.tv_sec + (double)ts.tv_nsec * 1e-9;
}

/*
 * NumPy-style binary loop
 */
#define BINARY_LOOP for (size_t i = 0; i < n; ++i)

/*
 * auto-vectorization kernel
 */
#define DEFINE_BINARY_LOOP(NAME, TYPE, OP)                                                        \
    NOINLINE                                                                                      \
    void NAME(TYPE *__restrict dst, const TYPE *__restrict a, const TYPE *__restrict b, size_t n) \
    {                                                                                             \
        dst = __builtin_assume_aligned(dst, 64);                                                  \
        a = __builtin_assume_aligned(a, 64);                                                      \
        b = __builtin_assume_aligned(b, 64);                                                      \
                                                                                                  \
        BINARY_LOOP                                                                               \
        {                                                                                         \
            dst[i] = a[i] OP b[i];                                                                \
        }                                                                                         \
    }

/*
 * float32
 */
DEFINE_BINARY_LOOP(add_f32, float, +)
DEFINE_BINARY_LOOP(sub_f32, float, -)
DEFINE_BINARY_LOOP(mul_f32, float, *)
DEFINE_BINARY_LOOP(div_f32, float, /)

/*
 * float64
 */
DEFINE_BINARY_LOOP(add_f64, double, +)
DEFINE_BINARY_LOOP(sub_f64, double, -)
DEFINE_BINARY_LOOP(mul_f64, double, *)
DEFINE_BINARY_LOOP(div_f64, double, /)

/*
 * int32
 */
DEFINE_BINARY_LOOP(add_i32, int32_t, +)
DEFINE_BINARY_LOOP(sub_i32, int32_t, -)
DEFINE_BINARY_LOOP(mul_i32, int32_t, *)

/*
 * int64
 */
DEFINE_BINARY_LOOP(add_i64, int64_t, +)
DEFINE_BINARY_LOOP(sub_i64, int64_t, -)
DEFINE_BINARY_LOOP(mul_i64, int64_t, *)

#define DEFINE_RUN_BENCH(NAME, TYPE)                                                                     \
    static void run_##NAME(TYPE *dst, TYPE *a, TYPE *b, size_t n, int repeat)                            \
    {                                                                                                    \
        double t0 = now_sec();                                                                           \
                                                                                                         \
        for (int r = 0; r < repeat; ++r) {                                                               \
            NAME(dst, a, b, n);                                                                          \
            NAME(dst, a, b, n);                                                                          \
            NAME(dst, a, b, n);                                                                          \
            NAME(dst, a, b, n);                                                                          \
        }                                                                                                \
                                                                                                         \
        double t1 = now_sec();                                                                           \
        global_sink += (double)dst[n - 1];                                                               \
                                                                                                         \
        double sec = t1 - t0;                                                                            \
                                                                                                         \
        double bytes = (double)n * sizeof(TYPE) * 3.0 * repeat * 4;                                          \
                                                                                                         \
        printf("%-12s : %8.3f ms   %8.2f GB/s\n", #NAME, sec * 1000.0, bytes / sec / 1e9);               \
    }

DEFINE_RUN_BENCH(add_f32, float)
DEFINE_RUN_BENCH(sub_f32, float)
DEFINE_RUN_BENCH(mul_f32, float)
DEFINE_RUN_BENCH(div_f32, float)

DEFINE_RUN_BENCH(add_f64, double)
DEFINE_RUN_BENCH(sub_f64, double)
DEFINE_RUN_BENCH(mul_f64, double)
DEFINE_RUN_BENCH(div_f64, double)

DEFINE_RUN_BENCH(add_i32, int32_t)
DEFINE_RUN_BENCH(sub_i32, int32_t)
DEFINE_RUN_BENCH(mul_i32, int32_t)

DEFINE_RUN_BENCH(add_i64, int64_t)
DEFINE_RUN_BENCH(sub_i64, int64_t)
DEFINE_RUN_BENCH(mul_i64, int64_t)

static void usage(const char *prog)
{
    fprintf(stderr,
            "Usage: %s <N> <REPEAT>\n"
            "\n"
            "Example:\n"
            "  %s 1000000 20\n",
            prog, prog);
}

int main(int argc, char **argv)
{
    if (argc != 3) {
        usage(argv[0]);
        return 1;
    }

    size_t N = strtoull(argv[1], NULL, 10);
    int repeat = atoi(argv[2]);

    printf("N       = %zu\n", N);
    printf("REPEAT  = %d\n\n", repeat);

    void *a = aligned_malloc(64, N * sizeof(double));
    void *b = aligned_malloc(64, N * sizeof(double));
    void *dst = aligned_malloc(64, N * sizeof(double));

    for (size_t i = 0; i < N; ++i) {
        ((double *)a)[i] = (double)(i % 251) * 0.001;
        ((double *)b)[i] = (double)(i % 127) * 0.002 + 1.0;
    }

    /*
     * float32
     */
    {
        printf("==== float32 ====\n");

        run_add_f32(dst, a, b, N, repeat);
        run_sub_f32(dst, a, b, N, repeat);
        run_mul_f32(dst, a, b, N, repeat);
        run_div_f32(dst, a, b, N, repeat);

        printf("\n");
    }

    /*
     * float64
     */
    {
        printf("==== float64 ====\n");

        run_add_f64(dst, a, b, N, repeat);
        run_sub_f64(dst, a, b, N, repeat);
        run_mul_f64(dst, a, b, N, repeat);
        run_div_f64(dst, a, b, N, repeat);

        printf("\n");
    }

    /*
     * int32
     */
    {
        printf("==== int32 ====\n");

        run_add_i32(dst, a, b, N, repeat);
        run_sub_i32(dst, a, b, N, repeat);
        run_mul_i32(dst, a, b, N, repeat);

        printf("\n");
    }

    /*
     * int64
     */
    {
        printf("==== int64 ====\n");

        run_add_i64(dst, a, b, N, repeat);
        run_sub_i64(dst, a, b, N, repeat);
        run_mul_i64(dst, a, b, N, repeat);

        printf("\n");
    }

    free(a);
    free(b);
    free(dst);

    printf("global_sink = %lf\n", global_sink);

    return 0;
}
```

```
gcc -O3  -march=armv8.2-a+simd     autovec.c     -o bench_sve
gcc -O3  -march=armv8.2-a+sve     autovec.c     -o bench_sve

./bench_sve 1000000 20
```



## 920B 

**NEON**

```
N       = 1000000
REPEAT  = 20

==== float32 ====
add_f32      :    4.355 ms      55.11 GB/s
sub_f32      :    3.714 ms      64.62 GB/s
mul_f32      :    3.691 ms      65.02 GB/s
div_f32      :    4.395 ms      54.61 GB/s

==== float64 ====
add_f64      :    8.328 ms      57.64 GB/s
sub_f64      :    7.863 ms      61.05 GB/s
mul_f64      :    7.849 ms      61.15 GB/s
div_f64      :   10.054 ms      47.74 GB/s

==== int32 ====
add_i32      :    3.768 ms      63.69 GB/s
sub_i32      :    3.694 ms      64.98 GB/s
mul_i32      :    3.713 ms      64.64 GB/s

==== int64 ====
add_i64      :    7.790 ms      61.62 GB/s
sub_i64      :    7.800 ms      61.54 GB/s
mul_i64      :   10.411 ms      46.10 GB/s
```

**SVE**

```
N       = 1000000
REPEAT  = 20

==== float32 ====
add_f32      :    4.360 ms      55.04 GB/s
sub_f32      :    3.741 ms      64.15 GB/s
mul_f32      :    3.743 ms      64.12 GB/s
div_f32      :    7.387 ms      32.49 GB/s

==== float64 ====
add_f64      :    8.221 ms      58.39 GB/s
sub_f64      :    7.895 ms      60.80 GB/s
mul_f64      :    7.877 ms      60.94 GB/s
div_f64      :   16.937 ms      28.34 GB/s

==== int32 ====
add_i32      :    3.820 ms      62.83 GB/s
sub_i32      :    3.756 ms      63.90 GB/s
mul_i32      :    3.759 ms      63.85 GB/s

==== int64 ====
add_i64      :    7.858 ms      61.08 GB/s
sub_i64      :    7.848 ms      61.16 GB/s
mul_i64      :    7.840 ms      61.22 GB/s
```

| Operation   | NEON  | SVE   | SVE vs NEON |
| ----------- | ----- | ----- | ----------- |
| float32 add | 55.11 | 55.04 | 1.00x       |
| float32 sub | 64.62 | 64.15 | 0.99x       |
| float32 mul | 65.02 | 64.12 | 0.99x       |
| float32 div | 54.61 | 32.49 | **0.59x**   |

| Operation   | NEON  | SVE   | SVE vs NEON |
| ----------- | ----- | ----- | ----------- |
| float64 add | 57.64 | 58.39 | 1.01x       |
| float64 sub | 61.05 | 60.80 | 1.00x       |
| float64 mul | 61.15 | 60.94 | 1.00x       |
| float64 div | 47.74 | 28.34 | **0.59x**   |

| Operation | NEON  | SVE   | SVE vs NEON |
| --------- | ----- | ----- | ----------- |
| int32 add | 63.69 | 62.83 | 0.99x       |
| int32 sub | 64.98 | 63.90 | 0.98x       |
| int32 mul | 64.64 | 63.85 | 0.99x       |

| Operation | NEON  | SVE   | SVE vs NEON |
| --------- | ----- | ----- | ----------- |
| int64 add | 61.62 | 61.08 | 0.99x       |
| int64 sub | 61.54 | 61.16 | 0.99x       |
| int64 mul | 46.10 | 61.22 | **1.33x**   |

**总结：加减乘除运算从 NEON 向量化切换到 SVE，920B 64整型位整型提升30%，浮点除法严重劣化 40%。**（整型提升符合预取，除法劣化需要分析）

## 950

NEON

```
N       = 1000000
REPEAT  = 20

==== float32 ====
add_f32      :    5.496 ms      43.67 GB/s
sub_f32      :    4.529 ms      52.99 GB/s
mul_f32      :    4.584 ms      52.35 GB/s
div_f32      :    4.630 ms      51.83 GB/s

==== float64 ====
add_f64      :   10.002 ms      47.99 GB/s
sub_f64      :    9.497 ms      50.54 GB/s
mul_f64      :    9.447 ms      50.81 GB/s
div_f64      :    9.386 ms      51.14 GB/s

==== int32 ====
add_i32      :    4.554 ms      52.70 GB/s
sub_i32      :    4.553 ms      52.71 GB/s
mul_i32      :    4.476 ms      53.62 GB/s

==== int64 ====
add_i64      :    9.340 ms      51.39 GB/s
sub_i64      :    9.355 ms      51.31 GB/s
mul_i64      :    9.663 ms      49.67 GB/s
```

SVE

```
N       = 1000000
REPEAT  = 20

==== float32 ====
add_f32      :    5.915 ms      40.58 GB/s
sub_f32      :    4.947 ms      48.51 GB/s
mul_f32      :    5.037 ms      47.64 GB/s
div_f32      :    4.977 ms      48.22 GB/s

==== float64 ====
add_f64      :   13.743 ms      34.93 GB/s
sub_f64      :   12.614 ms      38.05 GB/s
mul_f64      :   12.417 ms      38.66 GB/s
div_f64      :   12.561 ms      38.21 GB/s

==== int32 ====
add_i32      :    5.384 ms      44.58 GB/s
sub_i32      :    5.033 ms      47.68 GB/s
mul_i32      :    5.020 ms      47.81 GB/s

==== int64 ====
add_i64      :   12.508 ms      38.38 GB/s
sub_i64      :   12.462 ms      38.52 GB/s
mul_i64      :   12.524 ms      38.33 GB/s
```

| Operation   | NEON  | SVE   | SVE vs NEON |
| ----------- | ----- | ----- | ----------- |
| float32 add | 43.67 | 40.58 | 0.93x       |
| float32 sub | 52.99 | 48.51 | 0.92x       |
| float32 mul | 52.35 | 47.64 | 0.91x       |
| float32 div | 51.83 | 48.22 | 0.93x       |

| Operation   | NEON带宽(GB/s) | SVE带宽(GB/s) | SVE vs NEON |
| ----------- | -------------- | ------------- | ----------- |
| float64 add | 47.99          | 34.93         | 0.73x       |
| float64 sub | 50.54          | 38.05         | 0.75x       |
| float64 mul | 50.81          | 38.66         | 0.76x       |
| float64 div | 51.14          | 38.21         | 0.75x       |

| Operation | NEON  | SVE   | SVE vs NEON |
| --------- | ----- | ----- | ----------- |
| int32 add | 52.70 | 44.58 | 0.85x       |
| int32 sub | 52.71 | 47.68 | 0.90x       |
| int32 mul | 53.62 | 47.81 | 0.89x       |

| Operation | NEON  | SVE   | SVE vs NEON |
| --------- | ----- | ----- | ----------- |
| int64 add | 51.39 | 38.38 | 0.75x       |
| int64 sub | 51.31 | 38.52 | 0.75x       |
| int64 mul | 49.67 | 38.33 | 0.77x       |

**总结：加减乘除运算从 NEON 向量化切换到 SVE，950 性能劣化 10%~30%。**

## NEON：920B vs 950

## float32

| Operation | 920B  | 950   | 950 vs 920B |
| --------- | ----- | ----- | ----------- |
| add_f32   | 55.11 | 43.67 | 0.79x       |
| sub_f32   | 64.62 | 52.99 | 0.82x       |
| mul_f32   | 65.02 | 52.35 | 0.81x       |
| div_f32   | 54.61 | 51.83 | 0.95x       |

------

## float64

| Operation | 920B  | 950   | 950 vs 920B |
| --------- | ----- | ----- | ----------- |
| add_f64   | 57.64 | 47.99 | 0.83x       |
| sub_f64   | 61.05 | 50.54 | 0.83x       |
| mul_f64   | 61.15 | 50.81 | 0.83x       |
| div_f64   | 47.74 | 51.14 | 1.07x       |

------

## int32

| Operation | 920B  | 950   | 950 vs 920B |
| --------- | ----- | ----- | ----------- |
| add_i32   | 63.69 | 52.70 | 0.83x       |
| sub_i32   | 64.98 | 52.71 | 0.81x       |
| mul_i32   | 64.64 | 53.62 | 0.83x       |

------

## int64

| Operation | 920B  | 950   | 950 vs 920B |
| --------- | ----- | ----- | ----------- |
| add_i64   | 61.62 | 51.39 | 0.83x       |
| sub_i64   | 61.54 | 51.31 | 0.83x       |
| mul_i64   | 46.10 | 49.67 | 1.08x       |

------

**总结：NEON 向量化加减乘除运算性能，950 落后 920B 15%+。**

## SVE：920B vs 950

## float32

| Operation | 920B  | 950   | 950 vs 920B |
| --------- | ----- | ----- | ----------- |
| add_f32   | 55.04 | 40.58 | 0.74x       |
| sub_f32   | 64.15 | 48.51 | 0.76x       |
| mul_f32   | 64.12 | 47.64 | 0.74x       |
| div_f32   | 32.49 | 48.22 | 1.48x       |

------

## float64

| Operation | 920B  | 950   | 950 vs 920B |
| --------- | ----- | ----- | ----------- |
| add_f64   | 58.39 | 34.93 | 0.60x       |
| sub_f64   | 60.80 | 38.05 | 0.63x       |
| mul_f64   | 60.94 | 38.66 | 0.63x       |
| div_f64   | 28.34 | 38.21 | 1.35x       |

------

## int32

| Operation | 920B  | 950   | 950 vs 920B |
| --------- | ----- | ----- | ----------- |
| add_i32   | 62.83 | 44.58 | 0.71x       |
| sub_i32   | 63.90 | 47.68 | 0.75x       |
| mul_i32   | 63.85 | 47.81 | 0.75x       |

------

## int64

| Operation | 920B  | 950   | 950 vs 920B |
| --------- | ----- | ----- | ----------- |
| add_i64   | 61.08 | 38.38 | 0.63x       |
| sub_i64   | 61.16 | 38.52 | 0.63x       |
| mul_i64   | 61.22 | 38.33 | 0.63x       |

**总结：SVE 向量化加减乘除运算性能，950 落后 920B 30%+。**

**在加减乘除向量计算上，950的NEON及SVE向量化的性能均落后于920B，且从NEON切换至SVE性能明显劣化。**



## 0x710b 矢量寄存器读寄存器冲突

### perf stat 数据

```
 Performance counter stats for 'taskset -c 0 ./bench_autosve2 1000000 20':

     2,977,566,660      instructions                     #    2.33  insn per cycle            
     1,280,046,791      cycles                                                                
         1,004,334      r710b      # <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< 

       0.496039251 seconds time elapsed

       0.489201000 seconds user
       0.003975000 seconds sys
```

```
 Performance counter stats for 'taskset -c 0 ./bench_autoneon2 1000000 20':

     3,257,364,909      instructions                     #    2.78  insn per cycle            
     1,171,586,904      cycles                                                                
           517,545      r710b      # <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<    

       0.454416190 seconds time elapsed

       0.443067000 seconds user
       0.007962000 seconds sys
```

|       | NEON    | SVE       | ratio |
| ----- | ------- | --------- | ----- |
| r710b | 517,545 | 1,004,334 | 1.94  |

**SVE 版本的 0x710b 矢量寄存器冲突严重**。

### devkit 数据

#### SVE:

```
devkit tuner top-down -d 30 -i 1 taskset -c 192 ./bench_autosve2 1000000 200
================================================================================
Version     : DevKit 26.0.RC1
CPU Model   : Kunpeng 950 7592C To Be Filled By O.E.M. CPU @ 2.3GHz
Command     : devkit tuner top-down -d 30 -i 1 taskset -c 192 ./bench_autosve2 1000000 200 
================================================================================

TOP-DOWN Summary Report-3                      Time:2026/08/05 15:38:12
=======================================================================

Top-down metrics of taskset:
Cycles              2,585,586,594
Instructions        6,312,136,959
IPC                 2.44

────────────────────────────────────────────────────────────────────────────────
  Top-down Metrics                        Bound(%)    Preferred Sampling Event  
────────────────────────────────────────────────────────────────────────────────
  Bad Speculation                             0.28    --
  ├── Branch Mispredicts                      0.06    br_mis_pred
  │   ├── Indirect Branch                     0.00    --
  │   ├── Push Branch                         0.00    --
  │   ├── Pop Branch                          0.00    --
  │   └── Other Branch                        0.05    --
  └── Machine Clears                          0.23    --
      ├── Nuke Flush                          0.19    --
      └── Other Flush                         0.04    --

  Frontend Bound                              0.75    --
  ├── Fetch Latency Bound                     0.19    --
  │   ├── L1I TLB or Cache Miss               0.07    --
  │   │   ├── L1I TLB Miss                    0.00    --
  │   │   └── L1I Cache Miss                  0.07    --
  │   ├── OoO Flush                           0.01    --
  │   ├── SP Flush                            0.00    --
  │   ├── Bru Flush                           0.00    --
  │   ├── B5 Flush                            0.00    --
  │   ├── B4 Flush                            0.00    --
  │   ├── B3 Flush                            0.00    --
  │   ├── B2 Flush                            0.00    --
  │   └── BPU Q Stall                         0.10    --
  │       ├── Tgtfifo Stall                   0.00    --
  │       ├── BranchQ Stall                   0.07    --
  │       ├── RS Stall                        0.03    --
  │       └── CXT Stall                       0.00    --
  └── Fetch Bandwidth Bound                   0.56    --

  Retiring                                   30.52    inst_retired

  Backend Bound                              68.45    --
  ├── Core Bound                             18.09    --
  │   ├── FDIV Stall                          0.00    --
  │   ├── DIV Stall                           0.00    --
  │   ├── FSU Stall                           0.22    --
  │   ├── Resource Bound                      8.91    --
  │   │   ├── Rob_stall                       0.00    --
  │   │   ├── Ptag_stall                      0.03    --
  │   │   ├── MapQ_stall                      4.70    --
  │   │   ├── PCBuf_stall                     0.00    --
  │   │   └── DSP_stall                       4.18    --
  │   └── Exe Ports Util                      8.96    --
  │       ├── 0 ports serialize               0.01    --
  │       ├── 0 ports non serialize           3.89    --
  │       ├── 1 ports                         1.14    --
  │       ├── 2 ports                         0.63    --
  │       ├── 3 ports                         0.49    --
  │       ├── 4 ports                         0.46    --
  │       ├── 5 ports                         0.66    --
  │       ├── 6 ports                         1.13    --
  │       ├── 7 ports                         0.48    --
  │       └── 8 ports                         0.07    --
  └── Memory Bound                           50.36    --
      ├── L1 Bound                            1.09    --
      │   ├── DTLB                            0.00    --
      │   ├── Misalign                        0.00    --
      │   ├── Resource Full                   0.00    --
      │   ├── Instruction Type                0.00    --
      │   ├── Forward hazard                  0.00    --
      │   ├── Structure hazard                1.04    --
      │   └── Pipeline                        0.04    --
      ├── L2 Bound                            3.57    --
      │   ├── buffer pending                  0.00    --
      │   ├── snoop pending                   0.13    --
      │   ├── Arb idle                        0.01    --
      │   ├── Pipeline                        0.04    --
      │   ├── rsb full for dmd                0.54    --
      │   └── rsb full for pf                 2.84    --
      ├── L3 Bound                           30.26    --
      ├── Mem Bound                          15.39    --
      │   ├── Latency bound                  15.39    --
      │   └── Bandwidth bound                 0.00    --
      └── Store Bound                         0.06    --
          ├── SCA                             0.06    --
          ├── SCD                             0.00    --
          ├── Head                            0.00    --
          ├── Order                           0.00    --
          └── Other                           0.00    --
────────────────────────────────────────────────────────────────────────────────

────────────────────────────────────────────────────────────────────────────────
  PMU Event                                  Count  
────────────────────────────────────────────────────────────────────────────────
  r0008                              6,312,136,959
  r0010                                     10,489
  r0011                              2,585,586,594
  r001b                              6,370,345,734
  r100d                                         31
  r1010                                         20
  r1013                                        104
  r1016                                          0
  r1f10                                    359,904
  r1f11                                        301
  r1f12                                     74,414
  r1f13                                     16,923
  r1f14                                     15,602
  r1f15                                          0
  r1f16                                     12,720
  r1f17                                          0
  r1f18                                    517,567
  r1f19                                        532
  r1f1a                                    333,230
  r1f1b                                    137,477
  r1f1c                                          0
  r1f1d                                      1,050
  r1f21                                155,463,970
  r1f22                                  4,862,451
  r2004                                          0
  r2005                                        610
  r2006                                    367,791
  r2007                                          0
  r2008                                  5,281,762
  r200a                                          0
  r200b                                    248,948
  r200c                                961,261,958
  r200d                                          0
  r2010                                854,050,586
  r203f                                     35,898
  r2040                                     42,599
  r5090                                      3,831
  r5091                                         83
  r5092                                          0
  r5093                                         55
  r5094                                     16,343
  r5095                                 11,500,817
  r5096                                    454,558
  r50a0                                  2,067,545
  r50a1                                    108,213
  r50a2                                        708
  r50a3                                          0
  r608A                                397,624,274
  r608B                              2,096,208,110
  r7000                                321,646,540
  r7001                              2,471,080,810
  r7002                                          0
  r7003                                          0
  r7004                                  7,976,671
  r7005                              1,815,954,766
  r7006                                  2,112,272
  r7007                              1,776,713,115
  r7008                              1,647,821,485
  r700a                                  1,916,348
  r700b                              1,124,618,821
  r700c                                330,185,742
  r700d                                180,999,099
  r700e                                142,450,586
  r700f                                134,035,271
  r7010                                189,651,051
  r7011                                326,781,972
  r7012                                139,622,041
  r7013                                 19,994,409
  r701e                                    416,024
  r701f                                 97,130,829
  r7020                                  9,664,955
────────────────────────────────────────────────────────────────────────────────

```



#### NEON：

```
devkit tuner top-down -d 30 -i 1 taskset -c 192 ./bench_autoneon2 1000000 200
================================================================================
Version     : DevKit 26.0.RC1
CPU Model   : Kunpeng 950 7592C To Be Filled By O.E.M. CPU @ 2.3GHz
Command     : devkit tuner top-down -d 30 -i 1 taskset -c 192 ./bench_autoneon2 1000000 200 
================================================================================

TOP-DOWN Summary Report-3                      Time:2026/08/05 15:41:11
=======================================================================

Top-down metrics of taskset:
Cycles              2,586,957,397
Instructions        7,473,767,754
IPC                 2.89

────────────────────────────────────────────────────────────────────────────────
  Top-down Metrics                        Bound(%)    Preferred Sampling Event  
────────────────────────────────────────────────────────────────────────────────
  Bad Speculation                             0.03    --
  ├── Branch Mispredicts                      0.01    br_mis_pred
  │   ├── Indirect Branch                     0.00    --
  │   ├── Push Branch                         0.00    --
  │   ├── Pop Branch                          0.00    --
  │   └── Other Branch                        0.01    --
  └── Machine Clears                          0.03    --
      ├── Nuke Flush                          0.02    --
      └── Other Flush                         0.00    --

  Frontend Bound                             17.09    --
  ├── Fetch Latency Bound                    15.12    --
  │   ├── L1I TLB or Cache Miss               0.01    --
  │   │   ├── L1I TLB Miss                    0.00    --
  │   │   └── L1I Cache Miss                  0.01    --
  │   ├── OoO Flush                           0.00    --
  │   ├── SP Flush                            0.00    --
  │   ├── Bru Flush                           0.00    --
  │   ├── B5 Flush                            0.00    --
  │   ├── B4 Flush                            0.00    --
  │   ├── B3 Flush                            0.00    --
  │   ├── B2 Flush                            0.00    --
  │   └── BPU Q Stall                        15.11    --
  │       ├── Tgtfifo Stall                   0.00    --
  │       ├── BranchQ Stall                  15.10    --
  │       ├── RS Stall                        0.00    --
  │       └── CXT Stall                       0.00    --
  └── Fetch Bandwidth Bound                   1.97    --

  Retiring                                   36.11    inst_retired

  Backend Bound                              46.76    --
  ├── Core Bound                             12.35    --
  │   ├── FDIV Stall                          0.00    --
  │   ├── DIV Stall                           0.00    --
  │   ├── FSU Stall                           0.08    --
  │   ├── Resource Bound                      3.57    --
  │   │   ├── Rob_stall                       0.00    --
  │   │   ├── Ptag_stall                      0.67    --
  │   │   ├── MapQ_stall                      0.00    --
  │   │   ├── PCBuf_stall                     0.05    --
  │   │   └── DSP_stall                       2.84    --
  │   └── Exe Ports Util                      8.70    --
  │       ├── 0 ports serialize               0.01    --
  │       ├── 0 ports non serialize           3.36    --
  │       ├── 1 ports                         1.14    --
  │       ├── 2 ports                         0.76    --
  │       ├── 3 ports                         0.49    --
  │       ├── 4 ports                         0.98    --
  │       ├── 5 ports                         1.81    --
  │       ├── 6 ports                         0.16    --
  │       ├── 7 ports                         0.01    --
  │       └── 8 ports                         0.00    --
  └── Memory Bound                           34.41    --
      ├── L1 Bound                            0.57    --
      │   ├── DTLB                            0.00    --
      │   ├── Misalign                        0.00    --
      │   ├── Resource Full                   0.00    --
      │   ├── Instruction Type                0.00    --
      │   ├── Forward hazard                  0.00    --
      │   ├── Structure hazard                0.55    --
      │   └── Pipeline                        0.01    --
      ├── L2 Bound                            1.88    --
      │   ├── buffer pending                  0.00    --
      │   ├── snoop pending                   0.03    --
      │   ├── Arb idle                        0.00    --
      │   ├── Pipeline                        0.02    --
      │   ├── rsb full for dmd                0.51    --
      │   └── rsb full for pf                 1.31    --
      ├── L3 Bound                           27.62    --
      ├── Mem Bound                           4.35    --
      │   ├── Latency bound                   4.35    --
      │   └── Bandwidth bound                 0.00    --
      └── Store Bound                         0.00    --
          ├── SCA                             0.00    --
          ├── SCD                             0.00    --
          ├── Head                            0.00    --
          ├── Order                           0.00    --
          └── Other                           0.00    --
────────────────────────────────────────────────────────────────────────────────

────────────────────────────────────────────────────────────────────────────────
  PMU Event                                  Count  
────────────────────────────────────────────────────────────────────────────────
  r0008                              7,473,767,754
  r0010                                     11,463
  r0011                              2,586,957,397
  r001b                              7,480,473,708
  r100d                                         73
  r1010                                         31
  r1013                                         41
  r1016                                          0
  r1f10                                    340,482
  r1f11                                          0
  r1f12                                     87,571
  r1f13                                      3,714
  r1f14                                     21,678
  r1f15                                          0
  r1f16                                     14,094
  r1f17                                          0
  r1f18                                504,975,990
  r1f19                                        428
  r1f1a                                502,239,468
  r1f1b                                    108,553
  r1f1c                                          0
  r1f1d                                      1,199
  r1f21                              3,537,594,380
  r1f22                                391,155,733
  r2004                                          0
  r2005                                 18,866,072
  r2006                                    359,804
  r2007                                          0
  r2008                                249,051,541
  r200a                                          0
  r200b                                    168,993
  r200c                                          0
  r200d                                          0
  r2010                              1,055,554,827
  r203f                                     33,184
  r2040                                     40,209
  r5090                                      3,328
  r5091                                        138
  r5092                                      8,987
  r5093                                          0
  r5094                                     12,484
  r5095                                  4,599,532
  r5096                                    120,845
  r50a0                                      5,118
  r50a1                                         83
  r50a2                                        416
  r50a3                                     71,696
  r608A                                973,047,971
  r608B                              2,517,576,207
  r7000                                195,586,065
  r7001                              2,563,937,296
  r7002                                          0
  r7003                                          0
  r7004                                  4,431,964
  r7005                              1,886,786,332
  r7006                                     33,597
  r7007                              1,855,589,266
  r7008                              1,752,643,987
  r700a                                  1,685,004
  r700b                                986,667,399
  r700c                                334,076,988
  r700d                                223,351,982
  r700e                                143,239,307
  r700f                                289,024,411
  r7010                                531,166,740
  r7011                                 46,910,898
  r7012                                  1,886,809
  r7013                                     17,736
  r701e                                    225,845
  r701f                                 59,414,009
  r7020                                  6,278,027
────────────────────────────────────────────────────────────────────────────────
```



## SVE 性能问题：

1. sve的谓词寄存器+whilelo的开销，本身比neon的标量比较要大

2. SVE版本的0x710b矢量寄存器冲突严重







