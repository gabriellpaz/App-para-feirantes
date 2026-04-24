# CONTEXTO
Criar um aplicativo mobile (Android prioritário) para feirantes registrarem vendas em tempo real, com interação mínima durante o atendimento.

O app deve combinar:
1. Interface estilo chat (inspirado no WhatsApp)
2. Entrada por voz (principal)
3. Entrada manual via calculadora (alternativa)

IMPORTANTE:
O chat NÃO é um histórico detalhado de mensagens.
Ele é apenas uma forma familiar de interação para entrada de dados.

# PROBLEMA
O usuário não pode parar para registrar.
O registro deve acontecer em segundos, sem leitura, sem digitação e sem navegação.

# OBJETIVO
Registrar valores de vendas e atualizar automaticamente um TOTAL acumulado do dia.

---

# ESTRUTURA DO APP (3 ABAS)

## ABA 1: PRINCIPAL (CHAT + TOTAL + CALCULADORA)

### PARTE SUPERIOR
- Mostrar TOTAL DO DIA (elemento principal da tela)
- Número grande (ex: R$ 245)
- Abaixo: quantidade de registros

---

### PARTE CENTRAL (ÁREA DE INTERAÇÃO ESTILO CHAT)
- Interface visual semelhante ao WhatsApp
- NÃO mostrar lista longa de mensagens
- Mostrar apenas:
  - última ação realizada (ex: “+ R$10” ou “- R$5”)
  - ou feedback curto da ação

Função dessa área:
→ Dar retorno visual do que acabou de acontecer
→ NÃO servir como histórico detalhado

---

### PARTE INFERIOR (ENTRADA DE DADOS)

#### 1. CALCULADORA SIMPLIFICADA
Substitui o teclado de chat

Botões obrigatórios:
- Números: 0–9
- Botão "+"
- Botão "-"
- Botão "OK" (confirma valor)

Funcionamento:
- Usuário digita valor → pressiona "+" → soma no total
- Usuário digita valor → pressiona "-" → subtrai do total
- "OK" confirma a operação

Exemplo:
- 1 → 0 → "+" → adiciona R$10
- 5 → "-" → remove R$5

Regras:
- Botões grandes
- Uso com uma mão
- Sem necessidade de texto

---

#### 2. BOTÃO DE VOZ (PRINCIPAL)
- Botão grande (estilo WhatsApp)
- Posição: inferior central ou inferior direito
- Deve ser visualmente dominante

Funcionamento:
- Ao tocar ou segurar → começa a escutar
- Usuário fala:
  - “10 reais”
  - “somar 10”
  - “tirar 5”
- Sistema interpreta automaticamente:
  - adiciona ou subtrai do total

Após reconhecimento:
- Atualiza total imediatamente
- Mostra feedback na área central (ex: “+ R$10”)
- Vibração + som curto

---

### BOTÃO DESFAZER (OBRIGATÓRIO)
- Deve existir botão visível de “DESFAZER”
- Remove a última operação (+ ou -)
- Feedback imediato

---

## ABA 2: HISTÓRICO
- Lista de dias
- Cada dia mostra apenas:
  - total final
- Ao clicar:
  - mostra resumo simples (sem chat completo)

---

## ABA 3: CONFIGURAÇÕES
- Ativar/desativar som
- Ativar/desativar vibração
- Nada complexo

---

# LÓGICA DO SISTEMA

- O app NÃO armazena mensagens como chat tradicional
- Cada entrada (voz ou calculadora):
  → gera uma operação matemática (+ ou -)
  → atualiza o total do dia

- O foco é o TOTAL, não o histórico

---

# INTERFACE (UI)

Basear nas cores fornecidas:
- Azul predominante
- Verde para confirmação
- Branco para números

Regras:
- números grandes
- alto contraste
- poucos elementos
- sem textos longos

---

# REGRAS DE INTERAÇÃO

- Nenhuma digitação de texto
- Nenhuma navegação complexa
- Cada ação em até 2 segundos
- Uso possível com uma mão

---

# O QUE NÃO DEVE EXISTIR

- Lista de mensagens longa (tipo chat real)
- Planilhas
- Gráficos
- Categorias
- Cadastro obrigatório de produtos
- Login obrigatório

---

# DIFERENCIAL

O app funciona como:
→ uma calculadora simplificada
→ com entrada por voz
→ usando interface familiar de chat apenas como feedback

---

# ENTREGÁVEL

Gerar:
1. Estrutura do MVP
2. Layout detalhado da tela principal
3. Fluxo de uso real (feirante vendendo)
4. Arquitetura técnica
5. Sugestão de reconhecimento de voz
6. Pontos de validação

---

# TOM
Direto e prático.
Focado no uso real, não em estética ou complexidade.
