# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 18:09 (hora de Ciudad de México).

## Último pronóstico: 16/12 18:09 a 19:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 17-21 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.96 | 13-20 |
| 029 Reforma - Bucareli | 30 / 33 | 0.00 | 0.90 | 30-33 |
| 450 Ramos Arizpe- Av México Teno | 17 / 25 | 0.00 | 0.79 | 22-25 |
| 115 Roma-Dinamarca | 4 / 21 | 0.77 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 5 / 11 | 0.68 | 0.01 | 0-6 |
| 119 Turín-Abraham González | 27 / 29 | 0.00 | 0.67 | 20-29 |
| 118 Liverpool-Dinamarca | 15 / 16 | 0.01 | 0.65 | 7-16 |
| 026 Reforma - Versalles | 3 / 15 | 0.62 | 0.01 | 1-9 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 260 (21/21) a 115 (4/21)
2. Llevar **14 bicis** de 029 (30/33) a 117 (16/31)
3. Llevar **10 bicis** de 450 (17/25) a 008 (3/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2119 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.197 | 0.094 |
| Persistencia 0/1 | 0.197 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
