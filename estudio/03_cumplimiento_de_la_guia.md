# Cumplimiento de la guía del proyecto final

Comparación entre la guía del profesor (`Guia_Proyecto_Final_Cluster_Vehicular.pdf`) y el repositorio.
Estado: ✅ hecho · ⚠️ requiere confirmación o tiene una limitación documentada.

Los resultados reales de cada prueba están en `docs/evidencias/` y en los dos informes de `informe/`.

## Condiciones obligatorias (sección 1)

| Condición | Estado | Evidencia |
|---|---|---|
| Vehículo: marca, modelo y año | ✅ | Ferrari F40 (1987): README, informes y el encabezado del propio tablero. Debe coincidir con la tarea 2. |
| Diez elementos funcionales | ✅ | Pruebas CP-01 a CP-90, CA-01 a CA-10 |
| Elemento 11 (odómetro), agregado tras la práctica | ✅ | tests/test_odometro.py, CP-120 a CP-137 |
| Elementos adicionales 12-17 (puerta, cinturón, combustible, protección, batería, aceite) | ✅ | Claves opcionales; no sustituyen a los diez aprobados; CP-163 a CP-178, CP-197, CP-207 |
| Entrada sin editar ni recompilar | ✅ | `datos/vehiculo.conf`, `tools/escribir_dato.py`, `tools/simulador.py` |
| Actualización sin reiniciar | ✅ | CP-115: con la app abierta se cambia el archivo y el tablero cambia |
| Persistencia en archivos separados | ✅ | `config/cluster.ini`, `datos/vehiculo.conf`, `logs/eventos.log`, `logs/errores.log` |
| Validación sin detener el sistema | ✅ | P04–P07 y P10 (CP-94 a CP-97, CP-100); consistencia entre claves (dato_inconsistente, CP-164) |
| Código, documentación y pruebas de la misma versión | ✅ | Los informes indican el commit probado |

## Categorías de los elementos (sección 2)

| Categoría de la guía | Elementos | Estado |
|---|---|---|
| Indicadores principales (2) | 1 velocímetro, 4 temperatura de agua | ✅ |
| Información en línea (3) | Base: 3 tacómetro, 2 presión de aceite, 5 presión de turbo. Refuerzo con ejemplos literales: 11 odómetro (CP-120 a CP-137), 14 combustible, 17 temperatura de aceite | ✅ Cubierto sin ambigüedad entre la selección base y los elementos 11, 14 y 17 |
| Testigos informativos (3) | 6 direccionales, 7 luces altas, 8 emergencia (+ 12 puerta abierta) | ✅ |
| Testigos de seguridad (2) | Base: 9 baja presión de aceite, 10 falla de frenos. Adicionales independientes: 13 cinturón, 15 protección del motor, 16 carga de batería | ✅ Cubierto sin repetir sensor aunque no se cuenten juntos 2 y 9 |
| Adicionales (Etapas 18–21) | 12 puerta abierta (informativo), 13 cinturón (seguridad), 14 combustible (información en línea), 15 protección del motor (seguridad), 16 carga de batería (seguridad), 17 temperatura de aceite (información en línea) | ✅ Claves opcionales; conservan compatibilidad con el formato de 10 claves (D8) |

La ficha obligatoria de cada elemento está completa en el **informe técnico, sección 3**.

## Conocimientos del curso (sección 4)

| Bloque | Estado | Dónde |
|---|---|---|
| 4.1 Representación de datos | ✅ | Informe técnico §5; `sistema/lector.py` (`convertir`, `formatear`); CP-109; bits de estado (`puertas`) y enumeración (`falla_motor`), CP-163 |
| 4.2 Procesos y calendarización | ✅ | Informe técnico §6; hilo lector + `after()`; prioridad del monitor de seguridad |
| 4.3 Comunicación y sincronización | ✅ | Escritura atómica + buzón `queue.Queue(maxsize=1)`; prueba concurrente CP-98 |
| 4.4 Sistema de archivos | ✅ | Carpetas separadas, rutas relativas, permisos 640/750; CP-101 a CP-103, CP-106; acceso directo en la caja negra (CP-192) |
| 4.5 Memoria y almacenamiento | ✅ | Informe técnico §7; métricas reales de memoria en `docs/evidencias/metricas.txt`; historial acotado de la caja negra (600 registros fijos, fsync cada segundo; CP-192, CP-195) |
| 4.6 Seguridad | ✅ | Informe técnico §8: seis amenazas con controles; CP-107 |
| 4.7 Errores y bitácoras | ✅ | `sistema/bitacora.py`; ejemplos en `docs/evidencias/bitacoras/`; CP-105, CP-110 |

## Pruebas obligatorias P01–P12 (sección 6)

| ID | Caso | Prueba |
|---|---|---|
| P01 | Valor normal | CP-91 |
| P02 | Límite inferior | CP-92 |
| P03 | Límite superior | CP-93 |
| P04 | Fuera de rango | CP-94 (+ aviso en pantalla CP-77) |
| P05 | Formato incorrecto | CP-95 |
| P06 | Dato ausente | CP-96 |
| P07 | Archivo inexistente | CP-97 |
| P08 | Actualización concurrente | CP-98 |
| P09 | Advertencia | CP-99 |
| P10 | Recuperación | CP-100 |
| P11 | Permisos | CP-101, CP-102, CP-103 (solo Linux; en Windows se omiten) |
| P12 | Ejecución prolongada | CP-104 + `tools/ejecucion_prolongada.py` → `docs/evidencias/metricas.txt` |

Comandos de observación de la sección 6 (`ps`, `watch du`, `tail -f`, `wc -l`): README, hoja de comandos §5 y el atajo "ps du wc" del panel.

Pruebas de liberación de producción (adicionales, normas de la época): `tools/banco_liberacion.py`, 9 pruebas L01–L09 (UN R13-H, UN R39, ECE-15); evidencia en `docs/evidencias/banco_liberacion.txt`; CP-179 a CP-183.

Métricas mínimas (intervalo real, eventos y errores, memoria inicial y final, tamaño de bitácoras):
`docs/evidencias/metricas.txt`.

## Entregables (sección 7)

| # | Entregable | Dónde |
|---|---|---|
| 1 | Código fuente | `logic/`, `sistema/`, `ui/`, `main.py`; panel, ECU y banco en `panel/` |
| 2 | README | `README.md` (requisitos, instalación, estructura, ejecución, solución de problemas) |
| 3 | Informe técnico en PDF | `informe/Informe_Tecnico_Cluster_F40.pdf` |
| 4 | Tabla de los elementos (10 aprobados + odómetro + 6 adicionales = 17) | Informe técnico §3 |
| 5 | Diagramas | `docs/diagramas/arquitectura.png`, `docs/diagramas/flujo_actualizacion.png` |
| 6 | Configuración y entradas | `config/cluster.ini`, `datos/vehiculo.conf`, `tests/datos/` |
| 7 | Bitácoras | `docs/evidencias/bitacoras/exitosa/` y `docs/evidencias/bitacoras/con_errores/` |
| 8 | Matriz de pruebas | Informe técnico §10, `docs/matriz_trazabilidad.md` |
| 9 | Script de inicio | `iniciar.sh` (Linux/macOS), `abrir_cluster.bat` (Windows) |
| 10 | Demostración | Guion en `06_guia_de_defensa.md` y `02_guia_de_estudio.md`, sección 5 |

Reglas de entrega: dependencias y licencias en el README y en `docs/evidencias/licencias.txt` (de los metadatos reales); sin recursos gráficos ni sonidos de terceros.

## Lo único pendiente

1. Ensayar la demostración con el guion de `06_guia_de_defensa.md` (y `02_guia_de_estudio.md`).
2. Revisión cruzada, escenario sorpresa y observaciones del profesor de la práctica del odómetro: actividades presenciales que aún no han ocurrido.
3. Fuentes históricas que no son accesibles en línea (FMVSS 208 de 1987, figura de UN R84, origen de frenada/relaciones y rpm del limitador): documentadas con honestidad en `docs/realismo_y_liberacion.md`, sección 6; no cambian criterios ni resultados.
