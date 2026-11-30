# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 15:28 (hora de Ciudad de México).

## Último pronóstico: 30/11 15:28 a 16:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 19 | 0.98 | 0.00 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 0 / 31 | 0.95 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 1 / 11 | 0.93 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 1 / 29 | 0.83 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 3 / 26 | 0.79 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 19 / 21 | 0.00 | 0.71 | 16-21 |
| 260 Av. Juárez-Balderas | 3 / 18 | 0.59 | 0.01 | 2-11 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.57 | 0.00 | 1-10 |
| 113 General Prim-Versalles | 9 / 13 | 0.01 | 0.56 | 7-13 |
| 112 Av. Morelos-Abraham González | 3 / 21 | 0.51 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 114 (19/21) a 026 (1/11)
2. Llevar **6 bicis** de 113 (9/13) a 010 (3/26)
3. Llevar **5 bicis** de 086 (9/17) a 020 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

977 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
