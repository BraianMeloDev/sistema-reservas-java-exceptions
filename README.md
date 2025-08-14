# 🏨 Sistema de Reservas de Quartos em Java

## 📌 Sobre o Projeto

Este projeto é uma **aplicação de console em Java** desenvolvida como parte do meu aprendizado em **Programação Orientada a Objetos (POO)**, **tratamento de exceções** e **boas práticas de modelagem de classes**.

O sistema permite realizar **reservas de quartos**, garantindo que as **regras de negócio** sejam respeitadas, como:
- A data de check-out deve ser posterior à data de check-in.
- Não é possível atualizar a reserva com datas passadas.
- Tratamento de erros de formato de data e regras de domínio.

---

## 🎯 Objetivos de Aprendizado

Com este projeto, busquei aprimorar conhecimentos em:
- **Encapsulamento** e organização de código em pacotes.
- **Uso de exceções personalizadas** (`DomainException`) para regras de negócio.
- **Validação de dados** e uso de `SimpleDateFormat` para trabalhar com datas.
- **Cálculo de duração** de estadia usando `TimeUnit`.
- Estruturação de um projeto Java de forma profissional.

---

## 🗂 Estrutura do Projeto

src/
├── application/
│   └── Program.java          # Classe principal com a execução do programa
├── model/
│   ├── entities/
│   │   └── Reservation.java  # Lógica da reserva e validações
│   └── exceptions/
│       └── DomainException.java  # Exceção personalizada para regras de negócio
