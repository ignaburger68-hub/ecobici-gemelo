# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 09:38 (hora de Ciudad de México).

## Último pronóstico: 18/12 09:38 a 10:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.5 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 1.00 | 11-13 |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 1.00 | 20-22 |
| 086 Sullivan-Insurgentes | 0 / 16 | 1.00 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.98 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 1 / 30 | 0.73 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 4 / 30 | 0.52 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 4 / 31 | 0.52 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 3 / 12 | 0.42 | 0.01 | 0-6 |
| 048 Independencia - Azueta | 8 / 11 | 0.01 | 0.40 | 5-11 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 114 (22/22) a 086 (0/16)
2. Llevar **10 bicis** de 113 (13/13) a 256 (0/23)
3. Llevar **10 bicis** de 098 (26/30) a 020 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2227 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
