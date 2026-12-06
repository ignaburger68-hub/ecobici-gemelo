# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 14:21 (hora de Ciudad de México).

## Último pronóstico: 06/12 14:21 a 15:21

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
| 003 Reforma - Insurgentes | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 27 | 0.99 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 24 | 0.98 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.97 | 13-21 |
| 041 Reforma - Av. de la Repúblic | 29 / 29 | 0.00 | 0.95 | 18-28 |
| 026 Reforma - Versalles | 1 / 15 | 0.83 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.81 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 260 (21/21) a 010 (0/27)
2. Llevar **12 bicis** de 041 (29/29) a 003 (0/29)
3. Llevar **14 bicis** de 029 (30/32) a 020 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1401 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
