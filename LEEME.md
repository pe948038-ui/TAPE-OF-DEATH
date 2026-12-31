# TAPE OF DEATH
Requisitos: Windows 11, Visual Studio 2022 (C++ de escritorio), CMake 3.22+, Git.

    cmake -B build -G "Visual Studio 17 2022" -A x64
    cmake --build build --config Release

Copiá `build/TapeOfDeath_artefacts/Release/VST3/TAPE OF DEATH.vst3` a `C:\Program Files\Common Files\VST3`.

## Verificación en Cubase 15 Pro
- [ ] El plugin carga en un inserto estéreo
- [ ] Play/Stop del DAW mueve y frena carretes y contador
- [ ] PLAY/STOP del panel (solo si el host permite control de transporte)
- [ ] Bypass sin saltos de tiempo (latencia compensada)
- [ ] Automatización, guardado del proyecto, presets, A/B, Undo/Redo
- [ ] Redimensionado y CPU con buffers de 64 a 1024
