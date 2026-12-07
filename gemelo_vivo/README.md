# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 20:32 (hora de Ciudad de México).

## Último pronóstico: 06/12 20:32 a 21:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 031 Hamburgo - Insurgentes | 0 / 33 | 0.99 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.95 | 24-31 |
| 117 Londres-Nápoles | 1 / 27 | 0.66 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 2 / 27 | 0.58 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 1 / 25 | 0.53 | 0.00 | 0-2 |
| 008 Reforma - General Prim | 3 / 16 | 0.46 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 3 / 11 | 0.26 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.22 | 10-15 |
| 115 Roma-Dinamarca | 5 / 23 | 0.19 | 0.00 | 1-8 |
| 255 José Rosas Moreno-Guillermo  | 3 / 28 | 0.17 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (31/31) a 031 (0/33)
2. Llevar **8 bicis** de 113 (13/15) a 010 (2/27)
3. Llevar **6 bicis** de 256 (12/17) a 008 (3/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1427 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
