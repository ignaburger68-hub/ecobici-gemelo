# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 06:37 (hora de Ciudad de México).

## Último pronóstico: 11/12 06:37 a 07:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.7 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 22 | 1.00 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 0 / 13 | 1.00 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 10 | 0.99 | 0.01 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.99 | 23-28 |
| 031 Hamburgo - Insurgentes | 0 / 31 | 0.98 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.61 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 10 / 12 | 0.00 | 0.59 | 8-12 |
| 115 Roma-Dinamarca | 1 / 22 | 0.44 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.40 | 8-14 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 450 (28/28) a 086 (0/10)
2. Llevar **6 bicis** de 012 (10/12) a 114 (0/22)
3. Llevar **7 bicis** de 010 (15/25) a 020 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1728 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.047 |
| Sin resincronizar | 0.208 | 0.096 |
| Persistencia | 0.205 | 0.087 |
| Persistencia 0/1 | 0.205 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
