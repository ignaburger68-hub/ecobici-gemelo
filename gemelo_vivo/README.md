# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 07:56 (hora de Ciudad de México).

## Último pronóstico: 06/12 07:55 a 08:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.9 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 003 Reforma - Insurgentes | 0 / 29 | 1.00 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 0 / 22 | 1.00 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 0 / 15 | 0.97 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.80 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 25 | 0.69 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 17 | 0.54 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.46 | 0.00 | 0-6 |
| 116 Londres-Roma | 3 / 23 | 0.37 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.34 | 15-21 |
| 048 Independencia - Azueta | 3 / 11 | 0.30 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (19/21) a 020 (0/22)
2. Llevar **8 bicis** de 270 (23/32) a 003 (0/29)
3. Llevar **8 bicis** de 107-108 (17/22) a 086 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1374 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
