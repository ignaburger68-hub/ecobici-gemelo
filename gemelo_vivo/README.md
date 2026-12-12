# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 08:41 (hora de Ciudad de México).

## Último pronóstico: 12/12 08:40 a 09:40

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
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.99 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 1 / 9 | 0.84 | 0.01 | 0-4 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.72 | 11-17 |
| 020 Reforma- Río Támesis | 4 / 23 | 0.49 | 0.00 | 0-8 |
| 260 Av. Juárez-Balderas | 4 / 18 | 0.37 | 0.00 | 0-8 |
| 086 Sullivan-Insurgentes | 4 / 15 | 0.32 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.30 | 0.00 | 0-6 |
| 107-108 Tolsa-Balderas | 57 / 59 | 0.00 | 0.27 | 50-57 |
| 031 Hamburgo - Insurgentes | 4 / 37 | 0.26 | 0.00 | 0-9 |
| 450 Ramos Arizpe- Av México Teno | 6 / 30 | 0.25 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 008 (16/17) a 041 (0/29)
2. Llevar **4 bicis** de 118 (15/19) a 048 (1/9)
3. Llevar **9 bicis** de 010 (21/27) a 020 (4/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1796 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
