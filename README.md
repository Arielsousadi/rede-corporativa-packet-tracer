# Projeto de Rede com Segmentação (ADMIN x TI)

## Descrição

Este projeto demonstra a criação de uma rede segmentada utilizando um roteador e switches, separando dois setores distintos:

* **REDE-ADM** → 192.168.0.0/24
* **REDE-TI** → 192.168.1.0/24

A comunicação entre as redes é feita por um roteador, garantindo organização, segurança e controle de tráfego.

---

## Objetivo

* Separar departamentos em redes diferentes
* Melhorar a segurança da informação
* Simular um ambiente corporativo real
* Praticar conceitos de roteamento e switching

---

## Topologia da Rede

```
<img width="766" height="323" alt="Projeto de Rede com Segmentação" src="https://github.com/user-attachments/assets/064c2366-7027-46fe-98ec-93ffb3b7f00d" />

```

---

## ⚙️ Componentes Utilizados

* 1 Roteador (Cisco 1941)
* 2 Switches (2960-24TT)
* 4 Laptops
* Cabos de rede (Copper Straight-Through)

---

## 🌐 Configuração de Rede

### 🔹 Interface do Roteador

```
interface g0/0
ip address 192.168.0.1 255.255.255.0
no shutdown

interface g0/1
ip address 192.168.1.1 255.255.255.0
no shutdown
```

---

### 🔹 Configuração dos Hosts

#### 🖥️ REDE-ADM

* IP: 192.168.0.X
* Gateway: 192.168.0.1

#### 💻 REDE-TI

* IP: 192.168.1.X
* Gateway: 192.168.1.1

---

## 🔄 Testes Realizados

* ✅ Ping entre dispositivos da mesma rede
* ✅ Ping entre redes diferentes (via roteador)
* ✅ Verificação de conectividade total

---


## 📷 Preview do Projeto

> Topologia criada no Cisco Packet Tracer com segmentação entre setores ADM e TI.

---

---

## 👨‍💻 Autor

**Ariel Sousa**
📧 [ariel.sousa@gmail.com](mailto:ariel.sousadev@gmail.com)
🔗 [www.linkedin.com/in/ariel-sousa-3265b03b5](http://www.linkedin.com/in/ariel-sousa-3265b03b5)

---


