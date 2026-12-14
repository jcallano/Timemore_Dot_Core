# Timemore_Dot_Core

Núcleo común de los dos displays para básculas de café:

- **[Timemore_Dot_OLED](https://github.com/jcallano/Timemore_Dot_OLED):** OLED de 2,42" y un encoder.
- **[Timemore_Dot_Panel](https://github.com/jcallano/Timemore_Dot_Panel):** pantalla táctil de 7" con coprocesador (temperatura PT100, WiFi y almacenamiento).

Los dos hacen lo mismo y solo cambia cómo lo muestran. Lo que no depende de la pantalla ni del hardware vive aquí, una sola vez.

## Reglas del núcleo

- **Sin Arduino ni variables globales del firmware.** C++11 y la biblioteca estándar de C. La única excepción es ESP-DSP en la red del gusto (`taste_model.cpp`), que viene con el core de ESP32.
- **Cada módulo se puede probar solo**, con datos simulados. El autotest (`selftest.*`) se ejecuta en la propia placa con la orden `x` por el monitor serie y recibe una función para imprimir, así que también compilaría en un PC.
- **El firmware da al núcleo lo que necesita** (peso con su hora, órdenes con significado, almacenamiento) y el núcleo no sabe qué pantalla hay.

## Módulos

| Módulo | Qué hace |
| :--- | :--- |
| `timemore_protocol` | Tramas de la Timemore Dot: decodificación de notificaciones (varias tramas por paquete, batería, sonda de cola) y construcción de órdenes Open Scale con su CRC16 |
| `bookoo_protocol` | Tramas BooKoo, en los dos sentidos: puente hacia la cafetera (peso, órdenes de la cafetera, anuncio) y cliente de una BooKoo Mini (lectura del peso y órdenes) |
| `difluid_protocol` | Tramas del refractómetro DiFluid R2 |
| `flow_engine` | Motor de caudal: ventana, mediana, EMA adaptativa y corte por marca de agua |
| `pour_segmenter` | Vertidos y toques de la tetera en un pour-over |
| `tds_sampler` | Muestreo del TDS que espera a que la temperatura se estabilice y detecta la evaporación |
| `brew_advisor` | Gráfico de control y sugerencia (molienda, ratio, bloom o temperatura) |
| `taste_model` | Red neuronal 6-8-2 del gusto (ESP-DSP) |
| `pour_guide` | Pour-over guiado: pasos con el encoder, tara en capas, arranque con el primer chorro, vertidos y toques, deshacer, yield y puntos de no retorno. El firmware es su anfitrión (`PourGuideHost`) |
| `esp_guide` | Espresso y AeroPress guiados: vasos recordados, retención, puck, taza y shot; agua, infusión, prensado y bebida. Anfitrión: `EspGuideHost` |
| `power` | Batería (tensión de la celda -> %, filtro, carga, corte) y política de reposo |
| `temperature` | Temperatura del agua: PT100 (Callendar-Van Dusen, código del MAX31865), filtro con rechazo de picos, estado de la sonda, estadísticas de la preparación y aviso fuera de rango |
| `copro_protocol` | Enlace I2C del panel con su coprocesador: bloque de estado con CRC (encoders como contadores, PT100), órdenes (zumbador, ajustes), patrones de pitido y el paso de contadores a sucesos |
| `selftest` | Autotest de todos los módulos, las guías con anfitriones simulados (despistes incluidos) |

## Las guías y su anfitrión

Las guías no dibujan ni tocan hardware. Reciben el peso con su hora, órdenes con significado (siguiente, anterior, tara) y el tiempo, y piden al firmware lo que necesitan por un interfaz (`PourGuideHost`, `EspGuideHost`): la báscula y la tara, el cronómetro, la traza, guardar el café, el shot. Su estado (`state()`) es lo que dibuja cada pantalla, y los avisos van como códigos (`GUIDE_NOTICE_*`, `ESPG_NOTICE_*`): cada pantalla pone sus textos. La receta la edita el firmware y se la pasa a la guía (`setRecipe`).

## Cómo se usa

**Ahora (solo en local):** cada firmware lleva una **copia** del núcleo en `firmware/src/core/`, que se actualiza con su script `tools/sync_core.ps1`. La copia lleva un archivo `CORE_VERSION` con el estado del núcleo del que salió. Así el repo público del OLED sigue compilando para cualquiera, sin depender de este repo.

**Cuando el núcleo se publique:** la copia se cambia por un submódulo de git en la misma carpeta, `firmware/src/core/`. El IDE de Arduino compila la carpeta `src` del sketch con sus subcarpetas, así que los `#include "src/core/..."` no cambian.

## Plan

1. **Módulos puros** (hecho): protocolos, caudal, vertidos, TDS, consejo y red del gusto, con su autotest.
2. **Las guías** de pour-over, espresso y AeroPress, separadas de la pantalla (hecho): pasos, tara en capas, vasos recordados, retención, puntos de no retorno y protecciones. El OLED tiene que seguir viéndose igual; se comprueba con los guiones de báscula simulada (`=`, `+`, `*`, `>`, `.`, `:`).
3. **El panel sobre el núcleo** (empezado: el panel compila con el núcleo; faltan las pantallas de las guías, con la placa): primero el pour-over, luego el espresso y la AeroPress. Detalle en [`docs/PANEL.md`](./docs/PANEL.md).
4. **La temperatura** (hecho en el núcleo: `temperature` y `power`; el OLED ya usa la batería; falta conectar la sonda): el núcleo recibe "temperatura, hora, sonda bien o mal" y la guarda en cada café y en su curva. En el panel la mide la PT100 del coprocesador; en el OLED, la PT100 de su próxima revisión de hardware. También el control de batería.
5. **El driver BLE de la báscula**, unificado con el del panel (empezado: el decodificador de la Dot es el del núcleo en los dos; la conexión, con las dos placas).

En el panel, el historial y la red neuronal irán al coprocesador (8 MB de PSRAM), y la pantalla quedará solo con el tiempo real.

## Licencia

[CC BY 3.0](./LICENSE), como el resto del proyecto.
