# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 08:59 (hora de Ciudad de México).

## Último pronóstico: 21/12 08:59 a 09:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 0.98 | 12-15 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.98 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.97 | 11-14 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.88 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 4 / 31 | 0.85 | 0.00 | 2-12 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.83 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.81 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 32 | 0.76 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 3 / 11 | 0.51 | 0.03 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (13/14) a 263 (0/29)
2. Llevar **11 bicis** de 026 (15/15) a 555 (4/31)
3. Llevar **9 bicis** de 115 (17/25) a 086 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2438 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.097 |
| Persistencia 0/1 | 0.187 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
