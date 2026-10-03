# 7. OpenPLC — Validación con hardware

Se validó el programa de OpenPLC sobre el prototipo descrito en [Montaje físico](Montaje-Fisico): ESP32 WROOM, DIP switch como sensores y cinco LED como lámparas. Convención: switch ON = 1 = nivel de 3,3 V en el GPIO.

## 7.1 Evidencia fotográfica de los estados

![Nivel bajo](https://raw.githubusercontent.com/santiagoguti17/ejercicio_TanqueQuimico/main/docs/img/montaje/estado_nivel_bajo.jpg)
*Figura 20. Nivel bajo (B3 B2 B1 = 001): se enciende únicamente el LED de H2.*

![Nivel correcto](https://raw.githubusercontent.com/santiagoguti17/ejercicio_TanqueQuimico/main/docs/img/montaje/estado_nivel_correcto.jpg)
*Figura 21. Nivel correcto (B3 B2 B1 = 011): se enciende el LED verde de H1.*

![Rebose](https://raw.githubusercontent.com/santiagoguti17/ejercicio_TanqueQuimico/main/docs/img/montaje/estado_rebose.jpg)
*Figura 22. Rebose (B3 B2 B1 = 111): se enciende únicamente el LED de H3.*

![Error 1](https://raw.githubusercontent.com/santiagoguti17/ejercicio_TanqueQuimico/main/docs/img/montaje/estado_error_1.jpg)
*Figura 23. Error de sensor, caso 1: se enciende el LED rojo de H5 (combinación inválida).*

![Error 2](https://raw.githubusercontent.com/santiagoguti17/ejercicio_TanqueQuimico/main/docs/img/montaje/estado_error_2.jpg)
*Figura 24. Error de sensor, caso 2: se enciende el LED rojo de H5 (otra combinación inválida).*


