---
name: Multiplos-cartoes-e-configs
overview: Adicionar sistema de multiplos cartoes/contas bancarias com opcao de escolher qual recebe a cobranca, e tornar as opcoes de configuracoes do perfil funcionais.
todos:
  - id: update-types
    content: Adicionar interface BankCard e atualizar Merchant em types/index.ts
    status: completed
  - id: update-hook
    content: Atualizar useMerchant.ts com estados e funcoes para gestao de cartoes
    status: completed
    dependencies:
      - update-types
  - id: create-cards-modal
    content: Criar CardsModal.tsx para listar, adicionar e remover cartoes
    status: completed
    dependencies:
      - update-hook
  - id: create-edit-profile-modal
    content: Criar EditProfileModal.tsx para editar dados pessoais
    status: completed
    dependencies:
      - update-hook
  - id: create-theme-hook
    content: Criar useTheme.ts para tema claro/escuro com localStorage
    status: completed
  - id: create-settings-modals
    content: Criar modais de Notificacoes, Seguranca e Preferencias
    status: completed
    dependencies:
      - update-hook
  - id: update-profile-screen
    content: Integrar todos os modais e acoes no ProfileScreen.tsx
    status: completed
    dependencies:
      - create-cards-modal
      - create-edit-profile-modal
      - create-theme-hook
      - create-settings-modals
  - id: update-charge-screen
    content: Adicionar selecao de cartao na ChargeScreen.tsx
    status: completed
    dependencies:
      - update-hook
      - create-cards-modal
---

# Plano: Multiplos Cartoes e Configuracoes Funcionais

## Visao Geral
Implementar gestao de multiplos cartoes/contas bancarias no app, permitindo ao usuario adicionar, remover e selecionar qual cartao recebe cada cobranca. Alem disso, tornar as opcoes de configuracoes (Notificacoes, Seguranca, Aparencia, Preferencias) funcionais com telas/modais proprias.

---

## 1. Atualizar Tipos (types/index.ts)

Criar interface `BankCard` com campos:
- `id`, `label` (ex: "Conta Principal"), `bankName`, `accountNumber`, `isDefault`

Atualizar interface `Merchant` para incluir:
- `cards: BankCard[]` (lista de cartoes)
- `defaultCardId: string` (cartao selecionado para receber)

---

## 2. Atualizar Hook useMerchant (hooks/useMerchant.ts)

- Adicionar estado `cards` com lista de cartoes mock
- Adicionar estado `selectedCardId` para o cartao ativo
- Criar funcoes:
  - `addCard(card)` - adicionar novo cartao
  - `removeCard(cardId)` - remover cartao
  - `setDefaultCard(cardId)` - definir cartao padrao para cobrar
  - `updateMerchant(data)` - atualizar dados do merchant (nome, telefone, etc.)

---

## 3. Criar Componente de Gestao de Cartoes

Criar `src/components/screens/CardsScreen.tsx` ou modal `CardsModal.tsx`:
- Listar todos os cartoes do usuario
- Mostrar qual esta selecionado (badge ou check)
- Botao para adicionar novo cartao (abre formulario)
- Botao para remover cartao (com confirmacao)
- Ao clicar num cartao, define como padrao

Formulario de adicionar cartao com campos:
- Nome do banco
- Numero da conta (mascarado)
- Apelido/Label (ex: "Conta Pessoal")

---

## 4. Integrar Selecao de Cartao na Cobranca (ChargeScreen.tsx)

No passo de gerar QR Code, mostrar:
- Qual cartao vai receber o pagamento
- Opcao de trocar cartao (dropdown ou modal rapido)

Incluir `cardId` no payload do QR Code gerado.

---

## 5. Atualizar ProfileScreen.tsx com Configuracoes Funcionais

### 5.1 Secao "Conta Bancaria"
- Ao clicar em "Conta Bancaria", abrir tela/modal de gestao de cartoes

### 5.2 Secao "Dados Pessoais"
- Ao clicar, abrir modal de edicao com inputs para nome, telefone, documento
- Salvar via `updateMerchant()`

### 5.3 Configuracoes
- **Notificacoes**: modal com toggle para ativar/desativar notificacoes
- **Seguranca**: modal com opcao de alterar PIN/senha (mock)
- **Aparencia**: toggle para tema claro/escuro (usar localStorage)
- **Preferencias**: opcoes como idioma, moeda padrao, etc.

---

## 6. Implementar Tema Claro/Escuro (Aparencia)

- Criar hook `useTheme` ou usar contexto
- Toggle no ProfileScreen alterna entre `light` e `dark`
- Salvar preferencia no localStorage
- Aplicar classe `dark` no `<html>` (Tailwind dark mode)

---

## Arquivos a Criar/Modificar

| Arquivo | Acao |
|---------|------|
| [src/types/index.ts](src/types/index.ts) | Adicionar `BankCard`, atualizar `Merchant` |
| [src/hooks/useMerchant.ts](src/hooks/useMerchant.ts) | Estados e funcoes para cartoes |
| `src/components/CardsModal.tsx` | Criar - modal de gestao de cartoes |
| `src/components/EditProfileModal.tsx` | Criar - modal de edicao de dados |
| `src/components/SettingsModals.tsx` | Criar - modais de configuracoes |
| [src/components/screens/ProfileScreen.tsx](src/components/screens/ProfileScreen.tsx) | Integrar modais e acoes |
| [src/components/screens/ChargeScreen.tsx](src/components/screens/ChargeScreen.tsx) | Selecao de cartao na cobranca |
| [src/pages/Index.tsx](src/pages/Index.tsx) | Passar novas props se necessario |
| `src/hooks/useTheme.ts` | Criar - hook para tema claro/escuro |

---

## Fluxo de Usuario

```mermaid
flowchart TD
    A[ProfileScreen] --> B{Clica em opcao}
    B -->|Conta Bancaria| C[CardsModal]
    B -->|Dados Pessoais| D[EditProfileModal]
    B -->|Aparencia| E[Toggle Tema]
    B -->|Notificacoes| F[NotificationsModal]
    B -->|Seguranca| G[SecurityModal]
    
    C --> C1[Ver cartoes]
    C --> C2[Adicionar cartao]
    C --> C3[Remover cartao]
    C --> C4[Selecionar padrao]
    
    H[ChargeScreen] --> I[Mostrar cartao selecionado]
    I --> J[Trocar cartao]
    J --> K[Gerar QR com cardId]
```

---

## Resultado Final

- Usuario pode ter varios cartoes/contas
- Escolhe qual cartao recebe cada cobranca
- Pode editar seus dados pessoais
- Configuracoes de aparencia, notificacoes e seguranca funcionam
- Tema claro/escuro persiste entre sessoes