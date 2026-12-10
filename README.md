# Práctica de Realidad Aumentada — Carta de Yu-Gi-Oh! con Vuforia

**Alumno:** Luis Ángel Zárate Piña  
**Materia:** VAR 27-1  
**Tipo de entrega:** Práctica individual de Realidad Aumentada (AR)
**Grupo:** 7CV1
**Profesor:** Cruz Carlin Efren

---

## Descripción del Proyecto
Aplicación introductoria de Realidad Aumentada desarrollada en **Unity 6** con **Vuforia Engine 11.4**. El sistema detecta una carta de **Yu-Gi-Oh!** como marcador de imagen (`Image Target`) en tiempo real y superpone una **esfera 3D** anclada directamente sobre la carta al enfocarla con la cámara.

---

## Componentes Principales
* **ARCamera:** Cámara de Vuforia Engine configurada para rastreo en vivo por webcam/dispositivo móvil.
* **ImageTarget_YuGiOh:** Marcador configurado en modo `From Image` con la imagen de referencia almacenada en `Assets/Images/`.
* **Objeto 3D (`Sphere`):** Esfera tridimensional anidada como objeto hijo del marcador, escalada proporcionalmente al tamaño físico de la carta.

---

## Tecnologías Utilizadas
* **Motor:** Unity 6 LTS (`6000.0.83f1`) — Universal Render Pipeline (URP)
* **SDK de AR:** Vuforia Engine 11.4

---

## Cómo abrir y probar
1. Clonar este repositorio y abrir la carpeta raíz desde **Unity Hub** con **Unity 6 (`6000.0.83f1 LTS`)**.
2. Abrir la escena principal en `Assets/Scenes/`.
3. Verificar que la cámara web esté seleccionada en **ARCamera → Open Vuforia Engine Configuration → Play Mode**.
4. Presionar **Play** y mostrar la imagen de la carta de Yu-Gi-Oh! (`Assets/Images/`) frente a la cámara para visualizar la esfera 3D sobre el marcador.

Nota: El paquete com.ptc.vuforia.engine-11.4.4.tgz (131.89 MB) se excluyó por el límite de 100 MB de GitHub; se encuentra disponible en la sección Releases de este repositorio para colocarlo en Packages/.