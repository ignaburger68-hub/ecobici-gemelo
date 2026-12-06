# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 14:07 (hora de Ciudad de México).

## Último pronóstico: 06/12 14:06 a 15:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.4 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 003 Reforma - Insurgentes | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 0 / 29 | 0.98 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 21 | 0.98 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.98 | 14-21 |
| 115 Roma-Dinamarca | 0 / 24 | 0.98 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 0 / 27 | 0.98 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.97 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.96 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 11 / 11 | 0.03 | 0.96 | 4-11 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 260 (21/21) a 010 (0/27)
2. Llevar **16 bicis** de 098 (29/30) a 003 (0/29)
3. Llevar **19 bicis** de 029 (30/32) a 031 (1/36)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1400 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
