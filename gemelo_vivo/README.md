# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 13:44 (hora de Ciudad de México).

## Último pronóstico: 21/12 13:44 a 14:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.1 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 1.00 | 7-12 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.98 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 0 / 26 | 0.98 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 0 / 10 | 0.97 | 0.03 | 0-6 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.97 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.66 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 2 / 35 | 0.58 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 3 / 30 | 0.58 | 0.00 | 0-8 |
| 450 Ramos Arizpe- Av México Teno | 1 / 29 | 0.58 | 0.00 | 1-8 |
| 012 Río Lerma - Villalongín | 4 / 12 | 0.53 | 0.01 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (12/12) a 010 (0/26)
2. Llevar **7 bicis** de 116 (16/23) a 086 (0/15)
3. Llevar **13 bicis** de 107-108 (27/57) a 003 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2458 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.096 |
| Persistencia 0/1 | 0.187 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
