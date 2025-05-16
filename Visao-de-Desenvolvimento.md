Nesta seção, é apresentada a **visão de desenvolvimento** do sistema, que descreve sua estrutura lógica e organização interna. Por meio dos diagramas de **componentes** e **pacotes**, é possível visualizar como as funcionalidades estão distribuídas entre módulos (APIs), suas interações com o banco de dados, e como essas funcionalidades são agrupadas de forma coesa segundo os domínios do sistema, facilitando a manutenção, escalabilidade e compreensão da arquitetura pelos desenvolvedores.


### Visão Lógica: Diagrama de Componentes

![image (3) componetes](https://github.com/user-attachments/assets/6e3b42f3-b2f0-41c1-bdf5-70150beeb084)

O diagrama de componentes a seguir apresenta uma visão lógica da estrutura do sistema, evidenciando **os principais módulos (componentes de software)** e suas **interações** com o banco de dados e entre si. Esse tipo de diagrama é essencial para compreender como o sistema é modularizado internamente, facilitando a manutenção, evolução e entendimento da arquitetura.



#### Componentes do Sistema:

* **API Usuário**: Responsável pelo gerenciamento dos dados de usuários, incluindo integração com o componente de autenticação e com o banco de dados.

* **Autenticação**: Componente isolado que realiza a validação de credenciais dos usuários. Ele se comunica com a API Usuário para validar permissões e sessões.

* **API Oportunidades**, **API Feedback**, **API Comunicação** e **API Certificado**: Representam módulos independentes que oferecem funcionalidades específicas do sistema. Todos acessam diretamente o **Banco de Dados** para armazenar ou recuperar informações relacionadas às suas respectivas responsabilidades.

#### Observações:

* O uso de APIs independentes mostra uma **abordagem modular** com baixo acoplamento, favorecendo a escalabilidade e manutenção.
* A conexão direta de múltiplos componentes com o banco de dados indica um modelo centralizado de persistência de dados.



### Visão de Organização Funcional: Diagrama de Pacotes
![image (3)pacotes](https://github.com/user-attachments/assets/b0527dbd-b599-4313-9345-c4711260d9f3)

Este diagrama de pacotes apresenta uma **visão de alto nível da organização funcional** do sistema, agrupando as funcionalidades em pacotes coesos de acordo com seus domínios de atuação. Ele mostra como os diferentes tipos de **usuários** interagem com os módulos da aplicação.

#### Pacotes e Funcionalidades:

* **Usuário**: Agrupa os dois tipos principais de usuários da plataforma — o **Voluntário** e a **ONG** —, que interagem com os demais pacotes.

* **Cadastro**: Responsável pelas funcionalidades iniciais do sistema, como **Registro** de novos usuários e **Autenticação** para acesso à plataforma.

* **Gerenciamento de Voluntariado**: Engloba funcionalidades relacionadas à experiência do voluntário, incluindo **visualização de oportunidades**, **inscrição** em ações e envio de **feedback**.

* **Comunicação**: Centraliza a funcionalidade de **contato** entre usuários, como troca de mensagens ou envio de informações.

* **Certificação**: Trata da emissão e gestão dos **certificados** concedidos aos voluntários após a participação em atividades.


#### Observações:

* Este diagrama destaca a **separação de responsabilidades por contexto funcional**, facilitando o entendimento da aplicação do ponto de vista do usuário.
