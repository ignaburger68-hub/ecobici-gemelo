# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 08:10 (hora de Ciudad de México).

## Último pronóstico: 06/12 08:10 a 09:10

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
| 003 Reforma - Insurgentes | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 15 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 25 | 0.97 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.89 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.77 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 17 | 0.44 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 3 / 11 | 0.30 | 0.00 | 0-5 |
| 116 Londres-Roma | 3 / 23 | 0.27 | 0.00 | 0-7 |
| 260 Av. Juárez-Balderas | 18 / 21 | 0.00 | 0.20 | 14-20 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (18/21) a 041 (1/30)
2. Llevar **13 bicis** de 259 (19/27) a 020 (0/22)
3. Llevar **8 bicis** de 107-108 (17/22) a 003 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1375 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
