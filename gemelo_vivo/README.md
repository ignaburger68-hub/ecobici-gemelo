# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 15:37 (hora de Ciudad de México).

## Último pronóstico: 24/12 15:37 a 16:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 0.99 | 25-30 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 0 / 14 | 0.98 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.93 | 23-33 |
| 119 Turín-Abraham González | 1 / 28 | 0.89 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 2 / 24 | 0.83 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.81 | 9-15 |
| 116 Londres-Roma | 2 / 23 | 0.80 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.79 | 28-33 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 450 (30/30) a 118 (0/18)
2. Llevar **16 bicis** de 029 (31/33) a 010 (0/26)
3. Llevar **14 bicis** de 555 (34/34) a 115 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2679 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
