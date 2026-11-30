# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 10:00 (hora de Ciudad de México).

## Último pronóstico: 30/11 10:00 a 11:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 15 | 1.00 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 0 / 27 | 0.98 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.98 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 0 / 18 | 0.97 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 28 / 28 | 0.00 | 0.96 | 21-28 |
| 256 Gómez Farías-Sadi Carnot | 0 / 19 | 0.93 | 0.00 | 2-9 |
| 048 Independencia - Azueta | 1 / 11 | 0.81 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.77 | 10-15 |
| 112 Av. Morelos-Abraham González | 1 / 22 | 0.75 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.71 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 117 (28/28) a 086 (0/15)
2. Llevar **9 bicis** de 118 (13/17) a 098 (0/27)
3. Llevar **6 bicis** de 113 (13/15) a 048 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

954 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
