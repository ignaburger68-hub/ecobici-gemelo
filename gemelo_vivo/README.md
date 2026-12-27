# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 18:49 (hora de Ciudad de México).

## Último pronóstico: 26/12 18:49 a 19:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.8 °C** · sin lluvia · viento 13 km/h · día fin de semana

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.80 | 16-21 |
| 010 Reforma - Ramírez | 1 / 26 | 0.76 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.74 | 10-14 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.73 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 1 / 24 | 0.66 | 0.00 | 1-10 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.54 | 0.00 | 1-14 |
| 026 Reforma - Versalles | 9 / 12 | 0.01 | 0.43 | 6-12 |
| 020 Reforma- Río Támesis | 15 / 20 | 0.00 | 0.39 | 11-20 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.37 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (20/21) a 118 (0/19)
2. Llevar **8 bicis** de 113 (13/14) a 010 (1/26)
3. Llevar **7 bicis** de 020 (15/20) a 086 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2834 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
