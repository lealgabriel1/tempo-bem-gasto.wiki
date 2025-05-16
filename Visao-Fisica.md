###  🧩  Visão Física (Deployment) do Sistema

![image (2)](https://github.com/user-attachments/assets/bf50dae2-b8ea-4f67-b0c0-f4a2d6773fa9)

Nesta seção, apresenta-se o diagrama de visão física (ou **deployment**) do sistema, que ilustra como os principais componentes da aplicação estão distribuídos em diferentes ambientes físicos e como interagem entre si. Este tipo de diagrama é fundamental para compreender a **infraestrutura de execução** do sistema, destacando os dispositivos envolvidos, os artefatos implantados e os protocolos de comunicação utilizados.

O diagrama está organizado em três grandes blocos:


#### 1. **Dispositivo do Usuário**

* **Artefato implantado:** `Aplicativo Web`
* Representa o ponto de acesso do usuário final ao sistema, geralmente por meio de um navegador em um dispositivo pessoal (como computador ou smartphone).
* A comunicação entre o cliente e o backend é realizada via **protocolo HTTPS**, garantindo segurança na troca de informações.


#### 2. **Servidor Cloud (Backend)**

* **Artefato implantado:** `API de Backend`
* Hospeda a lógica central do sistema, incluindo regras de negócio, autenticação, processamento de dados, entre outros.
* Este componente é responsável por receber e processar as requisições vindas do aplicativo web e interagir com a base de dados conforme necessário.


#### 3. **Servidor do Banco de Dados**

* **Artefato implantado:** `Banco de Dados`
* Responsável pelo armazenamento persistente das informações do sistema.
* O backend realiza **consultas e operações de escrita** nesse servidor para acessar ou modificar dados conforme as necessidades do sistema.


Este modelo de arquitetura é bastante comum em aplicações web modernas, oferecendo **separação de responsabilidades**, **escalabilidade** e **segurança**, aspectos essenciais para a robustez de soluções baseadas em nuvem.
