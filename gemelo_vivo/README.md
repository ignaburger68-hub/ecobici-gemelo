# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 21:32 (hora de Ciudad de México).

## Último pronóstico: 28/12 21:32 a 22:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.4 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.84** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 28-30 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 30-33 |
| 010 Reforma - Ramírez | 0 / 27 | 0.99 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 33 / 33 | 0.00 | 0.98 | 26-32 |
| 086 Sullivan-Insurgentes | 16 / 17 | 0.00 | 0.83 | 13-17 |
| 113 General Prim-Versalles | 1 / 15 | 0.72 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.69 | 16-21 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.64 | 11-15 |
| 048 Independencia - Azueta | 1 / 10 | 0.55 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 20 / 22 | 0.00 | 0.49 | 17-22 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (33/33) a 010 (0/27)
2. Llevar **9 bicis** de 098 (30/30) a 113 (1/15)
3. Llevar **8 bicis** de 086 (16/17) a 026 (2/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2988 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
