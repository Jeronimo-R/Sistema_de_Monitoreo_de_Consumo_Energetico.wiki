# Componentes a usar

## Pzem004T-V3 100A
Modulo de medición de energía eléctrica, mide:
* Voltaje (V)
* Corriente (A)
* Potencia (W)
* Energía consumida (kW/kWh)
* Frecuencia (Hz)
* Factor de potencia (Pf)

Se conecta a la red AC para medir el voltaje y mediante una pinza para medir la corriente de forma segura, posteriormente envía los datos mediante los pines TX y RX al Esp32

<img width="987" height="577" alt="image" src="https://github.com/user-attachments/assets/e917eb1e-b3bb-49a1-8756-57d5498919ee" />

## Esp32 Dev board
Microcontrolador usado para leer sensores, controlar dispositivos y conexión wifi

<img width="727" height="508" alt="ESP32-Pinout" src="https://github.com/user-attachments/assets/241c69a3-6faa-416d-8582-0b976a197fe7" />

## Pantalla OLED de 0.96″

Modulo de pantalla OLED de 7 pines, muestra gráficamente los datos medidos por el PZEM004T

<img width="172" height="161" alt="Oled 0 96 SPI" src="https://github.com/user-attachments/assets/264a985e-7c68-43b9-a7c9-dd02fdded077" />

## Pulsadores

Tres (3) pulsadores de 4 pines para cambiar entre los menús de la pantalla

<img width="778" height="478" alt="image" src="https://github.com/user-attachments/assets/e8961e91-b777-45a5-a3da-807a3a4e5b81" />


# Esquemas/Bocetos

Boceto preliminar del circuito (se ve un relé, aunque finalmente no fue implementado)

![cc89087a-2b43-4213-99e2-a1991b80f570](https://github.com/user-attachments/assets/ef144b27-8b4a-4aaa-932f-b0be21a8e640)

## Diseño PCB

* Esquema

<img width="1130" height="887" alt="image" src="https://github.com/user-attachments/assets/96255a5d-21c5-4730-837f-08c0f10eb85b" />

* Placa

<img width="970" height="777" alt="image" src="https://github.com/user-attachments/assets/0a60e3ce-7958-48c9-97e6-09463dd11d98" />

* Vista 3D

_Front_

<img width="563" height="902" alt="image" src="https://github.com/user-attachments/assets/47c46545-23ac-449c-b16d-363e5890e8fe" />


_Bottom_

<img width="549" height="907" alt="image" src="https://github.com/user-attachments/assets/52586473-5f96-4100-b926-bc004b04b1b1" />

