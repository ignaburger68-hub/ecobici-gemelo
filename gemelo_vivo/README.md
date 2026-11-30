# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 15:42 (hora de Ciudad de México).

## Último pronóstico: 30/11 15:42 a 16:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 19 | 0.98 | 0.00 | 0-7 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.97 | 0.00 | 1-9 |
| 026 Reforma - Versalles | 1 / 11 | 0.93 | 0.01 | 0-5 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.90 | 8-13 |
| 117 Londres-Nápoles | 3 / 29 | 0.80 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.79 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.73 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 1 / 22 | 0.71 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 19 / 22 | 0.00 | 0.69 | 17-22 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 114 (19/22) a 010 (0/25)
2. Llevar **9 bicis** de 113 (12/13) a 117 (3/29)
3. Llevar **6 bicis** de 086 (11/17) a 026 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

978 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
