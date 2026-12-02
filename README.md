# Sistema de Streaming Distribuído

**Simulação de uma arquitetura de streaming utilizando conceitos de Sistemas Distribuídos, comunicação TCP/IP, balanceamento de carga, escalabilidade horizontal e autenticação.**

## 🇧🇷 Português

### 1. Sobre o projeto

Este projeto consiste no desenvolvimento de uma simulação de uma plataforma de streaming baseada no modelo de sistemas distribuídos. O objetivo é demonstrar como diferentes processos independentes podem trabalhar de forma integrada para atender múltiplas requisições, distribuir a carga de processamento e ampliar a capacidade do sistema conforme o aumento da demanda.

A implementação foi desenvolvida em Python, utilizando processos independentes, comunicação TCP/IP e mecanismos de monitoramento e gerenciamento de servidores.

### 2. Objetivos

- Simular uma arquitetura de streaming distribuído.
- Implementar comunicação entre processos por meio de TCP/IP.
- Distribuir requisições utilizando um balanceador de carga.
- Implementar escalabilidade horizontal com criação de novas instâncias.
- Monitorar a disponibilidade dos servidores.
- Simular falhas de instâncias.
- Implementar autenticação por tokens assinados com HMAC-SHA256.

### 3. Arquitetura do sistema

A arquitetura é composta por clientes simulados, um balanceador de carga e múltiplos servidores independentes.

Cada servidor é executado em um processo separado e disponibiliza uma porta TCP específica. O balanceador distribui as requisições entre as instâncias disponíveis, enquanto o módulo de monitoramento acompanha o estado dos processos.

Quando ocorre um aumento na demanda, o mecanismo de autoscaling permite adicionar novas instâncias, ampliando a capacidade de atendimento do sistema.

### 4. Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Linguagem principal do projeto |
| Multiprocessing | Execução de servidores em processos independentes |
| TCP/IP | Comunicação entre clientes e servidores |
| Asyncio | Gerenciamento assíncrono de operações |
| HMAC-SHA256 | Assinatura e validação dos tokens |
| Base64 | Codificação dos dados dos tokens |
| JSON | Estruturação das mensagens e informações |
| Threading / concorrência | Apoio à execução de operações simultâneas, quando utilizado nos testes |

### 5. Funcionalidades implementadas

**Balanceamento de carga:** distribuição das requisições entre os servidores disponíveis.

**Escalabilidade horizontal:** criação de novas instâncias para ampliar a capacidade de processamento diante do aumento da demanda.

**Monitoramento:** acompanhamento do estado dos processos, identificando servidores ativos e inativos.

**Tolerância a falhas:** simulação do encerramento de servidores para observar os impactos na disponibilidade do sistema.

**Autenticação:** utilização de tokens assinados com HMAC-SHA256, com verificação da assinatura e do prazo de validade.

**Controle de instâncias:** gerenciamento da quantidade de servidores ativos e respeito ao limite máximo configurado.

### 6. Cenários de teste

O sistema foi submetido a cinco cenários para avaliar seu comportamento em diferentes condições:

| Cenário | Descrição |
|---|---|
| 1. Tráfego normal | Simulação de múltiplas requisições simultâneas. |
| 2. Falha de servidor | Encerramento de uma instância e avaliação do atendimento das requisições. |
| 3. Pico de demanda | Aumento do volume de requisições e acionamento do autoscaling. |
| 4. Escalabilidade horizontal | Ampliação da infraestrutura por meio da criação de novas instâncias. |
| 5. Autenticação | Verificação de tokens válidos, inválidos e expirados. |

### 7. Como executar

A implementação pode ser executada no Google Colab.

1. Abra um novo notebook no Google Colab.
2. Copie o código do projeto para o notebook, respeitando a divisão das células.
3. Execute as células na seguinte ordem:

   - Célula 1: configurações e mecanismos de autenticação.
   - Célula 2: implementação dos servidores e comunicação TCP/IP.
   - Célula 3: gerenciamento dos processos e inicialização das instâncias.
   - Células 4 a 6: componentes auxiliares e cenários de execução.
   - Célula 7: execução dos testes e apresentação dos resultados.

4. Aguarde a inicialização dos servidores.
5. Execute os cenários de teste e acompanhe os registros apresentados.

**Importante:** antes de realizar uma nova execução completa, reinicie a sessão do Google Colab para encerrar os processos da execução anterior.

### 8. Segurança

A segurança foi implementada por meio de tokens assinados com HMAC-SHA256. O mecanismo verifica a integridade da assinatura e a validade temporal das credenciais, rejeitando requisições com tokens inválidos ou expirados.

A implementação não utiliza JWT, RBAC ou comunicação criptografada por TLS.

### 9. Limitações do projeto

- Os servidores são processos independentes executados na mesma máquina virtual do Google Colab.
- A comunicação TCP/IP ocorre localmente, utilizando o endereço 127.0.0.1.
- O processamento de streaming é simulado, não havendo transmissão real de arquivos de vídeo.
- O monitoramento e o autoscaling são realizados por mecanismos desenvolvidos em Python.
- A implementação possui finalidade acadêmica e demonstrativa, não representando uma infraestrutura pronta para produção.

### 10. Considerações finais

O projeto demonstra a aplicação prática de conceitos fundamentais de Sistemas Distribuídos, permitindo observar o funcionamento da comunicação entre processos, balanceamento de carga, escalabilidade horizontal, monitoramento, simulação de falhas e autenticação.

A implementação proporciona uma base para estudos e futuras melhorias em arquiteturas distribuídas voltadas a plataformas de streaming.

---

## 🇺🇸 English

# Distributed Streaming System

**Simulation of a streaming architecture using Distributed Systems concepts, TCP/IP communication, load balancing, horizontal scaling, and authentication.**

### 1. Project Overview

This project consists of a simulation of a streaming platform based on the distributed systems model. Its main goal is to demonstrate how independent processes can work together to handle multiple requests, distribute processing workloads, and expand system capacity as demand increases.

The implementation was developed in Python, using independent processes, TCP/IP communication, and server monitoring and management mechanisms.

### 2. Objectives

- Simulate a distributed streaming architecture.
- Implement inter-process communication using TCP/IP.
- Distribute requests through a load balancer.
- Implement horizontal scaling by creating new server instances.
- Monitor server availability.
- Simulate server failures.
- Implement authentication using HMAC-SHA256 signed tokens.

### 3. System Architecture

The architecture consists of simulated clients, a load balancer, and multiple independent servers.

Each server runs as a separate process and listens on a specific TCP port. The load balancer distributes requests among available instances, while the monitoring module tracks process availability.

When demand increases, the autoscaling mechanism allows new instances to be created, expanding the system's processing capacity.

### 4. Technologies

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Multiprocessing | Independent server processes |
| TCP/IP | Client-server communication |
| Asyncio | Asynchronous operation management |
| HMAC-SHA256 | Token signing and validation |
| Base64 | Token data encoding |
| JSON | Message and data representation |
| Threading / concurrency | Support for concurrent operations, where used in testing |

### 5. Implemented Features

- **Load balancing:** distributes requests among available servers.
- **Horizontal scaling:** creates new instances when demand increases.
- **Monitoring:** tracks active and inactive server processes.
- **Fault simulation:** simulates server shutdowns to evaluate availability.
- **Authentication:** validates HMAC-SHA256 signed tokens and expiration times.
- **Instance management:** controls the number of active server instances.

### 6. Test Scenarios

The system was evaluated through five scenarios:

| Scenario | Description |
|---|---|
| 1. Normal traffic | Simulation of multiple simultaneous requests. |
| 2. Server failure | Shutdown of one instance and evaluation of request handling. |
| 3. Demand spike | Increased request volume and autoscaling activation. |
| 4. Horizontal scaling | Infrastructure expansion through new instances. |
| 5. Authentication | Validation of valid, invalid, and expired tokens. |

### 7. How to Run

The project can be executed using Google Colab.

1. Open a new Google Colab notebook.
2. Copy the project code into the notebook, keeping the original cell organization.
3. Execute the cells sequentially, from Cell 1 to Cell 7.
4. Wait for the servers to initialize.
5. Run the test scenarios and inspect the execution logs.

**Important:** restart the Google Colab runtime before running the complete simulation again to ensure that previous server processes are terminated.

### 8. Security

Security is implemented through HMAC-SHA256 signed tokens. The authentication mechanism checks token integrity and expiration, rejecting invalid or expired credentials.

The implementation does not include JWT, role-based access control (RBAC), or TLS-encrypted communication.

### 9. Project Limitations

- Independent server processes run on the same Google Colab virtual machine.
- TCP/IP communication takes place locally through 127.0.0.1.
- Streaming is simulated; no actual video transmission takes place.
- Monitoring and autoscaling mechanisms are implemented in Python.
- This project is intended for academic and demonstration purposes, not as a production-ready infrastructure.

### 10. Final Considerations

This project demonstrates the practical application of fundamental Distributed Systems concepts, including inter-process communication, load balancing, horizontal scaling, monitoring, fault simulation, and authentication.

It provides a foundation for further studies and improvements in distributed architectures for streaming platforms.

---

**Academic Project – Distributed Systems**

**Programming Language:** Python  
**Execution Environment:** Google Colab  
**Project Type:** Academic Simulation
