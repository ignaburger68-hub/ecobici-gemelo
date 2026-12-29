# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 11:21 (hora de Ciudad de México).

## Último pronóstico: 29/12 11:21 a 12:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 031 Hamburgo - Insurgentes | 37 / 37 | 0.00 | 0.99 | 32-37 |
| 048 Independencia - Azueta | 0 / 10 | 0.98 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.53 | 25-31 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.49 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 5 / 28 | 0.23 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 3 / 17 | 0.23 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 5 / 27 | 0.16 | 0.00 | 1-8 |
| 260 Av. Juárez-Balderas | 4 / 21 | 0.13 | 0.00 | 1-8 |
| 450 Ramos Arizpe- Av México Teno | 3 / 31 | 0.13 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 031 (37/37) a 048 (0/10)
2. Llevar **8 bicis** de 098 (30/30) a 086 (2/17)
3. Llevar **10 bicis** de 117 (29/31) a 041 (5/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3017 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
