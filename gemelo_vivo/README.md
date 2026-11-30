# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 11:11 (hora de Ciudad de México).

## Último pronóstico: 30/11 11:11 a 12:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 16 / 16 | 0.00 | 0.99 | 13-16 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 0 / 14 | 0.98 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 0 / 26 | 0.95 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.91 | 0.00 | 2-10 |
| 107-108 Tolsa-Balderas | 56 / 58 | 0.00 | 0.77 | 54-58 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.76 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.76 | 10-14 |
| 115 Roma-Dinamarca | 19 / 21 | 0.00 | 0.52 | 14-21 |
| 117 Londres-Nápoles | 20 / 27 | 0.00 | 0.48 | 20-27 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 118 (16/16) a 041 (0/31)
2. Llevar **8 bicis** de 107-108 (56/58) a 026 (0/14)
3. Llevar **7 bicis** de 113 (13/14) a 086 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

959 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
