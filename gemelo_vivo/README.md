# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 11:35 (hora de Ciudad de México).

## Último pronóstico: 29/12 11:35 a 12:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 26-30 |
| 048 Independencia - Azueta | 1 / 10 | 0.82 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.65 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 3 / 31 | 0.55 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 4 / 28 | 0.48 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 3 / 26 | 0.45 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 33 / 36 | 0.00 | 0.40 | 28-36 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.40 | 25-31 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.35 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 2 / 29 | 0.31 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 098 (30/30) a 048 (1/10)
2. Llevar **8 bicis** de 031 (33/36) a 086 (2/17)
3. Llevar **9 bicis** de 117 (29/31) a 270 (3/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3018 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
