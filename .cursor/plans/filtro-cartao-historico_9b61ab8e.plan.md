---
name: Filtro-cartao-historico
overview: Adicionar filtro por cartao no historico e mostrar em cada transacao para qual banco/cartao o pagamento foi recebido.
todos:
  - id: update-history-screen
    content: Adicionar filtro por cartao e mostrar banco em cada transacao no HistoryScreen
    status: completed
  - id: update-index-props
    content: Passar cards e getCardById para HistoryScreen no Index.tsx
    status: completed
    dependencies:
      - update-history-screen
  - id: fix-charge-button
    content: Corrigir botao Gerar QR Code cortado pela barra de navegacao
    status: completed
---

# Plano: Filtro por Cartao e Identificacao de Banco no Historico

## Objetivo
Permitir que o usuario veja e filtre transacoes por cartao/banco no historico, identificando claramente onde cada pagamento caiu.

---

## Mudancas Necessarias

### 1. Atualizar HistoryScreen.tsx

**Adicionar props:**
- `cards: BankCard[]` - lista de cartoes
- `getCardById: (id: string) => BankCard | undefined` - funcao para buscar cartao

**Adicionar filtro por cartao:**
- Novo filtro alem dos existentes (Todos, Pagos, Pendentes, Cancelados)
- Dropdown ou botoes para selecionar cartao especifico
- Opcao "Todos os cartoes" como padrao

**Mostrar banco em cada transacao:**
- Exibir nome do banco e label do cartao em cada item
- Exemplo: "Recebido em: BAI (Conta Principal)"

### 2. Atualizar Index.tsx

- Passar `cards` e `getCardById` como props para HistoryScreen

### 3. Corrigir botao cortado no ChargeScreen

- Ajustar padding/altura para o botao "Gerar QR Code" ficar visivel

---

## Visual Final

Cada transacao no historico vai mostrar:

```
Joao Silva                    15.000 Kz
Pago
----------------------------------
Compra de produtos
ha 5 minutos | BAI - Conta Principal
```

E no topo, filtros:
```
[Todos] [Pagos] [Pendentes] [Cancelados]

Cartao: [Todos os cartoes ▼]
        - Todos os cartoes
        - BAI - Conta Principal
        - BFA - Conta Poupanca
```

---

## Arquivos a Modificar

| Arquivo | Acao |
|---------|------|
| [src/components/screens/HistoryScreen.tsx](src/components/screens/HistoryScreen.tsx) | Adicionar filtro por cartao e mostrar banco em cada transacao |
| [src/pages/Index.tsx](src/pages/Index.tsx) | Passar cards e getCardById para HistoryScreen |
| [src/components/screens/ChargeScreen.tsx](src/components/screens/ChargeScreen.tsx) | Corrigir botao cortado |