# Mechatronic Rover Stack

Repository dedicato alla progettazione e all'integrazione meccatronica di un rover a guida differenziale, dall'elettronica di potenza al controllo firmware e ROS 2.

## Architettura del Progetto
* **1_hardware:** Schemi elettrici del driver motori (Ponte H, BJT, Diodi flyback).
* **2_firmware:** Algoritmi di controllo motore in C/C++ (PWM, lettura Encoder, regolazione PID).
* **3_software_ros2:** Nodo ROS 2 per la cinematica differenziale (`/cmd_vel` -> `/odom`).
