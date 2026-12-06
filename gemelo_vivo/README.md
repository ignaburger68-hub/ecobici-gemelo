# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 18:38 (hora de Ciudad de México).

## Último pronóstico: 05/12 18:38 a 19:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.89** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 1.00 | 0.00 | 0-3 |
| 116 Londres-Roma | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.96 | 11-20 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.92 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 1 / 15 | 0.85 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 1 / 23 | 0.84 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.74 | 0.00 | 0-8 |
| 026 Reforma - Versalles | 2 / 13 | 0.72 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.68 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 3 / 25 | 0.67 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (20/20) a 116 (0/17)
2. Llevar **11 bicis** de 029 (25/33) a 010 (0/25)
3. Llevar **5 bicis** de 048 (10/11) a 263 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1347 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
