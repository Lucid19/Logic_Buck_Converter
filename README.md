# Logic Buck-Converter 🚀
Designed to take 48V from a long tether and step-down to 5V using a LM76005RNPR. Capable of 25W (5V, 5A) Power Output, designed to power Motor Control Boards, Manipulator Logic and Network Switches with a safety margin ~1.5x nominal usage. 

A TVS diode is installed to protect from transient spikes caused by heavy inductive loads from Motor Regulators, as well as hardware sequencing with the enable pin which shuts-down Motor Regulators in-case of under-voltage sag on logic power-lines which could cause dangerous behaviour subsea.

## 📋 Features
* ⚡ Input Voltage: 3.3V - 65V (transient)
* 👷 TVS Diode - 400W Over-Current Protection
* 📟 Multiple Outputs JST - Can deliver up to 1A to each device
* 🔋 Bulk Capacitance - Supplies board during load spikes
* 📏 Size - 51x47mm

## 🔌 Pinout
* Power Output - J1-J8 - JST (max 1A draw)
* Hardware Sequencing - P2 - JST (With Signal Return)
* Power input - P1 - 3.3V to 60V (cont.)

## 📦 Key Components
* LM76005RNPR - Regulator
* SMAJ48A - TVS Diode
* S(B for horizontal)2B-PH-K-S(LF)(SN) - JST connectors

## estimated price (as of 29/11/26)
£12.35 (components) + £3.76-£6.78 (JLPCB) = £16.11-£19.13
---
*Created by Daumantas Dauksas - 2026*
