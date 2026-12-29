# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 12:04 (hora de Ciudad de México).

## Último pronóstico: 29/12 12:03 a 13:03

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
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.01 | 0-5 |
| 020 Reforma- Río Támesis | 0 / 20 | 0.98 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 21-29 |
| 031 Hamburgo - Insurgentes | 37 / 37 | 0.00 | 0.98 | 32-37 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.76 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.73 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 3 / 16 | 0.46 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 3 / 14 | 0.37 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 4 / 19 | 0.34 | 0.00 | 0-7 |
| 119 Turín-Abraham González | 4 / 29 | 0.27 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 031 (37/37) a 048 (0/10)
2. Llevar **11 bicis** de 098 (30/30) a 041 (1/28)
3. Llevar **9 bicis** de 117 (28/31) a 020 (0/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3020 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
