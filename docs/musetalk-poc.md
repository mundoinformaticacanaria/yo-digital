# PoC local de MuseTalk 1.5

Última actualización: 2026-12-08

## Objetivo

Validar si MuseTalk 1.5 puede proporcionar lip-sync fotorrealista para Yo-digital con **coste recurrente 0 €**, ejecutando la inferencia en hardware local y sin integrar todavía el motor en producción.

Esta PoC pertenece a la issue #7. El material biométrico utilizado para probarla permanece fuera de GitHub.

## Línea base oficial

La PoC parte de la implementación oficial `TMElyralab/MuseTalk` y no de forks de terceros.

Baseline recomendado por el proyecto oficial:

- MuseTalk 1.5.
- Python 3.10.
- CUDA 11.7 como recomendación de entorno; los wheels oficiales documentados de PyTorch utilizan CUDA 11.8.
- PyTorch 2.0.1, torchvision 0.15.2 y torchaudio 2.0.2.
- FFmpeg disponible en el sistema.
- Dependencias fijadas por `requirements.txt` y paquetes MMLab indicados en el README oficial.
- Inferencia normal y realtime soportadas por `inference.sh`.
- Realtime configurado a 25 fps; el proyecto recomienda material de entrada a 25 fps.

MuseTalk declara 30 fps o más en una NVIDIA Tesla V100. Esa referencia **no debe extrapolarse** a nuestro equipo.

El propio proyecto oficial indica como hardware mínimo que ha probado para su demo una RTX 3050 Ti Laptop de 4 GB; en fp16, un vídeo de 8 segundos tarda aproximadamente 5 minutos en ese escenario. Nuestro hardware objetivo —GTX 1060 de 3 GB— tiene menos VRAM y es anterior, por lo que la viabilidad debe demostrarse empíricamente y no asumirse.

## Hardware objetivo

- Windows 11.
- WSL2 / Debian.
- NVIDIA GeForce GTX 1060 3 GB.
- 8 GB RAM.

## Restricciones de privacidad

No se almacenarán en este repositorio:

- fotografía o vídeo fuente del propietario;
- clips de audio privados;
- embeddings o cachés derivados de identidad;
- frames intermedios;
- vídeos generados por la PoC.

Se recomienda un workspace separado, por ejemplo:

```text
~/yo-digital-labs/MuseTalk/
~/yo-digital-private/avatar/
~/yo-digital-private/audio/
~/yo-digital-private/results/
```

El repositorio `yo-digital` solo contiene documentación, scripts de diagnóstico no biométricos y resultados numéricos resumidos.

## Fase 0 — Diagnóstico del equipo

Ejecutar desde WSL2/Debian:

```bash
nvidia-smi
python3 --version
free -h
df -h .
ffmpeg -version
```

También puede utilizarse:

```bash
bash scripts/musetalk-poc/system-report.sh
```

Registrar:

- modelo y driver NVIDIA;
- VRAM total/libre;
- RAM disponible;
- versión de Python;
- disponibilidad de FFmpeg;
- versión de PyTorch/CUDA si ya existe en el entorno.

## Fase 1 — Entorno aislado

No reutilizar el entorno de OpenVoice. MuseTalk debe vivir en un entorno independiente para evitar conflictos de Python, PyTorch o dependencias multimedia.

Ejemplo siguiendo la guía oficial:

```bash
mkdir -p ~/yo-digital-labs
cd ~/yo-digital-labs
git clone https://github.com/TMElyralab/MuseTalk.git
cd MuseTalk
git rev-parse HEAD

conda create -n musetalk-yo-digital python==3.10 -y
conda activate musetalk-yo-digital

pip install torch==2.0.1 torchvision==0.15.2 torchaudio==2.0.2 \
  --index-url https://download.pytorch.org/whl/cu118
pip install -r requirements.txt
pip install --no-cache-dir -U openmim
mim install mmengine
mim install "mmcv==2.0.1"
mim install "mmdet==3.1.0"
mim install "mmpose==1.1.0"
```

Después descargar los modelos con el script oficial:

```bash
sh ./download_weights.sh
```

Antes de seguir, guardar en este documento o en el comentario de la issue #7 el SHA obtenido con `git rev-parse HEAD`. Esa será la versión exacta ensayada.

## Fase 2 — Verificación CUDA

Con el entorno activado:

```bash
python - <<'PY'
import torch
print("torch:", torch.__version__)
print("cuda_runtime:", torch.version.cuda)
print("cuda_available:", torch.cuda.is_available())
if torch.cuda.is_available():
    print("device:", torch.cuda.get_device_name(0))
    print("vram_total_mb:", round(torch.cuda.get_device_properties(0).total_memory / 1024**2, 1))
PY
```

Criterio para continuar por GPU: `cuda_available: True` y detección de la GTX 1060.

Si CUDA falla, registrar el error exacto antes de probar cualquier cambio de versiones.

## Fase 3 — Material privado de prueba

Preparar fuera del repositorio:

- un retrato o vídeo limpio del propietario;
- un WAV corto con la voz disponible en ese momento;
- preferiblemente un vídeo de entrada a 25 fps si se usa vídeo.

Ejemplo de rutas:

```text
~/yo-digital-private/avatar/avatar-source.mp4
~/yo-digital-private/audio/response.wav
```

Para la comparación, utilizar siempre el mismo material durante las primeras pruebas.

## Fase 4 — Inferencia normal

Empezar por inferencia normal. No intentar realtime hasta demostrar que el modelo cabe en memoria y produce una salida válida.

MuseTalk permite configurar `video_path` y `audio_path` en el YAML de inferencia. Crear una copia privada de la configuración dentro del checkout local de MuseTalk o en otro directorio no sincronizado con `yo-digital`.

La ejecución oficial de referencia para MuseTalk 1.5 en Linux es:

```bash
sh inference.sh v1.5 normal
```

Si se usa una configuración privada distinta de `configs/inference/test.yaml`, ejecutar directamente el módulo conservando los parámetros oficiales de v1.5:

```bash
python -m scripts.inference \
  --inference_config /ruta/privada/yo-digital.yaml \
  --result_dir ~/yo-digital-private/results/normal \
  --unet_model_path models/musetalkV15/unet.pth \
  --unet_config models/musetalkV15/musetalk.json \
  --version v15
```

No añadir flags de fp16 a este comando salvo que la versión exacta probada los soporte explícitamente. El README oficial documenta `--use_float16` para la demo Gradio, no como argumento universal de `scripts.inference`.

## Fase 5 — Realtime

Solo si la Fase 4 funciona sin OOM ni fallos de compatibilidad.

El flujo oficial realtime prepara un avatar una vez y permite reutilizarlo con varios audios:

1. configurar el avatar en `configs/inference/realtime.yaml`;
2. usar `preparation: True` la primera vez;
3. ejecutar realtime;
4. cambiar a `preparation: False` para reutilizar el avatar con nuevos clips;
5. medir generación sin escritura de imágenes con `--skip_save_images` cuando interese aislar el rendimiento de inferencia.

Comando oficial de referencia:

```bash
sh inference.sh v1.5 realtime
```

El script oficial fija `--fps 25` para este modo.

Para medir generación sin guardar frames:

```bash
python -m scripts.realtime_inference \
  --inference_config configs/inference/realtime.yaml \
  --skip_save_images
```

Al usar este comando directamente deben conservarse también los parámetros de modelo/versionado que exija el script de la versión ensayada.

## Métricas

Registrar una fila por prueba:

| Modo | Duración audio | Preparación avatar | Tiempo inferencia | FPS efectivos | Pico VRAM | Pico RAM | Resultado |
|---|---:|---:|---:|---:|---:|---:|---|
| normal local | — | — | no ejecutada | — | 3.072 MiB totales | 8 GB totales | bloqueada antes de inferencia: la UNet oficial se carga en CUDA en FP32 y sus pesos calculados ocupan ~3.242 MiB |
| ZeroGPU (imagen + audio ~4 s) | ~4,02 s | servicio remoto | completada | 25 fps / 100 frames | remoto | remoto | MP4 válido, pero salida prácticamente estática y sin lip-sync útil |

Además de las métricas numéricas, evaluar:

- sincronización labial;
- estabilidad de la identidad;
- parpadeo/jitter alrededor de boca y cara;
- naturalidad general;
- continuidad entre segmentos;
- latencia percibida respecto al audio.

## Clasificación de resultado

### Viable

El hardware puede producir el vídeo con calidad aceptable y latencia próxima al tiempo real o compatible con la experiencia prevista.

### Viable con limitaciones

La calidad es suficiente, pero la generación es claramente más lenta que el audio o exige pre-generación/buffering. Puede seguir siendo útil para una fase visual previa o para un servidor con GPU distinta en el futuro.

### No viable en hardware local

OOM, incompatibilidad no razonable, rendimiento demasiado bajo o calidad insuficiente incluso después de ajustar parámetros soportados oficialmente.

Una clasificación `no viable en hardware local` no descarta MuseTalk como motor futuro; separa la validez del software de la capacidad de la GTX 1060 3 GB.

## Encaje con Yo-digital

La aplicación ya expone un contrato de avatar independiente del proveedor:

```text
AvatarController
  ├─ idle
  ├─ listening
  ├─ thinking
  └─ speaking
        ↓
     renderer
```

Una futura integración podría añadir un `MuseTalkAvatarRenderer` o, si la inferencia se ejecuta fuera del navegador, un adaptador cliente que hable con un servicio de avatar. `ConsultationController` y el dominio no deben importar MuseTalk.

### Audio reutilizable: resuelto en la arquitectura actual

Desde la integración del TTS HTTP, la voz principal ya devuelve el audio como dato reutilizable. `HttpAudioSpeechSynthesizer` crea un `Blob` y un `Object URL` y los expone en los callbacks mediante `audio: { blob, url }`.

`src/main.js` ya propaga esa referencia al `AvatarController`: primero en `thinking` cuando el audio está listo y después en `speaking` cuando comienza la reproducción. Por tanto, un futuro renderer de lip-sync no necesita capturar Web Speech API ni modificar el dominio para obtener el audio.

El patrón vigente es:

```text
Texto → TTS HTTP → Blob/Object URL
                   ├→ reproducción de voz
                   └→ AvatarController(context.audio) → renderer de avatar
```

Si el motor de lip-sync no puede ejecutarse en navegador, un adaptador de infraestructura podrá enviar ese audio a un proceso local o servicio específico y devolver vídeo/frames al renderer, manteniendo `ConsultationController` y el dominio independientes del proveedor.

## Resultado de la PoC · 2026-12-08

Versión oficial revisada: `0a89dec45a0192b824e3cf4daf96c239440c5ed8`.

Comprobaciones realizadas en el equipo objetivo:

- CUDA funcional en WSL mediante operación tensorial real.
- PyTorch `2.0.1+cu118`.
- GPU: GeForce GTX 1060 con 3.072 MiB de VRAM dedicada.
- La configuración oficial de MuseTalk 1.5 describe 849.947.844 parámetros para la UNet.
- Eso equivale a aproximadamente 3.242 MiB solo en pesos FP32, antes de otros modelos, buffers y activaciones.
- En el código oficial revisado, la UNet se mueve a CUDA antes de aplicar la reducción de precisión, tanto en el flujo normal como en realtime.

Por ello no se fuerza una inferencia local destinada previsiblemente a OOM: el bloqueo queda identificado antes de procesar material biométrico.

También se probó una vía gratuita remota con el Space `henrybit/musetalk-1-5` sobre Hugging Face ZeroGPU:

- un audio largo fue rechazado por exceder el tiempo máximo de GPU solicitado;
- con un clip de ~4 s la ejecución completó y produjo un MP4 válido de ~4,02 s, 25 fps y 100 frames;
- con imagen estática no se obtuvo lip-sync visualmente útil;
- la cuota diaria de ZeroGPU impide considerarlo una base estable del producto.

### Dictamen

**MuseTalk 1.5: no viable tal cual para el hardware local objetivo.**

Este dictamen no demuestra que una variante modificada con carga optimizada, cuantización o una GPU distinta no pudiera funcionar. Esas líneas quedan fuera de esta PoC porque el objetivo era validar la versión oficial con coste recurrente 0 € en el equipo disponible.

La vía ZeroGPU tampoco se adopta: sirve para experimentación puntual, pero sus límites de cuota/tiempo y el resultado visual obtenido no cumplen el objetivo de una experiencia estable.

## Estado

- Preparación técnica/documental: completada.
- Versión exacta y bloqueo local: documentados.
- Clasificación: **no viable tal cual en GTX 1060 3 GB**.
- Encaje con el audio actual y `AvatarController`: documentado.
- Siguiente línea recomendada: evaluar un motor de lip-sync más ligero, manteniendo coste recurrente 0 € y el contrato de avatar existente.
