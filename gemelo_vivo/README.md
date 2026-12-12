# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 09:23 (hora de Ciudad de México).

## Último pronóstico: 12/12 09:23 a 10:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 26 / 27 | 0.00 | 0.85 | 20-27 |
| 020 Reforma- Río Támesis | 2 / 23 | 0.76 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.62 | 9-17 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.59 | 9-15 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.56 | 14-19 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.53 | 0.00 | 0-11 |
| 260 Av. Juárez-Balderas | 3 / 21 | 0.36 | 0.00 | 1-10 |
| 450 Ramos Arizpe- Av México Teno | 4 / 29 | 0.34 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 3 / 10 | 0.33 | 0.04 | 0-7 |
| 119 Turín-Abraham González | 26 / 28 | 0.00 | 0.31 | 19-27 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 010 (26/27) a 020 (2/23)
2. Llevar **10 bicis** de 118 (17/19) a 041 (4/30)
3. Llevar **5 bicis** de 008 (16/17) a 260 (3/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1799 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
