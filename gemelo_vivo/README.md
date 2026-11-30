# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 13:20 (hora de Ciudad de México).

## Último pronóstico: 30/11 13:20 a 14:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 0 / 32 | 0.98 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.97 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 1 / 35 | 0.95 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 1 / 24 | 0.92 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 1 / 31 | 0.89 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 1 / 27 | 0.88 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 2 / 31 | 0.72 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.64 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 24 | 0.59 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 2 / 17 | 0.59 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 114 (21/23) a 041 (1/31)
2. Llevar **8 bicis** de 113 (13/15) a 555 (1/35)
3. Llevar **15 bicis** de 107-108 (51/58) a 270 (0/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

968 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
