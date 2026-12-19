# Detector de manos con MediaPipe

Detección de manos en tiempo real con la webcam, usando MediaPipe y OpenCV. El programa dibuja los landmarks de cada mano sobre el video.

## Tecnologías

- Python 3.11
- MediaPipe
- OpenCV
- Docker

## Ejecución

```bash
cd Manos
pip install -r requirements.txt
python Detector_de_Movimiento_Manos.py
```

Presiona `Esc` para cerrar la ventana. Si tu cámara no es la número 1, cambia `cv2.VideoCapture(1)` por `cv2.VideoCapture(0)` en el script.

## Docker

```bash
cd Manos
docker build -t detector-manos .
```

El contenedor necesita acceso a la cámara y a una pantalla para mostrar la ventana, así que es más sencillo correrlo de forma local.
