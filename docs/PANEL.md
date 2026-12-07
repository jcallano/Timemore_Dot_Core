# El panel de 7" sobre el núcleo

Estado y lo que falta de los pasos 3 (el panel sobre el núcleo) y 5 (el driver BLE). Lo que necesita la placa del panel para probarse está marcado **[placa]**.

## Hecho

- El panel lleva una copia del núcleo en `firmware/dot_panel/src/core/` (`tools/sync_core.ps1`, versión en `CORE_VERSION`) y compila con él.
- Orden serie `T` en el panel: el autotest del núcleo en la propia placa **[placa]**.
- La trama de peso de la Dot se decodifica con `tmproto::parsePayload`, el mismo decodificador que el OLED. Antes el panel leía el peso con 16 bits en los bytes 8-9 y daba siempre "estable"; con pesos normales el resultado es el mismo, y ahora la estabilidad sale del byte de sobrecarga. Falta comprobarlo con la Dot real **[placa]**.

## Paso 3: las guías en el panel

El panel tiene hoy tres modos con su propia lógica dentro de la interfaz (`dot_panel.ino`): ESPRESSO y POUR OVER, con un cronómetro que arranca con el peso, y WENDOUGEE (el puente). La idea es sustituir los dos primeros por las guías del núcleo, con la misma lógica que el OLED, y dibujarlas a lo grande.

### Anfitriones

El panel implementa `core::PourGuideHost` y `core::EspGuideHost` como el OLED (`41_guia.ino`, `48_guia_espresso.ino` del OLED sirven de modelo):

| Lo que pide la guía | En el panel |
| :--- | :--- |
| `raw()`, `net()`, `tareOffset()`, `setTare()` | La muestra de `bridge_*` y la tara por software del panel |
| `timer*()` | El cronómetro del panel (`timer_start/stop/reset` en `dot_panel.ino`) |
| `traceEvent()`, `traceBegin/Stop/Save()` | Al coprocesador por I2C (las trazas van con el historial) |
| `savePour()`, `aeroSave()`, `pourBeverage()`, `aeroBeverage()` | Al coprocesador: el historial vive en su PSRAM |
| `saveVessel()`, `saveRetention()` | Al coprocesador (o la NVS del panel solo al salir de una pantalla, como los ajustes: la S3 de la pantalla no escribe en su flash durante el uso) |
| `armShot()`, `shotClick()`... | El shot: hay que traer al núcleo el ciclo del shot del OLED (`45_espresso.ino`: preinfusión, corte, goteo aprendido) antes, o implementarlo en el panel |
| `stepChanged()`, `changed()`, `flash()` | Redibujar con LVGL; el destello, en el marco de color |
| `log()` | `Serial` |

Las entradas: los dos encoders y el táctil dan las mismas órdenes que el encoder del OLED (`rotate(+1/-1)`, `tare()`/`click()`, `doubleClick()`), y el peso llega con su hora (`onWeightSample()` en cada muestra, `service()` en el temporizador de 10 ms de LVGL).

### Pantallas

Una pantalla por paso, con el mismo estado (`state()`) que el OLED pero con espacio:

- **Pasos de pesar:** el peso en Bebas Neue grande, la instrucción del paso, lo ya pesado (vaso, granos, server...) y la barra hacia la dosis. Los avisos (`GUIDE_NOTICE_*`, `ESPG_NOTICE_*`, `ESPG_WARN_*`) como banda de color con el texto del panel.
- **Bloom, vertidos y drawdown:** la gráfica de peso y caudal en vivo, el medidor de caudal de 3 zonas, el agua que falta y los vertidos, y la temperatura del agua (paso 4).
- **Shot:** la vista de shot actual del panel (marco de color con aviso adelantado) más la preinfusión.
- **AeroPress:** la cuenta atrás de la infusión a pantalla completa.
- **Resúmenes:** todo lo del resumen del OLED, más la curva completa y la temperatura media.

Hay que pasar el comprobador de recortes del panel (`C`) en cada pantalla nueva **[placa]**.

## El coprocesador (hecho sin la placa montada)

- **Protocolo** `copro_protocol` en el núcleo, con su autotest (15 pruebas). Detalle en el panel: `docs/I2C_PROTOCOL.md`.
- **Firmware del coprocesador** en el panel (`firmware/copro`), con su copia del núcleo: encoders por PCNT, pulsadores por interrupción, MAX31865 en su tarea, zumbador con los patrones del núcleo y esclavo I2C en 0x42. Compila; falta probarlo **[placa]**.
- **Panel:** `copro_link.cpp` lee el coprocesador en una tarea del núcleo 0; los encoders mueven la guía (Acción: girar = SIGUE/ATRÁS, clic = TARA; Ajustes: pulsación larga = menú), la temperatura pasa por `TempTracker` a `lbl_temp` y el aviso de la guía (`flash()`) pita. Sin coprocesador no hace nada: probado en la placa (autotest 159/0, 0 kpx en reposo, `C` sin problemas).
- Falta: probarlo cableado (latencia de la lectura con el reloj estirado, encoders a través del enlace, sonda en agua), y después el almacenamiento (historial y trazas, órdenes 0x10-0x1F) y el WiFi.

## Paso 4: la temperatura

En el núcleo: `core::TempTracker` (PT100, filtro, estado de la sonda, estadísticas de la preparación, fuera de rango) y `core::Battery` / `core::SleepPolicy`. El OLED ya usa la batería y el reposo del núcleo.

Falta:
- **Panel:** el coprocesador lee el MAX31865 y manda "temperatura, hora, sonda bien" por I2C; el panel llama a `TempTracker::feed()`, la muestra en `lbl_temp` y, al empezar y acabar cada preparación, `beginBrew()` / `endBrew()` **[placa y coprocesador]**.
- **Guardar la temperatura medida** en cada café: hoy `GuideTiming.waterTempC` guarda la que se apunta en la receta. Con sonda, guardar la media de la preparación (y la de la receta como objetivo).
- **OLED:** el MAX31865 por SPI en la próxima revisión de hardware, con el mismo `TempTracker`.

## Paso 5: el driver BLE de la báscula

Hecho: el decodificador de la Dot es el del núcleo en los dos.

Falta, con las dos placas y la Dot **[placa]**:
- La conexión con la Dot (MTU 247, intervalo de 10-15 ms, sondeo cada 25 s, liberar y reconectar) está duplicada: `ble_bridge.cpp` en el panel y `50_ble_scale.ino` en el OLED. El del panel es la referencia (latencia medida). Unificarla en un módulo del núcleo necesita un interfaz para NimBLE (la conexión es asíncrona y va en otra tarea) y probar la latencia con `q` en los dos.
- La BooKoo Mini (cliente, `bkproto::parseWeightFrame`) y el R2 solo están en el OLED; con el driver común, el panel los tendría.
- El puente hacia la Wendougee (servidor BooKoo) está en los dos con el mismo protocolo del núcleo (`bookoo_protocol`).
