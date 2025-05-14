# 🧩 Diagramas de Negócio – Tempo Bem Gasto

Esta seção descreve os **casos de uso principais** do sistema, assim como **estórias de usuário** representando cenários reais de interação com a plataforma.

---

## 🎯 Casos de Uso

![Casos de Uso](https://github.com/GuilhermeGarcia384/LAB-ENG-SW/blob/main/assets/casos_de_uso.png?raw=true)

- **Cadastrar ONG**
- **Cadastrar voluntário**
- **Buscar oportunidades**
- **Se candidatar a uma vaga**
- **Gerenciar perfil**
- **Responder mensagens**

---

## 📖 Estórias de Usuário

> Formato: _Eu como [persona/usuário], desejo [funcionalidade], para que [benefício]._

## 🧍 Estória 1 - Voluntário
### ➡ CENÁRIO: **Cadastro no aplicativo (como voluntário)**  
### **RESUMO DE NECESSIDADE DO NEGÓCIO**  
**Eu como** voluntário interessado em participar de ações sociais.
**Desejo que** o aplicativo me permita criar uma conta de forma rápida e intuitiva.
**Para que** eu tenha acesso às oportunidades de voluntariado disponíveis.
**Para que** eu possa gerenciar minha participação em atividades sociais sem dificuldades.

### **JUSTIFICATIVA**  
O cadastro é essencial para que o voluntário possa visualizar, se inscrever e participar das ações. Deve ser simples e acessível, pois usuários podem desistir caso o processo seja burocrático.  

### **RESUMO DA ENTREGA**
- Tela de cadastro intuitiva e responsiva.
- Validação de e-mail para evitar cadastros falsos.
- Aceite dos Termos de Uso e Política de Privacidade antes da conclusão do cadastro.  

### **CRITÉRIOS DE ACEITE / NECESSIDADE DE DESENVOLVIMENTO**  
  
**Cenário 1 - Cadastro bem-sucedido**  
**Dado que** o usuário acessa a tela de cadastro.  
**Quando** ele preenche todos os campos corretamente e aceita os Termos de Uso.  
**Então** o sistema cria a conta e redireciona para a tela inicial.  

**Cenário 2 - Falha por dados inválidos**  
**Dado que** o usuário tenta se cadastrar.  
**Quando** ele insere um e-mail inválido ou senha fraca.  
**Então** o sistema exibe uma mensagem de erro e solicita a correção dos dados.  

**Cenário 3 - Falha na validação do e-mail**  
**Dado que** o usuário se cadastrou no app.  
**Quando** ele tenta acessar sem confirmar o e-mail.  
**Então** o sistema bloqueia o login e exibe uma mensagem solicitando a verificação.  

**Cenário 4 - Termos de Uso não aceitos**  
**Dado que** o usuário tenta concluir o cadastro.  
**Quando** ele não marca a opção de aceitar os Termos de Uso.  
**Então** o sistema impede o cadastro e exibe um alerta solicitando o aceite.  

---

## 🧍 Estória 2 - Voluntário
### ➡ CENÁRIO: **Cadastro no projeto**  
### **RESUMO DE NECESSIDADE DO NEGÓCIO**  
**Eu como** voluntário interessado em uma oportunidade de trabalho social.
**Desejo que** o aplicativo me permita me inscrever de forma simples e rápida.
**Desejo que** eu possa visualizar todas as informações antes de confirmar a inscrição.
**Para que** eu tenha certeza de que a vaga corresponde ao que procuro.
**Para que** a ONG receba meu interesse e possa me aceitar no projeto.

### **JUSTIFICATIVA**  
O cadastro no projeto precisa ser direto e sem burocracias, garantindo que os voluntários se inscrevam com confiança.   

### **RESUMO DA ENTREGA**
- Tela clara com detalhes da vaga antes da inscrição.
- Botão direto para se inscrever.
- Confirmação automática da inscrição ou necessidade de aprovação pela ONG.    

### **CRITÉRIOS DE ACEITE / NECESSIDADE DE DESENVOLVIMENTO**  
  
**Cenário 1 - Inscrição bem-sucedida**  
**Dado que** o usuário encontrou um projeto de interesse.  
**Quando** ele clica no botão de inscrição e confirma sua participação.  
**Então** o sistema exibe uma mensagem de sucesso e adiciona o evento à sua agenda.  

**Cenário 2 - Aprovação pendente**  
**Dado que** o projeto exige aprovação da ONG.  
**Quando** o usuário se inscreve.  
**Então**  o sistema exibe a mensagem "Inscrição pendente de aprovação pela ONG".  

**Cenário 3 - Inscrição rejeitada**  
**Dado que** o usuário se inscreveu em um projeto.  
**Quando** a ONG recusa sua participação por falta de requisitos.  
**Então** o sistema exibe uma mensagem informando o motivo da rejeição e sugere outras oportunidades.  

---

## 🧍 Estória 1 - ONG
### ➡ CENÁRIO: **Cadastro no Aplicativo (Gestor de Projetos)**  
### **RESUMO DE NECESSIDADE DO NEGÓCIO**  
**Eu como** gestor de uma ONG ou instituição social.
**Desejo que** o aplicativo me permita criar uma conta para gerenciar oportunidades de voluntariado.
**Desejo que** o cadastro seja validado para garantir a credibilidade da ONG.
**Para que** eu possa divulgar oportunidades e recrutar voluntários para ações sociais.
**Para que** os voluntários tenham confiança na legitimidade da ONG.

### **JUSTIFICATIVA**  
O cadastro do gestor é essencial para garantir que apenas organizações legítimas publiquem vagas. A validação da conta fortalece a credibilidade da plataforma.  

### **RESUMO DA ENTREGA**
- Tela de cadastro intuitiva para ONGs e gestores.
- Validação da conta via e-mail e documentação.
- Aprovação manual ou automática baseada em regras de autenticação.    

### **CRITÉRIOS DE ACEITE / NECESSIDADE DE DESENVOLVIMENTO**  
  
**Cenário 1 - Cadastro bem-sucedido**  
**Dado que** um gestor acessa a tela de cadastro.  
**Quando** ele preenche todos os campos corretamente e envia a documentação necessária.  
**Então** o sistema registra a conta e encaminha para validação.  

**Cenário 2 - Falta de documentos**   
**Dado que** um gestor tenta se cadastrar.  
**Quando** ele não anexa os documentos obrigatórios.  
**Então** o sistema exibe um alerta e impede o envio do formulário. 

**Cenário 3 - Validação e aprovação da conta**  
**Dado que** um gestor enviou seus dados corretamente.  
**Quando** a equipe de suporte ou o sistema automatizado validam a autenticidade da ONG.  
**Então** a conta é aprovada e o gestor recebe um e-mail de confirmação.  

**Cenário 4 - Conta reprovada**  
**Dado que** um gestor enviou um cadastro com informações inconsistentes.  
**Quando** a equipe de suporte detecta irregularidades.  
**Então** o sistema notifica o usuário e fornece instruções para regularização.

---

## 🧍 Estória 2 - ONG
### ➡ CENÁRIO: **Processo de Seleção dos Participantes**  
### **RESUMO DE NECESSIDADE DO NEGÓCIO**  
**Eu como** gestor de uma ONG que publicou oportunidades de voluntariado.
**Desejo que** o aplicativo me permita visualizar os inscritos e selecionar os mais adequados.
**Desejo que** eu possa aceitar ou recusar voluntários com base em critérios específicos.
**Para que** minha organização tenha voluntários alinhados às necessidades das atividades.
**Para que** eu consiga organizar o evento com antecedência e eficiência.

### **JUSTIFICATIVA**  
Nem todas as vagas podem aceitar qualquer voluntário, então a ONG precisa ter autonomia para selecionar os participantes conforme os critérios exigidos.  

### **RESUMO DA ENTREGA**
- Lista de candidatos para cada oportunidade publicada.
- Filtros para ajudar na seleção (ex: experiência, localização).
- Botões para aceitar ou recusar inscrições.    

### **CRITÉRIOS DE ACEITE / NECESSIDADE DE DESENVOLVIMENTO**  
  
**Cenário 1 - Seleção de participantes bem-sucedida**  
**Dado que** uma ONG tem voluntários inscritos em uma vaga.  
**Quando** o gestor analisa as inscrições e aceita alguns candidatos.  
**Então** o sistema notifica os voluntários aprovados e libera os detalhes do evento.  

**Cenário 2 - Falta de documentos**   
**Dado que** um voluntário se inscreveu em uma ação.  
**Quando** a ONG opta por recusá-lo por falta de requisitos.  
**Então** o sistema envia uma notificação informando o motivo e sugere outras oportunidades. 

**Cenário 3 - Validação e aprovação da conta**  
**Dado que** uma ONG criou uma oportunidade sem restrições.  
**Quando** um voluntário se inscreve.  
**Então** o sistema o aprova automaticamente e envia os detalhes da atividade.  

---