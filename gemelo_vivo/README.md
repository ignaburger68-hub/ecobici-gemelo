# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 09:21 (hora de Ciudad de México).

## Último pronóstico: 05/12 09:21 a 10:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.1 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.99 | 27-31 |
| 003 Reforma - Insurgentes | 1 / 31 | 0.59 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 2 / 17 | 0.44 | 0.00 | 1-7 |
| 112 Av. Morelos-Abraham González | 2 / 20 | 0.37 | 0.00 | 0-8 |
| 085 Rosas Moreno - Sullivan | 3 / 15 | 0.32 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 5 / 10 | 0.03 | 0.30 | 4-10 |
| 107-108 Tolsa-Balderas | 20 / 23 | 0.00 | 0.29 | 16-23 |
| 555 Ribera de San Cosme - Insurg | 26 / 35 | 0.00 | 0.23 | 25-35 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.21 | 0.01 | 4-19 |
| 086 Sullivan-Insurgentes | 11 / 17 | 0.00 | 0.20 | 9-17 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 450 (31/31) a 003 (1/31)
2. Llevar **6 bicis** de 555 (26/35) a 008 (2/17)
3. Llevar **7 bicis** de 107-108 (20/23) a 112 (2/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1308 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
