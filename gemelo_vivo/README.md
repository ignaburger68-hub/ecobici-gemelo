# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 08:55 (hora de Ciudad de México).

## Último pronóstico: 12/12 08:55 a 09:55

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
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.99 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 1 / 9 | 0.83 | 0.01 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.66 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 25 / 27 | 0.00 | 0.65 | 19-27 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.63 | 9-16 |
| 020 Reforma- Río Támesis | 4 / 23 | 0.61 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 5 / 30 | 0.38 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.33 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.26 | 7-14 |
| 260 Av. Juárez-Balderas | 5 / 19 | 0.24 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 010 (25/27) a 041 (0/29)
2. Llevar **8 bicis** de 008 (16/17) a 020 (4/23)
3. Llevar **4 bicis** de 113 (12/15) a 048 (1/9)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1797 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
