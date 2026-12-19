# Casos de Teste: Sistema de Orçamento de Eventos

Sistema fictício, usado apenas para estudo.

## Cadastro de cliente

### CT-01: Cadastrar cliente com dados válidos
- **Pré-condição:** estar na tela de cadastro de cliente
- **Passos:**
  1. Preencher o nome com "Maria Silva"
  2. Preencher o e-mail com "maria@exemplo.com"
  3. Preencher o telefone com "(27) 99999-0000"
  4. Clicar em "Salvar"
- **Resultado esperado:** o sistema salva o cliente e mostra a mensagem "Cliente cadastrado com sucesso"
- **Status:** a executar

### CT-02: Tentar cadastrar cliente sem o nome
- **Pré-condição:** estar na tela de cadastro de cliente
- **Passos:**
  1. Deixar o campo nome vazio
  2. Preencher o e-mail com "maria@exemplo.com"
  3. Clicar em "Salvar"
- **Resultado esperado:** o sistema não salva e mostra a mensagem "O nome é obrigatório"
- **Status:** a executar

### CT-03: Tentar cadastrar cliente com e-mail inválido
- **Pré-condição:** estar na tela de cadastro de cliente
- **Passos:**
  1. Preencher o nome com "Maria Silva"
  2. Preencher o e-mail com "maria.exemplo.com" (sem o @)
  3. Clicar em "Salvar"
- **Resultado esperado:** o sistema não salva e mostra a mensagem "E-mail inválido"
- **Status:** a executar

## Dados do evento

### CT-04: Cadastrar evento com número de convidados válido
- **Pré-condição:** cliente já cadastrado
- **Passos:**
  1. Escolher o tipo de evento "Casamento"
  2. Escolher uma data futura
  3. Informar 100 convidados
  4. Clicar em "Continuar"
- **Resultado esperado:** o sistema avança para a tela de seleção de serviços
- **Status:** a executar

### CT-05: Tentar cadastrar evento com data no passado
- **Pré-condição:** cliente já cadastrado
- **Passos:**
  1. Escolher o tipo de evento "Festa"
  2. Escolher uma data que já passou
  3. Informar 50 convidados
  4. Clicar em "Continuar"
- **Resultado esperado:** o sistema não avança e mostra a mensagem "A data deve ser futura"
- **Status:** a executar

### CT-06: Tentar cadastrar evento com zero convidados
- **Pré-condição:** cliente já cadastrado
- **Passos:**
  1. Escolher o tipo de evento "Festa"
  2. Escolher uma data futura
  3. Informar 0 convidados
  4. Clicar em "Continuar"
- **Resultado esperado:** o sistema não avança e mostra a mensagem "Informe ao menos 1 convidado"
- **Status:** a executar

## Cálculo do orçamento

### CT-07: Calcular orçamento com um serviço
- **Pré-condição:** evento cadastrado com 100 convidados
- **Passos:**
  1. Selecionar o serviço "Buffet"
  2. Clicar em "Calcular orçamento"
- **Resultado esperado:** o valor total é igual ao preço do buffet por convidado multiplicado por 100
- **Status:** a executar

### CT-08: Calcular orçamento com vários serviços
- **Pré-condição:** evento cadastrado com 100 convidados
- **Passos:**
  1. Selecionar "Buffet", "Decoração" e "Som"
  2. Clicar em "Calcular orçamento"
- **Resultado esperado:** o valor total é a soma dos três serviços
- **Status:** a executar

### CT-09: Tentar calcular orçamento sem selecionar serviço
- **Pré-condição:** evento cadastrado
- **Passos:**
  1. Não selecionar nenhum serviço
  2. Clicar em "Calcular orçamento"
- **Resultado esperado:** o sistema mostra a mensagem "Selecione ao menos um serviço"
- **Status:** a executar

## Envio do orçamento

### CT-10: Enviar orçamento por e-mail
- **Pré-condição:** orçamento calculado
- **Passos:**
  1. Clicar em "Enviar por e-mail"
  2. Confirmar o e-mail do cliente
  3. Clicar em "Enviar"
- **Resultado esperado:** o sistema mostra "Orçamento enviado" e o cliente recebe o e-mail com o valor correto
- **Status:** a executar
