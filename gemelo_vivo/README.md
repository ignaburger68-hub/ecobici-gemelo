# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 09:32 (hora de Ciudad de México).

## Último pronóstico: 30/11 09:32 a 10:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.76** y las **devoluciones por 0.82** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 1.00 | 26-30 |
| 555 Ribera de San Cosme - Insurg | 0 / 34 | 1.00 | 0.00 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.99 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 255 José Rosas Moreno-Guillermo  | 0 / 32 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 048 Independencia - Azueta | 0 / 10 | 0.97 | 0.02 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 0.94 | 0.00 | 2-8 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (30/30) a 555 (0/34)
2. Llevar **11 bicis** de 113 (15/15) a 086 (0/16)
3. Llevar **9 bicis** de 026 (15/15) a 259 (0/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

952 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.035 |
| Sin resincronizar | 0.234 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
