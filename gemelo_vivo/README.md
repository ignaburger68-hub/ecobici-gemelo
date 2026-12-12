# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 14:38 (hora de Ciudad de México).

## Último pronóstico: 12/12 14:38 a 15:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · lluvia 0.1 mm/h · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.85** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.901 | 0.896 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.98 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 10-15 |
| 115 Roma-Dinamarca | 0 / 25 | 0.97 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.97 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.79 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 3 / 31 | 0.50 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 13 / 15 | 0.00 | 0.44 | 9-15 |
| 260 Av. Juárez-Balderas | 18 / 21 | 0.00 | 0.42 | 12-21 |
| 012 Río Lerma - Villalongín | 3 / 15 | 0.39 | 0.00 | 0-6 |
| 116 Londres-Roma | 4 / 22 | 0.33 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (15/15) a 115 (0/25)
2. Llevar **8 bicis** de 260 (18/21) a 118 (0/18)
3. Llevar **6 bicis** de 026 (13/15) a 085 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1821 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
