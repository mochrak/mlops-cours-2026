# Benchmark de latence — german-credit, modèle v12

1000 appels par backend, après 10 appels de chauffe · x86_64 · Python 3.12.16

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 3.812 | 5.094 | 6.064 |
| onnx_python | 0.081 | 0.153 | 0.197 |
| onnx_batch_100 | 0.303 | 0.367 | 0.499 |

Accélération ONNX vs scikit-learn (P50, 1 ligne) : x46.8
