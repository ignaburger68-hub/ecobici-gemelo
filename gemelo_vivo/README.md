# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 21:44 (hora de Ciudad de México).

## Último pronóstico: 05/12 21:44 a 22:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.7 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 35 / 35 | 0.00 | 0.99 | 33-35 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 18-21 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.50 | 27-31 |
| 048 Independencia - Azueta | 8 / 11 | 0.00 | 0.26 | 6-11 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.24 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.23 | 0.00 | 1-11 |
| 098 Emilio Dondé-Av. Balderas | 26 / 30 | 0.00 | 0.20 | 25-30 |
| 085 Rosas Moreno - Sullivan | 11 / 15 | 0.00 | 0.13 | 10-15 |
| 008 Reforma - General Prim | 3 / 17 | 0.13 | 0.00 | 1-8 |
| 026 Reforma - Versalles | 3 / 15 | 0.10 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (35/35) a 041 (3/31)
2. Llevar **11 bicis** de 260 (21/21) a 256 (2/22)
3. Llevar **5 bicis** de 117 (29/31) a 008 (3/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1360 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
