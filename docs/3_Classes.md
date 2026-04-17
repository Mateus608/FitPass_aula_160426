## Classe: Aluno
**Requisitos:** RF01, RF04, RF05, RF06, RF10  
**Atributos:**
- idAluno  
- nome  
- cpf  
- email  
- telefone  
- endereco  
- rfid  
- status  

---

## Classe: Plano
**Requisitos:** RF01, RF02, RF04  
**Atributos:**
- idPlano  
- nome  
- tipo  
- valor  
- ativo  

---

## Classe: Pagamento
**Requisitos:** RF03, RF04, RF09  
**Atributos:**
- idPagamento  
- data  
- valor  
- formaPagamento  
- status  

---

## Classe: Acesso
**Requisitos:** RF05, RF09  
**Atributos:**
- idAcesso  
- dataHora  
- autorizado  

---

## Classe: Aula
**Requisitos:** RF06, RF07, RF09  
**Atributos:**
- idAula  
- nome  
- horario  
- capacidadeMaxima  

---

## Classe: Agendamento
**Requisitos:** RF06, RF10  
**Atributos:**
- idAgendamento  
- dataReserva  
- status  

---

## Classe: Presenca
**Requisitos:** RF07  
**Atributos:**
- idPresenca  
- data  
- presente  

---

## Classe: AvaliacaoFisica
**Requisitos:** RF08, RF10  
**Atributos:**
- idAvaliacao  
- data  
- peso  
- imc  
- percentualGordura  
- observacoes  
- anexo  

---

## Classe: Notificacao
**Requisitos:** RF10  
**Atributos:**
- idNotificacao  
- tipo  
- dataEnvio  
- status  
- mensagem  

---

## Classe: Instrutor
**Requisitos:** RF07, RF08  
**Atributos:**
- idInstrutor  
- nome  
- especialidade  

---

## Classe: Recepcionista
**Requisitos:** RF01, RF03  
**Atributos:**
- idRecepcionista  
- nome  

---

## Classe: Gerente
**Requisitos:** RF02, RF09  
**Atributos:**
- idGerente  
- nome  
