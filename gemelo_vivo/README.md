# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 13:15 (hora de Ciudad de México).

## Último pronóstico: 29/12 13:15 a 14:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 29 / 29 | 0.00 | 0.98 | 24-29 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.98 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 1 / 34 | 0.85 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.83 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.76 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.69 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 3 / 10 | 0.41 | 0.01 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 2 / 29 | 0.30 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 28 / 32 | 0.00 | 0.29 | 25-32 |
| 270 De la República-Ponciano Arr | 4 / 31 | 0.28 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 098 (29/29) a 041 (1/28)
2. Llevar **8 bicis** de 029 (28/32) a 012 (0/15)
3. Llevar **14 bicis** de 031 (33/37) a 255 (1/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3025 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
