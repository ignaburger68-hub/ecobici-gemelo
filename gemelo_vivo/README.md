# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 19:14 (hora de Ciudad de México).

## Último pronóstico: 20/12 19:14 a 20:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 1.00 | 11-15 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 26-33 |
| 255 José Rosas Moreno-Guillermo  | 0 / 32 | 0.97 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.86 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 30 / 35 | 0.00 | 0.80 | 31-35 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.77 | 5-10 |
| 086 Sullivan-Insurgentes | 1 / 12 | 0.75 | 0.01 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 21 / 27 | 0.00 | 0.70 | 19-27 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.68 | 26-31 |
| 116 Londres-Roma | 19 / 21 | 0.00 | 0.62 | 14-21 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 031 (30/35) a 256 (1/22)
2. Llevar **13 bicis** de 041 (21/27) a 255 (0/32)
3. Llevar **7 bicis** de 026 (15/15) a 086 (1/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2410 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
