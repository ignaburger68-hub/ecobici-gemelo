# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 06:22 (hora de Ciudad de México).

## Último pronóstico: 11/12 06:22 a 07:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 22 | 1.00 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 0 / 13 | 1.00 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 0 / 31 | 0.99 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.97 | 0.00 | 1-9 |
| 086 Sullivan-Insurgentes | 1 / 10 | 0.87 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.85 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 10 / 12 | 0.00 | 0.51 | 8-12 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.43 | 23-28 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 012 (10/12) a 086 (1/10)
2. Llevar **13 bicis** de 450 (27/28) a 114 (0/22)
3. Llevar **6 bicis** de 085 (11/14) a 041 (1/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1728 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.047 |
| Sin resincronizar | 0.208 | 0.096 |
| Persistencia | 0.205 | 0.087 |
| Persistencia 0/1 | 0.205 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
