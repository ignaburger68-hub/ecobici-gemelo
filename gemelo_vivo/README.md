# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 18:53 (hora de Ciudad de México).

## Último pronóstico: 22/12 18:53 a 19:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 1.00 | 29-32 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 1.00 | 7-9 |
| 270 De la República-Ponciano Arr | 28 / 28 | 0.00 | 1.00 | 25-28 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 18-21 |
| 118 Liverpool-Dinamarca | 1 / 17 | 0.85 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 25 / 26 | 0.00 | 0.75 | 16-26 |
| 450 Ramos Arizpe- Av México Teno | 21 / 29 | 0.00 | 0.74 | 24-29 |
| 113 General Prim-Versalles | 4 / 13 | 0.72 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 1 / 12 | 0.69 | 0.01 | 0-7 |
| 031 Hamburgo - Insurgentes | 33 / 35 | 0.00 | 0.65 | 25-34 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (32/32) a 118 (1/17)
2. Llevar **18 bicis** de 270 (28/28) a 255 (1/33)
3. Llevar **14 bicis** de 260 (21/21) a 020 (3/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2550 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.096 |
| Persistencia 0/1 | 0.184 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
