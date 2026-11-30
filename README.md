# Reproductor MP3 por streaming sobre sockets UDP

Cliente y servidor de streaming de audio MP3 mediante sockets UDP, transferencia confiable Go-Back-N y comunicación por tubería (`os.pipe()`) entre dos hilos en el cliente.

## Requisitos

- Windows y Python 3.10 o posterior.
- Las dependencias declaradas en `requirements.txt` (`miniaudio` y `requests`).
- La reproducción en tiempo real usa `miniaudio` para decodificar fragmentos MP3 directamente desde la tubería y controlar reproducción, pausa, detención y volumen.
- Archivos MP3 propios en la carpeta `Reproductor/Archivos/catalogo_servidor`.

## Arquitectura de streaming

- **Protocolo (`Reproductor/Archivos/protocolo.py`):**
  - Datagramas UDP con cabecera binaria (`!BIIH`), verificación CRC32, `PAYLOAD_SIZE = 1024` bytes, `WINDOW_SIZE = 5` y `TIMEOUT = 0.25` s.
  - Lectura de etiquetas ID3 y cálculo automático del `bitrate_kbps` desde la primera cabecera MPEG del MP3.
  - Cálculo del colchón de pre-buffering (2 segundos por defecto): `((bitrate_kbps * 1000) / 8) * segundos_colchon`.
- **Servidor (`Reproductor/Archivos/servidor.py`):**
  - Lee los bloques MP3 bajo demanda con `f.seek()` conforme avanza la ventana Go-Back-N (sin cargar toda la canción en RAM).
  - Maneja desconexiones abruptas (`ConnectionResetError`) e interrumpe envíos previos si el cliente solicita una nueva pista.
- **Cliente (`Reproductor/Archivos/cliente.py` y `Reproductor/Archivos/interfaz.py`):**
  - **Hilo 1 (Productor):** recibe datagramas `PKT_DATA` en orden con Go-Back-N, envía `PKT_ACK` y escribe los fragmentos en el extremo de escritura `w_fd` de `os.pipe()`.
  - **Hilo 2 (Consumidor):** lee desde `r_fd` mediante `FuenteTuberiaMP3`, acumula el colchón inicial de 2 segundos para absorber pérdidas/retransmisiones y reproduce el audio en tiempo real con `miniaudio`.

## Preparar el entorno

Desde la carpeta principal del proyecto, crea el entorno virtual e instala las dependencias:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

En instalaciones donde el entorno virtual use la carpeta `bin` en lugar de `Scripts`, usa:

```powershell
.\.venv\bin\python.exe -m pip install -r requirements.txt
```

En VS Code, selecciona como intérprete el Python dentro de `.venv` (`Scripts\python.exe` o `bin\python.exe`, según corresponda).

## Agregar música

Coloca archivos `.mp3` en `Reproductor/Archivos/catalogo_servidor`. El servidor lee sus etiquetas ID3 y bitrate para mostrar título, artista y calcular el colchón de streaming. Las carpetas del catálogo y las descargas están excluidas de Git.

La descarga opcional desde Jamendo requiere un identificador de API. En PowerShell, configúralo antes de iniciar el servidor:

```powershell
$env:JAMENDO_CLIENT_ID = "tu_client_id"
```

Sin esta variable, el servidor usa los archivos locales.

## Ejecutar en una computadora

Abre dos terminales en la carpeta principal del proyecto.

Terminal 1 (Servidor):

```powershell
.\.venv\bin\python.exe .\Reproductor\Archivos\servidor.py
```

Terminal 2 (Cliente con interfaz gráfica):

```powershell
.\.venv\bin\python.exe .\Reproductor\Archivos\cliente.py
```

Si tu entorno usa `Scripts` en lugar de `bin`, reemplaza `bin\python.exe` por `Scripts\python.exe`. La interfaz organiza la biblioteca por género (ID3 o etiquetas de Jamendo), permite filtrar por título/artista y reproduce las pistas en streaming en tiempo real con controles de pista anterior/siguiente, pausa, detención, volumen y reproducción continua.

## Ejecutar en dos computadoras

El valor inicial `127.0.0.1` solo permite conexiones desde la misma computadora. Para conectarse por la red local, cambia `SERVER_IP` en `servidor.py` por `0.0.0.0` y `SERVER_ADDR` en `cliente.py` por la dirección IP local del servidor. Permite el tráfico UDP por el puerto `9999` en el firewall del servidor.
