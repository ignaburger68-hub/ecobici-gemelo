# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 19:44 (hora de Ciudad de México).

## Último pronóstico: 30/11 19:44 a 20:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.76** y las **devoluciones por 0.81** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 17-20 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.98 | 28-34 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.97 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 15 / 16 | 0.00 | 0.89 | 10-16 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.85 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 1 / 28 | 0.80 | 0.00 | 0-6 |
| 107-108 Tolsa-Balderas | 52 / 55 | 0.00 | 0.72 | 49-55 |
| 113 General Prim-Versalles | 1 / 13 | 0.70 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 1 / 31 | 0.69 | 0.00 | 1-11 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 260 (20/20) a 118 (1/18)
2. Llevar **18 bicis** de 555 (34/34) a 003 (1/28)
3. Llevar **11 bicis** de 450 (30/30) a 114 (2/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

995 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.111 | 0.035 |
| Sin resincronizar | 0.237 | 0.082 |
| Persistencia | 0.240 | 0.059 |
| Persistencia 0/1 | 0.240 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
