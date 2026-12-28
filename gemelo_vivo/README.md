# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 17:14 (hora de Ciudad de México).

## Último pronóstico: 28/12 17:14 a 18:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.99 | 26-31 |
| 031 Hamburgo - Insurgentes | 33 / 33 | 0.00 | 0.97 | 28-33 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.84 | 29-33 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.77 | 24-28 |
| 086 Sullivan-Insurgentes | 10 / 15 | 0.00 | 0.68 | 9-15 |
| 085 Rosas Moreno - Sullivan | 2 / 11 | 0.59 | 0.03 | 1-7 |
| 260 Av. Juárez-Balderas | 13 / 19 | 0.00 | 0.46 | 12-19 |
| 256 Gómez Farías-Sadi Carnot | 2 / 21 | 0.46 | 0.00 | 1-9 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.43 | 0.00 | 1-8 |
| 048 Independencia - Azueta | 2 / 9 | 0.41 | 0.08 | 1-8 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 031 (33/33) a 041 (5/24)
2. Llevar **10 bicis** de 450 (31/31) a 256 (2/21)
3. Llevar **17 bicis** de 029 (31/33) a 263 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2970 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.106 |
| Persistencia | 0.169 | 0.090 |
| Persistencia 0/1 | 0.169 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
