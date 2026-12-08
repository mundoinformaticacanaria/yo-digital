# Evaluación de lip-sync ligero — issue #22

Última actualización: 2026-12-08

## Objetivo

Seleccionar una alternativa a MuseTalk 1.5 que mantenga coste recurrente 0 €, pueda probarse con el hardware disponible (GTX 1060 3 GB / 8 GB RAM) o mediante ejecución local/browser sin cuota cloud obligatoria, y conserve el desacoplamiento actual de `AvatarController`.

Esta evaluación corresponde a la primera fase de la issue #22. No incorpora todavía ningún motor al runtime de Yo-digital ni introduce material biométrico en GitHub.

## Restricciones

- Coste recurrente 0 € como prioridad.
- Sin dependencia obligatoria de una cuota cloud diaria.
- Licencia compatible con el uso previsto.
- Imagen, vídeo, audio y derivados biométricos permanecen fuera del repositorio.
- El motor visual debe seguir siendo intercambiable detrás del contrato de avatar.
- Hardware objetivo: Windows 11 / WSL2, NVIDIA GTX 1060 3 GB y 8 GB RAM.
- La voz remota actual ya entrega audio reutilizable mediante `context.audio`.

## Candidatos revisados

### 1. Ampixa/talkinghead — candidato priorizado

Repositorio: https://github.com/Ampixa/talkinghead

Estado observado el 2026-12-08:

- proyecto activo y con instalación reproducible documentada;
- licencia Apache-2.0 para código y distribución publicada, con `NOTICE` para atribuciones upstream;
- entrada: una fotografía frontal + un clip de audio;
- salida: vídeo talking-head con lip-sync;
- conjunto de modelos reducido: ~168 MB para la ruta NVIDIA/TensorRT y ~173 MB en la ruta Core ML publicada;
- la documentación aporta una medición histórica de ~1,16 GiB de pico de memoria GPU para una versión del renderer ligero;
- existen rutas TensorRT, PyTorch, ONNX Runtime, DirectML, CPU y una demo WebGPU en navegador;
- la documentación de ONNX Runtime indica presencia de kernels `sm_61` en la wheel CUDA ensayada, pero una GTX Pascal física sigue explícitamente sin validar por el proyecto;
- el navegador ejecuta los modelos localmente con ONNX Runtime Web + WebGPU y declara que los archivos no se suben.

Riesgo principal:

- el README actual declara ejemplos/soporte de voz en inglés y nepalí. No existe validación oficial encontrada para español. La compatibilidad real con nuestro audio español debe demostrarse empíricamente antes de cualquier integración.

Conclusión:

**Primera opción para prueba real.** Es el único candidato revisado que combina licencia permisiva, tamaño reducido, ejecución local/browser sin cuota y una huella publicada claramente inferior a los 3 GB de VRAM del equipo.

### 2. OpenTalker/SadTalker — fallback CPU, no primera opción

Repositorio: https://github.com/OpenTalker/SadTalker

- Apache-2.0; el proyecto retiró la antigua restricción no comercial.
- Entrada directa de retrato + audio.
- El CLI oficial soporta `--cpu` y selecciona CPU si CUDA no está disponible.
- La documentación oficial no fija un mínimo general de VRAM NVIDIA.
- Mediciones prácticas externas recientes sitúan el modo 256 px sin enhancer alrededor de 3,2–3,4 GB de pico GPU; por tanto la GTX 1060 de 3 GB queda por debajo o demasiado cerca del límite.
- CPU es técnicamente posible con 8 GB RAM, pero las mediciones publicadas muestran tiempos del orden de decenas de minutos para clips de ~10 s en CPU modesta.

Conclusión:

**Mantener como fallback CPU**, no como candidato principal. GPU local demasiado ajustada y CPU previsiblemente incompatible con una experiencia interactiva.

### 3. ByteDance/LatentSync 1.5 — descartado para este hardware

Repositorio: https://github.com/bytedance/LatentSync

- Código bajo Apache-2.0.
- Proyecto mantenido y especializado en lip-sync de vídeo.
- La documentación oficial fija un mínimo de **8 GB de VRAM** para inferencia con LatentSync 1.5 y 18 GB para 1.6.
- Existen además consultas abiertas en el repositorio sobre la licencia exacta de determinados checkpoints publicados, por lo que código y pesos no deben tratarse automáticamente como una única concesión de licencia.

Conclusión:

**Descartado para GTX 1060 3 GB** antes de instalación o prueba real.

## Alternativas descartadas durante el cribado

### Wav2Lip open source

No se prioriza aunque su arquitectura sea relativamente ligera. El repositorio oficial limita los modelos open source a uso personal/investigación/no comercial debido al dataset LRS2. No cumple el criterio de licencia para una posible evolución del producto.

### EchoMimicV2 / modelos de difusión recientes

No se priorizan. La documentación oficial de EchoMimicV2 cita como GPUs probadas A100 80 GB, RTX 4090D 24 GB y V100 16 GB. Esta familia no resuelve el objetivo de reducir de forma material el requisito frente a MuseTalk para la GTX 1060 3 GB.

## Decisión de la primera fase

Orden de prueba:

1. **Ampixa/talkinghead en navegador/WebGPU**, con un retrato y un audio español corto privados. Objetivo: validar compatibilidad lingüística, lip-sync, identidad y artefactos sin instalar nada y sin subir biometría.
2. Si la calidad es aceptable, ejecutar `device_report()` y una inferencia local aislada para medir backend elegido, tiempo por frame, RAM/VRAM y tiempo total en el hardware objetivo.
3. Si Ampixa falla por idioma, calidad o compatibilidad, probar SadTalker a 256 px sin enhancer; primero GPU si es seguro, y CPU solo para demostrar funcionalidad, no como solución interactiva.
4. LatentSync no se instala en este equipo.

## Contrato de integración con Yo-digital

La arquitectura actual no necesita conocer el motor concreto.

El TTS HTTP produce este contexto:

```js
{
  source: "http-tts",
  audio: {
    blob,
    url
  },
  spokenText
}
```

`src/main.js` lo propaga al avatar:

```js
onAudioReady: (context) => avatar.thinking({
  reason: "tts-audio-ready",
  audio: context?.audio,
})

onStart: (context) => avatar.speaking({
  source: "tts",
  audio: context?.audio,
})
```

El contrato de `AvatarController` sigue siendo:

```js
renderer.render({
  state,
  previousState,
  context
})
```

Un futuro renderer local —por ejemplo `TalkingHeadAvatarRenderer`— debe depender únicamente de ese contrato:

- `idle`, `listening`, `thinking`: representación visual sin conocimiento del TTS;
- `speaking`: consumir `context.audio.blob` o una copia controlada de `context.audio.url`;
- no importar el motor de lip-sync desde `ConsultationController` ni desde dominio;
- no introducir credenciales ni datos biométricos en el cliente;
- si se usa ejecución local fuera del navegador, el adaptador concreto debe quedar en infraestructura/UI y no contaminar los casos de uso.

### Hallazgo de integración para una fase posterior

`HttpAudioSpeechSynthesizer` emite `onAudioReady` y comienza la reproducción inmediatamente después. Además revoca su Object URL al finalizar el audio.

Esto es suficiente para un renderer capaz de trabajar en tiempo real, pero un motor que necesite pre-generar vídeo completo puede requerir buffering u orquestación adicional antes de iniciar la reproducción. Esa modificación **no forma parte de #22** y no debe implementarse hasta que una prueba real demuestre que el motor seleccionado la necesita.

Para evitar depender de la vida útil del Object URL, un renderer asíncrono debe preferir el `Blob` recibido en `context.audio.blob` y crear/revocar su propio recurso si lo necesita.

## Plan de prueba real

Material privado, fuera de GitHub:

- retrato frontal con boca cerrada;
- audio español de ~4 s generado por la voz actual;
- misma pareja de imagen/audio en todas las comparaciones.

Primera prueba de Ampixa:

1. usar la demo browser/WebGPU del proyecto;
2. confirmar que no requiere subida de los archivos;
3. generar el clip español;
4. evaluar sincronización labial, naturalidad, estabilidad facial e identidad;
5. si supera la validación visual, pasar a instalación local aislada;
6. ejecutar `device_report(renderer="auto")`;
7. registrar backend, ms/frame, tiempo total y memoria observada;
8. comprobar específicamente si la ruta Pascal/GTX 1060 funciona o cae a CPU/otra ruta.

No se publicarán los archivos ni derivados; solo métricas y conclusiones.

## Estado

- Cribado técnico: completado.
- Candidato priorizado: **Ampixa/talkinghead**.
- Prueba real privada: pendiente.
- Integración de runtime: fuera de alcance hasta validar la PoC.
