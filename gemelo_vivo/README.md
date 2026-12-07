# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 19:35 (hora de Ciudad de México).

## Último pronóstico: 06/12 19:35 a 20:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 048 Independencia - Azueta | 0 / 11 | 0.98 | 0.01 | 0-5 |
| 008 Reforma - General Prim | 0 / 15 | 0.96 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 1 / 26 | 0.85 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 30 / 31 | 0.00 | 0.79 | 22-31 |
| 026 Reforma - Versalles | 11 / 15 | 0.01 | 0.42 | 7-15 |
| 116 Londres-Roma | 20 / 23 | 0.00 | 0.39 | 16-23 |
| 115 Roma-Dinamarca | 3 / 24 | 0.35 | 0.00 | 1-11 |
| 117 Londres-Nápoles | 3 / 27 | 0.31 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 15 / 17 | 0.00 | 0.29 | 11-17 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (30/31) a 010 (1/26)
2. Llevar **7 bicis** de 113 (15/15) a 008 (0/15)
3. Llevar **5 bicis** de 026 (11/15) a 048 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1423 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
