# GPU Watch

Мой небольшой логгер для диагностики вылетов игр и VR.

## Что уже есть

Есть скрипт, который снимает показатели GPU и пишет их в CSV. Интерфейс и пакет установки пока не делал.

## Запуск

[Скачать GPU Watch для Linux x86-64](https://github.com/dima1234567890-h/ds-gpu-watch-public/releases/tag/linux-preview). Нужен драйвер NVIDIA с `nvidia-smi`. Результаты появятся в папке `gpu_diagnostics` рядом с программой.

```bash
chmod +x gpu-watch
./gpu-watch --duration 60
```
