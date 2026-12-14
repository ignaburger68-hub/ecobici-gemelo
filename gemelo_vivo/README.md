# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 13:31 (hora de Ciudad de México).

## Último pronóstico: 14/12 13:31 a 14:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 1.00 | 22-30 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 8-15 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.98 | 16-23 |
| 010 Reforma - Ramírez | 0 / 24 | 0.98 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.97 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 1 / 20 | 0.88 | 0.00 | 1-10 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.85 | 0.03 | 0-9 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.81 | 0.00 | 0-8 |
| 555 Ribera de San Cosme - Insurg | 3 / 35 | 0.81 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 098 (30/30) a 041 (1/28)
2. Llevar **9 bicis** de 113 (15/15) a 010 (0/24)
3. Llevar **13 bicis** de 114 (23/23) a 555 (3/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1958 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
