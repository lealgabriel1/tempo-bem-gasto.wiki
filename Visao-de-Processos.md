# 🧩 Diagramas de processos – Tempo Bem Gasto
Essa sessão mostra os **diagramas de processos** são usados para representar como um sistema funciona ou como as partes dele interagem.O **diagrama de atividades** mostra o fluxo das ações, como um passo a passo do que acontece.O **diagrama de sequência** foca na ordem das interações entre os elementos ao longo do tempo, enquanto o **diagrama de comunicação** mostra como os elementos se relacionam e trocam mensagens, destacando a estrutura da colaboração, e não a ordem temporal.

🧩 **Diagrama de Atividades**
![diagrama de atividade - voluntario se inscrevendo na plataforma](https://github.com/user-attachments/assets/768b37b2-e02b-43bd-ae20-b8b32da7b45a)

### **Fluxo de Cadastro de Voluntário – Descrição em Texto**

1. O voluntário acessa o aplicativo.
2. O app exibe a tela de cadastro/registro.
3. O voluntário preenche suas informações pessoais, incluindo nome, e-mail e senha.
4. Em seguida, o voluntário fornece sua localização, que pode ser determinada automaticamente via GPS ou informada manualmente.
5. O voluntário também seleciona seus interesses e habilidades por meio de tags.
6. O aplicativo valida os dados fornecidos.

   * **Se os dados forem válidos**:

     1. O app envia os dados para o backend.
     2. O backend processa as informações.
     3. As informações são salvas no banco de dados.
     4. Um perfil de voluntário é gerado.
     5. Os interesses e habilidades são associados ao perfil.
     6. O backend retorna a confirmação de cadastro.
     7. O app exibe uma mensagem de sucesso.
     8. O voluntário recebe uma notificação de boas-vindas.
     9. O sistema de notificação envia um e-mail de confirmação.
     10. O app sugere vagas com base no perfil e na localização.
     11. O voluntário é redirecionado para a tela principal do aplicativo.
   * **Se os dados não forem válidos**:

     1. O app exibe uma mensagem de erro.
     2. O voluntário corrige os dados.
     3. O voluntário tenta se cadastrar novamente.

🧩 **Diagrama de Sequencia**
![diagSequencia2 0](https://github.com/user-attachments/assets/e61d3656-a3ec-42b1-80bd-40ee126015fc)

### **Fluxo de Inscrição**

1. O voluntário busca vagas no app.
2. O app envia uma requisição (`getVagas()`) para o backend.
3. O backend consulta as vagas disponíveis na entidade Vaga.
4. A lista de vagas é retornada e exibida para o voluntário.
5. O voluntário clica em "Inscrever-se".
6. O app envia a solicitação para o backend registrar a inscrição.
7. O backend valida se o voluntário já está inscrito para aquela vaga (verificação de duplicidade na entidade Inscrição).

   * **Se já estiver inscrito:**

     * O backend retorna um erro.
     * O app exibe a mensagem: "Inscrição já existe".
   * **Se for uma nova inscrição:**

     * O backend cria um novo registro na entidade Inscrição.
     * A ONG é notificada sobre a nova inscrição.
     * O app exibe: "Nova inscrição".
     * A ONG recebe a mensagem: "Inscrição confirmada".

---

### **Fluxo de Aprovação**

1. A ONG acessa as inscrições pendentes.
2. O app solicita ao backend a lista de inscrições pendentes (`getInscricoesPendentes()`).
3. O backend filtra os dados por status (pendente) na entidade Inscrição.
4. A lista filtrada é retornada e exibida para a ONG.
5. A ONG aprova ou rejeita uma inscrição.
6. O app envia a solicitação de atualização (`attInscricao(id)`) para o backend.
7. O backend atualiza o status da inscrição na entidade Inscrição.

   * **Se aprovado:**

     * Uma mensagem de confirmação é enviada ao voluntário, com detalhes.
     * O voluntário recebe a mensagem: "Aprovado! Detalhes: ..."
   * **Se rejeitado:**

     * O voluntário é informado que a vaga foi preenchida.

🧩 **Diagrama de Comunicação**
![image](https://github.com/user-attachments/assets/f4ac68ad-df65-410a-9f9c-5b3ff2f737de)


### 🔄 **Interação entre os Objetos**

#### 1. **Voluntário → App**

* `1`: Busca vagas.
* `2`: Se inscreve.
* `← 1.1.2`: App exibe as vagas disponíveis.

#### 2. **App → Backend**

* `1.1`: `getVagas()`

  * `1.1.1`: consulta disponíveis na entidade **Vaga**

    * `← 1.1.1.1`: retorna lista de vagas.

* `2.1`: `registra inscrição`

  * `2.1.1`: valida duplicidade

    * `2.1.1.1`: \[já inscrito] erro
    * `2.1.1.2`: "inscrição já existe"
  * `2.1.3`: \[nova inscrição] novo registro na entidade **Inscrição**
  * `2.1.3.1`: Alerta ONG → **Notificação**
  * `2.1.3.2`: Notificação informa ONG: "nova inscrição"

---

### 📥 **ONG acessa pendências**

#### ONG → Notificação → Backend

* `3`: acessa pendentes

  * `3.1`: `getPendentes()`

    * `3.1.1`: filtra por status → **Inscrição**
    * `← 3.1.1.1`: retorna dados
  * `← 3.1.2`: retorna lista de pendentes

---

### ✅ **ONG aprova ou rejeita**

#### ONG → Notificação → Backend

* `4`: `Aprova/Rejeita(id)`

  * `4.1`: `attInscrição(id)`

    * `4.1.1`: atualiza status na entidade **Inscrição**

#### Backend → Notificação → Voluntário

* Se aprovado:

  * `4.1.1.1`: dispara confirmação

    * `↑ 4.1.1.1.1`: "Aprovado! Detalhes..."
* Se rejeitado:

  * `4.1.1.2`: "vaga preenchida"

    * `↑ 4.1.1.2.1`: "vaga preenchida"

---

### 🧠 **Resumo das Entidades e Papéis**

* **Voluntário**: Usuário que busca e se inscreve em vagas.
* **App**: Interface de interação com o voluntário e a ONG.
* **Backend**: Responsável por regras de negócio e persistência.
* **Notificação**: Sistema de alerta e comunicação entre atores.
* **ONG**: Avalia e aprova/rejeita inscrições.
* **Vaga** e **Inscrição**: Entidades persistidas com informações de vagas e candidaturas.


