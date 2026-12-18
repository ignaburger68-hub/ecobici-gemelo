# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 12:57 (hora de Ciudad de México).

## Último pronóstico: 18/12 12:57 a 13:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.97 | 10-14 |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.97 | 0.00 | 0-5 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.79 | 18-23 |
| 450 Ramos Arizpe- Av México Teno | 1 / 30 | 0.78 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 18 / 20 | 0.00 | 0.68 | 15-20 |
| 113 General Prim-Versalles | 10 / 13 | 0.00 | 0.67 | 9-13 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.65 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 2 / 18 | 0.63 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 098 (30/30) a 086 (0/16)
2. Llevar **12 bicis** de 116 (22/23) a 041 (3/30)
3. Llevar **6 bicis** de 026 (14/14) a 085 (0/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2241 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.193 | 0.106 |
| Persistencia | 0.190 | 0.096 |
| Persistencia 0/1 | 0.190 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
