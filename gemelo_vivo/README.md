# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 22:04 (hora de Ciudad de México).

## Último pronóstico: 12/12 22:04 a 23:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 13-15 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.74 | 12-15 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.66 | 7-10 |
| 115 Roma-Dinamarca | 1 / 25 | 0.65 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 14 | 0.64 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.30 | 0.00 | 0-4 |
| 116 Londres-Roma | 19 / 21 | 0.00 | 0.20 | 14-20 |
| 114 Lucerna-Abraham González | 21 / 23 | 0.00 | 0.19 | 20-23 |
| 450 Ramos Arizpe- Av México Teno | 3 / 31 | 0.11 | 0.00 | 1-6 |
| 008 Reforma - General Prim | 13 / 17 | 0.00 | 0.07 | 10-15 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (15/15) a 115 (1/25)
2. Llevar **7 bicis** de 086 (14/15) a 026 (1/14)
3. Llevar **4 bicis** de 048 (9/10) a 085 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1852 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
