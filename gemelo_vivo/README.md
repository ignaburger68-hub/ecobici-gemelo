# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 10:34 (hora de Ciudad de México).

## Último pronóstico: 06/12 10:33 a 11:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.8 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 26-30 |
| 008 Reforma - General Prim | 0 / 16 | 0.98 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 0 / 36 | 0.97 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 1 / 15 | 0.83 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.78 | 0.00 | 1-12 |
| 003 Reforma - Insurgentes | 1 / 29 | 0.74 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.73 | 14-21 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.71 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 1 / 11 | 0.66 | 0.01 | 0-6 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.62 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 098 (30/30) a 041 (2/29)
2. Llevar **10 bicis** de 260 (19/21) a 031 (0/36)
3. Llevar **10 bicis** de 259 (20/27) a 020 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1385 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
