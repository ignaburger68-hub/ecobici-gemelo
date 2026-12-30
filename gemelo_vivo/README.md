# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 10:24 (hora de Ciudad de México).

## Último pronóstico: 30/12 10:24 a 11:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 13 / 13 | 0.00 | 0.98 | 8-13 |
| 048 Independencia - Azueta | 0 / 10 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.73 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.69 | 9-15 |
| 026 Reforma - Versalles | 1 / 15 | 0.65 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 2 / 20 | 0.49 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 3 / 21 | 0.43 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 15 / 18 | 0.00 | 0.37 | 12-18 |
| 119 Turín-Abraham González | 3 / 28 | 0.34 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 30 / 35 | 0.00 | 0.29 | 28-35 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 085 (13/13) a 048 (0/10)
2. Llevar **6 bicis** de 113 (14/15) a 086 (1/17)
3. Llevar **7 bicis** de 031 (30/35) a 026 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3084 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.176 | 0.107 |
| Persistencia | 0.165 | 0.090 |
| Persistencia 0/1 | 0.165 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
