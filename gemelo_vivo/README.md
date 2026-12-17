# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 16:01 (hora de Ciudad de México).

## Último pronóstico: 17/12 16:01 a 17:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.2 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 0 / 11 | 0.98 | 0.03 | 0-7 |
| 031 Hamburgo - Insurgentes | 33 / 33 | 0.00 | 0.96 | 25-33 |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.95 | 0.02 | 0-7 |
| 118 Liverpool-Dinamarca | 1 / 16 | 0.92 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 30 / 31 | 0.00 | 0.91 | 25-31 |
| 114 Lucerna-Abraham González | 20 / 21 | 0.00 | 0.88 | 18-21 |
| 048 Independencia - Azueta | 8 / 9 | 0.02 | 0.84 | 4-9 |
| 020 Reforma- Río Támesis | 1 / 17 | 0.80 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 26 / 28 | 0.00 | 0.78 | 22-28 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 029 (30/31) a 118 (1/16)
2. Llevar **10 bicis** de 031 (33/33) a 008 (0/16)
3. Llevar **10 bicis** de 114 (20/21) a 020 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2182 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.197 | 0.104 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
