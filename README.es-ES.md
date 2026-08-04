

# ArchX Sovereign v3.0 — Runtime de Rendimiento Fluido
### Inteligencia Adaptativa. Ergonomía Soberana.

[![Crates.io](https://img.shields.io/crates/v/archx.svg)](https://crates.io/crates/archx)
[![Documentation](https://docs.rs/archx/badge.svg)](https://docs.rs/archx)
![v3.0 Sovereign](https://img.shields.io/badge/release-v3.0--sovereign--fluent-blue)
![Performance](https://img.shields.io/badge/speed-simd--gpu--hybrid-orange)

**ArchX v3.0** es una biblioteca de runtime adaptativa de alto rendimiento diseñada para la programación de sistemas en Rust. Introduce la **API Fluido Soberana**, una interfaz unificada y encadenable para cómputo en CPU, GPU y Híbrido.

---

## 🚀 Inicio Rápido

Agrega `ArchX` a tu `Cargo.toml`:
```toml
[dependencies]
archx = "3.0"
```

### Suma Básica de Vectores
```rust
use archx::{ArchX, Policy};

fn main() -> archx::ArchXResult<()> {
    let a = vec![1.0; 1000];
    let b = vec![2.0; 1000];
    let mut out = vec![0.0; 1000];

    ArchX::compute()
        .with_policy(Policy::Balanced)
        .add(&a, &b, &mut out)?;
        
    Ok(())
}
```

---

## 🛠️ API Central y Modos de Ejecución

ArchX admite múltiples modos de ejecución a través de un único punto de entrada:

1. **CPU/SIMD**: Ejecución paralela utilizando hilos del host e instrucciones SIMD (AVX2, AVX-512).
2. **GPU (Adaptativo)**: Delega el cómputo pesado a backends de GPU (Vulkan/CUDA).
3. **Híbrido**: Planificación cooperativa que distribuye la carga de trabajo entre CPU y GPU.
4. **Async**: Ejecución en segundo plano sin bloqueo.

### Configuración de GPU
```rust
use archx::{archx, GpuPolicy};

archx()
    .with_gpu(GpuPolicy::ForceGpu) // Force GPU execution
    .sum(&data)?;
```

---

## 📊 Ejecución Híbrida y Profiling

ArchX divide inteligentemente las cargas de trabajo basándose en el estado del hardware y el tamaño de la carga.

### Recopilación de Métricas
```rust
use archx::{archx, Policy};

let metrics = archx()
    .profile(true)
    .with_policy(Policy::Performance)
    .run(|| {
        // Your complex task
    });

// Use the built-in profiler visualization
archx::get_profiler().print_summary();
```

---

## 🧮 Operaciones Matemáticas

La API Fluido proporciona primitivas matemáticas de alto nivel:

| Método | Operación | Descripción |
|--------|-----------|-------------|
| `add` | `out = a + b` | Suma vectorizada elemento a elemento |
| `sub` | `out = a - b` | Resta vectorizada elemento a elemento |
| `mul` | `out = a * b` | Multiplicación vectorizada elemento a elemento |
| `dot` | `sum(a * b)` | Producto escalar |
| `sum` | `sum(a)` | Suma por reducción paralela |

### Modos de Seguridad
```rust
use archx::{archx, MathMode};

archx()
    .with_mode(MathMode::Safe) // Enable overflow checking
    .mul(&a, &b, &mut out)?;
```

---

## ⚡ Uso Avanzado

### Operaciones Asíncronas
Evita bloquear el hilo principal para conjuntos de datos masivos:
```rust
use archx::{add_async, WorkloadHints};

#[tokio::main]
async fn main() {
    let hints = WorkloadHints { prefer_gpu: true, ..Default::default() };
    let result = add_async(vec![1.0; 10_000], vec![2.0; 10_000], hints).await;
}
```

---

## ⚠️ Manejo de Errores

Todas las operaciones de ArchX devuelven `ArchXResult<T>`. Maneja los errores de manera adecuada:

```rust
use archx::ArchXError;

match archx().add(&a, &b, &mut out) {
    Ok(_) => println!("Success!"),
    Err(e) => match e {
        ArchXError::InvalidInput(msg) => eprintln!("Input error: {}", msg),
        ArchXError::GpuError(msg) => eprintln!("GPU failure: {}", msg),
        ArchXError::ArithmeticOverflow => eprintln!("Result too large!"),
        _ => eprintln!("ArchX Error: {:?}", e),
    }
}
```

---

## 🧪 Verificación
Ejecuta la demostración principal:
```bash
cargo run --example v3_sovereign_gpu_demo
```

Diseñado con ❤️ por **AkramStation**.
MIT / Apache-2.0 © 2026 AkramStation
