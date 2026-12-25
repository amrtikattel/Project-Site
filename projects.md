---
layout: portfolio
title: Projects
permalink: /projects/
---
# Hardware

## LED Arduino Based Watch

Designed and prototyped an Arduino-based LED watch with the goal of developing a functional, wearable timekeeping device. This project provided hands-on experience in circuit design, PCB development, breadboard prototyping, microcontroller integration, and soldering. It also allowed me to explore the challenges of integrating electronic components into a compact wearable device.

{% assign watch_image = '/assets/images/watch.jpeg' | relative_url %}
[![Watch]({{ watch_image }})]({{ watch_image }}){:target="_blank" rel="noopener noreferrer"}
Link: [Watch Project](https://github.com/amrtikattel/LED-Arduino-Based-Watch-Project){:target="_blank" rel="noopener noreferrer"}

---

# Software & Networking

## Cybersecurity Homelab

Developed a personal cybersecurity homelab to explore networking, system administration, and cybersecurity concepts in a controlled environment. The lab consists of multiple machines, including an Arch Linux host running a Parrot OS virtual machine, a Debian home server, and a personal laptop.

This project served as an environment for practical experimentation, allowing me to strengthen my understanding of cybersecurity tools, Linux systems, and network infrastructure.

Link: [Home Lab Project](https://github.com/amrtikattel/Cybersecurity-Home-Lab){:target="_blank" rel="noopener noreferrer"}

---

## Binary FSK Modem Simulation 
Developed a binary Frequency-Shift Keying (FSK) modem simulation using Python, NumPy, Matplotlib, and Jupyter Notebook. The project involved designing a transmitter that encoded UTF-8 text into 4 kHz and 7 kHz tones at a transmission rate of 50 bits per second. Implemented a dual matched-filter receiver to recover individual bits and reconstruct the original message. To evaluate the system's reliability, I conducted 700 noisy-channel trials, achieving a 97% message recovery rate at a signal-to-noise ratio of 14 dB. This project strengthened my understanding of digital modulation, signal processing, noise analysis, and communication system design.
{% assign fsk_mod = '/assets/images/fskmodulator.png' | relative_url %}
[![fsk_modulator]({{ fsk_mod}})]({{ fsk_mod}}){:target="_blank" rel="noopener noreferrer"}
Link: [FSK Mod](https://github.com/amrtikattel/fsk_mod){:target="_blank" rel="noopener noreferrer"}

---
