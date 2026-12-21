# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 19:43 (hora de Ciudad de México).

## Último pronóstico: 20/12 19:43 a 20:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.9 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 0.99 | 10-15 |
| 255 José Rosas Moreno-Guillermo  | 0 / 31 | 0.98 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.97 | 13-17 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.84 | 26-33 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.77 | 5-10 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.72 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.66 | 26-30 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.66 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 21 / 28 | 0.00 | 0.52 | 18-28 |
| 008 Reforma - General Prim | 8 / 12 | 0.03 | 0.50 | 4-12 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 026 (15/15) a 256 (1/21)
2. Llevar **17 bicis** de 029 (32/33) a 255 (0/31)
3. Llevar **7 bicis** de 041 (21/28) a 012 (1/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2412 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
