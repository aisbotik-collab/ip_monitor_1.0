# IP Monitor

Мониторинг нескольких IP-адресов в Windows 10: RTT, потери пакетов, P95, P99, джиттер, графики в реальном времени, CSV-логирование.

## Скачать установщик

1. Открой вкладку **Actions** в репозитории.
2. Выбери последний успешный запуск «Build Windows Installer».
3. Внизу страницы в разделе **Artifacts** скачай `IPMonitor_Installer`.
4. Распакуй архив → запусти `IPMonitor_Setup_1.0.0.exe`.

Либо (если есть теги) — установщик лежит в разделе **Releases**.

## Запуск из исходников

```bash
pip install matplotlib
python ip_monitor.py