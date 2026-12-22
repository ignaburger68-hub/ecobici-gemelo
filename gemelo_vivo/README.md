# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 13:52 (hora de Ciudad de México).

## Último pronóstico: 22/12 13:52 a 14:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**25.3 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.99 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.98 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 9 | 0.04 | 0.95 | 3-9 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.89 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.77 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.76 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.68 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 11 / 13 | 0.01 | 0.62 | 6-13 |
| 026 Reforma - Versalles | 12 / 13 | 0.00 | 0.56 | 6-13 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 117 (26/30) a 041 (1/32)
2. Llevar **5 bicis** de 048 (9/9) a 086 (0/16)
3. Llevar **6 bicis** de 113 (11/13) a 256 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2529 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
