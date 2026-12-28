# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 09:51 (hora de Ciudad de México).

## Último pronóstico: 28/12 09:51 a 10:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 16 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.96 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.75 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.70 | 7-11 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.43 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 10 / 15 | 0.00 | 0.29 | 9-15 |
| 085 Rosas Moreno - Sullivan | 9 / 14 | 0.00 | 0.15 | 6-13 |
| 098 Emilio Dondé-Av. Balderas | 26 / 31 | 0.00 | 0.12 | 24-30 |
| 026 Reforma - Versalles | 8 / 15 | 0.00 | 0.09 | 7-14 |
| 450 Ramos Arizpe- Av México Teno | 4 / 29 | 0.08 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (9/11) a 086 (0/17)
2. Llevar **6 bicis** de 113 (10/15) a 008 (0/16)
3. Llevar **10 bicis** de 098 (26/31) a 256 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2939 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
