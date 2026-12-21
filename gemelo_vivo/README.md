# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 20:54 (hora de Ciudad de México).

## Último pronóstico: 20/12 20:53 a 21:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 15-17 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.85 | 29-33 |
| 086 Sullivan-Insurgentes | 11 / 12 | 0.00 | 0.81 | 8-12 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.69 | 28-31 |
| 114 Lucerna-Abraham González | 18 / 19 | 0.00 | 0.67 | 17-19 |
| 041 Reforma - Av. de la Repúblic | 26 / 29 | 0.00 | 0.67 | 21-29 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.50 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 3 / 11 | 0.41 | 0.04 | 0-8 |
| 115 Roma-Dinamarca | 3 / 24 | 0.35 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 11 / 15 | 0.00 | 0.26 | 7-15 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (32/33) a 115 (3/24)
2. Llevar **12 bicis** de 041 (26/29) a 112 (1/20)
3. Llevar **6 bicis** de 086 (11/12) a 256 (3/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2417 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
