# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 09:07 (hora de Ciudad de México).

## Último pronóstico: 05/12 09:07 a 10:07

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
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.98 | 27-31 |
| 107-108 Tolsa-Balderas | 23 / 23 | 0.00 | 0.97 | 17-23 |
| 048 Independencia - Azueta | 7 / 11 | 0.00 | 0.41 | 5-11 |
| 008 Reforma - General Prim | 2 / 17 | 0.39 | 0.00 | 0-7 |
| 003 Reforma - Insurgentes | 2 / 31 | 0.29 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 12 / 17 | 0.00 | 0.26 | 10-17 |
| 112 Av. Morelos-Abraham González | 3 / 21 | 0.23 | 0.00 | 1-9 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.20 | 0.00 | 3-17 |
| 085 Rosas Moreno - Sullivan | 4 / 15 | 0.20 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 11 / 15 | 0.00 | 0.17 | 8-14 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 450 (31/31) a 008 (2/17)
2. Llevar **7 bicis** de 107-108 (23/23) a 112 (3/21)
3. Llevar **4 bicis** de 048 (7/11) a 085 (4/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1307 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
