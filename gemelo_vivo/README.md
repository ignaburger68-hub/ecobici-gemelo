# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 17:52 (hora de Ciudad de México).

## Último pronóstico: 26/12 17:52 a 18:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 11 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.97** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.98 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 17 | 0.77 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 1 / 26 | 0.73 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.70 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.69 | 9-15 |
| 115 Roma-Dinamarca | 2 / 23 | 0.55 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 19 / 21 | 0.00 | 0.51 | 13-21 |
| 112 Av. Morelos-Abraham González | 5 / 23 | 0.47 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 3 / 10 | 0.44 | 0.03 | 0-6 |
| 003 Reforma - Insurgentes | 3 / 27 | 0.39 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 020 (19/21) a 114 (2/23)
2. Llevar **6 bicis** de 113 (14/15) a 008 (1/17)
3. Llevar **11 bicis** de 098 (28/30) a 112 (5/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2830 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
