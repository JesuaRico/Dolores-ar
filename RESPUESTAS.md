# Preguntas para discutir en clase · Dolores AR

1. **¿Por qué no Pitágoras con GPS?** Porque la Tierra es (casi) una esfera: un grado de longitud mide distinto según la latitud (111 km en el ecuador, ~104 km en Dolores Hidalgo, casi 0 en los polos). Pitágoras supone un plano; Haversine calcula la distancia por la superficie de la esfera.
2. **Miras a 350° y el lugar está a 15°:** `diferenciaAngular(15, 350)` = +25° → giras **25° a la derecha**. Miras a 15° y el lugar está a 350°: `diferenciaAngular(350, 15)` = −25° → giras **25° a la izquierda**.
3. **¿Por qué no promediar normal?** El promedio de 350° y 10° es 180° (sur) cuando debería ser 0° (norte). Al cruzar el norte las etiquetas saldrían disparadas al lado contrario. Se promedia con la diferencia angular.
4. **Ventaja de depender de `FuentePosicion`:** se puede cambiar la fuente (GPS real, simulador, falsa de pruebas) sin tocar el ViewModel; así hay modo demo y pruebas rápidas sin salir a caminar.
5. **Datos sensibles:** la ubicación (dice dónde vives, trabajas, estudias). Se protege pidiendo solo "mientras se usa la app", calculando todo dentro del teléfono, sin enviarla a servidores y, si se guarda el pasaporte, guardando solo ids de lugares, no coordenadas.
6. **FOV real 80° y la app asume 60°:** los lugares de los bordes (entre ±30° y ±40°) no se dibujan aunque la cámara sí los ve, y las etiquetas quedan más separadas del centro de lo que deberían (un lugar a 20° aparece en x≈0.83 en vez de 0.75). Se corrige ajustando `campoVision`.

## Retos de código incluidos
- Ronda 1: prueba Parroquia–Jardín entre 30 y 120 m (`geo_test.dart`). Da ~54 m.
- Ronda 2: prueba de `suavizarAngulo` siempre en 0–360 (`geo_test.dart`).
- Ronda 4: parámetro `categorias` en `calcularVisibles` + prueba (`motor_ar_test.dart`).
- Ronda 7: segundo modo demo cerca del Museo José Alfredo Jiménez (`pantalla_inicio.dart`).
- Ronda 9.5/9.4: aviso de seguridad física y aviso de privacidad en la pantalla de inicio.

## Retos que quedan de tu lado (necesitan teléfono o tu modelo)
- Ronda 8: reemplazar el astronauta por tu propio `.glb`.
- Ronda 9: recorrido de campo para corregir coordenadas de `catalogo.dart` y calibrar la brújula.
