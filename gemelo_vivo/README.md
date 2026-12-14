# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 10:26 (hora de Ciudad de México).

## Último pronóstico: 14/12 10:26 a 11:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.99 | 19-23 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 260 Av. Juárez-Balderas | 0 / 20 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.98 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.97 | 25-30 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.97 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.97 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.96 | 0.00 | 0-6 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.95 | 20-22 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.80 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 116 (21/22) a 041 (0/28)
2. Llevar **12 bicis** de 114 (23/23) a 260 (0/20)
3. Llevar **9 bicis** de 113 (15/15) a 256 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1945 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.096 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
