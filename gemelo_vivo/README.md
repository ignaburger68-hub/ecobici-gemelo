# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 09:24 (hora de Ciudad de México).

## Último pronóstico: 18/12 09:24 a 10:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 1.00 | 19-22 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 1.00 | 11-13 |
| 086 Sullivan-Insurgentes | 0 / 16 | 1.00 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.94 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.87 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 4 / 31 | 0.61 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 2 / 30 | 0.52 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 12 / 15 | 0.00 | 0.49 | 9-15 |
| 260 Av. Juárez-Balderas | 3 / 21 | 0.46 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 3 / 13 | 0.41 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 114 (22/22) a 086 (0/16)
2. Llevar **10 bicis** de 113 (13/13) a 256 (1/23)
3. Llevar **6 bicis** de 008 (12/15) a 020 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2226 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.194 | 0.106 |
| Persistencia | 0.191 | 0.096 |
| Persistencia 0/1 | 0.191 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
