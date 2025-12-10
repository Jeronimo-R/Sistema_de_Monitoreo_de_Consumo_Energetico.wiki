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

<img width="1153" height="953" alt="image" src="https://github.com/user-attachments/assets/e4e60077-c4f2-4815-aa0e-68c9ead9eaec" />

* Placa

<img width="446" height="770" alt="image" src="https://github.com/user-attachments/assets/ca3a7e3a-193c-4881-96ce-9d1bc78a2a1a" />

* Vista 3D

<img width="508" height="860" alt="image" src="https://github.com/user-attachments/assets/68b227f6-3872-4b7e-b641-025c51654f5c" />
