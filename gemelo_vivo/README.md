# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 13:24 (hora de Ciudad de México).

## Último pronóstico: 06/12 13:24 a 14:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.6 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 26-30 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.98 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 0 / 24 | 0.98 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.98 | 5-11 |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.97 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 0 / 15 | 0.97 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 0 / 26 | 0.97 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 0 / 22 | 0.96 | 0.00 | 0-7 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.96 | 14-21 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 098 (30/30) a 010 (0/26)
2. Llevar **9 bicis** de 260 (21/21) a 086 (0/16)
3. Llevar **6 bicis** de 048 (11/11) a 003 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1397 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
