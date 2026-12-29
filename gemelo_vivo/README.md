# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 10:51 (hora de Ciudad de México).

## Último pronóstico: 29/12 10:51 a 11:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.78** y las **devoluciones por 0.83** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.88 | 27-31 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.80 | 27-30 |
| 260 Av. Juárez-Balderas | 1 / 21 | 0.61 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.59 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 32 / 37 | 0.00 | 0.31 | 30-37 |
| 119 Turín-Abraham González | 3 / 28 | 0.23 | 0.00 | 1-8 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.21 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 3 / 22 | 0.19 | 0.00 | 1-7 |
| 048 Independencia - Azueta | 4 / 11 | 0.16 | 0.03 | 1-8 |
| 020 Reforma- Río Támesis | 3 / 22 | 0.13 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 117 (30/31) a 260 (1/21)
2. Llevar **8 bicis** de 098 (29/30) a 450 (1/31)
3. Llevar **9 bicis** de 031 (32/37) a 119 (3/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3015 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.178 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
