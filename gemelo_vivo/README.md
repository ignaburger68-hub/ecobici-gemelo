# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 17:33 (hora de Ciudad de México).

## Último pronóstico: 12/12 17:33 a 18:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.2 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.89** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 1.00 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 0 / 25 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.97 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 14 / 14 | 0.01 | 0.96 | 6-13 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.95 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.94 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 1 / 31 | 0.89 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 2 / 32 | 0.85 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.69 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 107-108 (42/59) a 041 (1/29)
2. Llevar **8 bicis** de 113 (14/14) a 450 (1/31)
3. Llevar **12 bicis** de 107-108 (42/59) a 115 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1833 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
