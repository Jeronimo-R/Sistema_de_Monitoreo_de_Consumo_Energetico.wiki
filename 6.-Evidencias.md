# Desarrollo del prototipo

1. Primera conexión y prueba de hardware (usando un sensor genérico de corriente)

![Avance_0](https://github.com/user-attachments/assets/58783d53-60ff-4503-af0c-172eb7393450)


2. Conexión de un modulo LDC 16x2, debido a fallos de conexión con el modulo OLED, primer código preliminar realizado en Micropython

![Avance_1](https://github.com/user-attachments/assets/01c3452d-bf23-4d2f-9bf6-4ddb0cbf3343)


3. Gran avance en relación al prototipo final, se implemento el PZEM004T-V3 100A y se cambio el modulo LCD por el modulo OLED, se realizaron pruebas conectando el PZEM a la corriente alternar pero sin la implementación de la pinza, ni carga a medir. Correcto funcionamiento del circuito y mediciones dentro de los rangos esperados (120V-60Hz)

![Avance_2](https://github.com/user-attachments/assets/45c095c4-bae8-4038-a6fc-b31f79985f6f)

4. Primeras pruebas con carga e implementación de la pinza para la medición de corriente, se probo una lampara de 5W y se corroboro la medición, la cual esta dentro del rango esperado, implementación y cambio del código a C++ usando Arduino IDE por facilidad con las bibliotecas necesarias, agregando menús de simulación con la carga actual en la pantalla

![Avance_3](https://github.com/user-attachments/assets/44d1b1c6-2f46-4d30-9d5f-3e6ed9f080ba)

* (Menú del costo con la carga actual, se actualiza cada 3 seg y añade 30 min a la simulación, los costos se calculan teniendo en cuenta el kWh en Bogotá y los costos de cada estrato publicados por la empresa Enel Nov-2025)

![Avance_3 1](https://github.com/user-attachments/assets/d9d772ec-0a17-45e2-aa5b-d2c1efb2bbd5)
