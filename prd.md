# PRD - Hamburguer

## Visão Geral

O projeto **Hamburguer** é um aplicativo mobile desenvolvido com Expo e React Native para simular o fluxo de pedidos de uma hamburgueria. O usuário navega por um cardápio categorizado, visualiza detalhes dos produtos, adiciona itens ao carrinho, informa o endereço de entrega e finaliza o pedido via WhatsApp.

O app é client-side, usa dados locais para o cardápio e persiste o carrinho no dispositivo com AsyncStorage por meio de uma store Zustand.

## Objetivo

Permitir que clientes façam pedidos de forma simples e rápida em uma hamburgueria, sem backend próprio nesta versão. O pedido final é montado como uma mensagem e enviado para um número fixo de WhatsApp.

## Público-alvo

- Clientes de hamburguerias que desejam consultar o cardápio e enviar pedidos pelo celular.
- Pequenos estabelecimentos que precisam de um canal simples de pedidos sem infraestrutura de backend.
- Usuários em dispositivos Android, iOS e, potencialmente, web via Expo.

## Requisitos Funcionais

| ID | Requisito | Status |
| --- | --- | --- |
| RF01 | Exibir cardápio dividido por categorias | Implementado |
| RF02 | Permitir seleção de categoria e rolagem até a seção correspondente | Implementado |
| RF03 | Exibir lista de produtos com imagem, título e descrição | Implementado |
| RF04 | Exibir tela de detalhes do produto com imagem, preço, descrição e ingredientes | Implementado |
| RF05 | Adicionar produto ao carrinho | Implementado |
| RF06 | Somar quantidade ao adicionar novamente um produto já existente | Implementado |
| RF07 | Exibir quantidade total de itens no ícone do carrinho | Implementado |
| RF08 | Persistir carrinho localmente | Implementado |
| RF09 | Exibir carrinho com produtos selecionados e total | Implementado |
| RF10 | Remover/decrementar produto do carrinho com confirmação | Implementado |
| RF11 | Solicitar endereço de entrega | Implementado |
| RF12 | Validar endereço antes de enviar pedido | Implementado parcialmente |
| RF13 | Gerar mensagem de pedido para WhatsApp | Implementado |
| RF14 | Limpar carrinho após envio do pedido | Implementado |
| RF15 | Redirecionar para o cardápio quando produto inexistente for acessado | Implementado |

## Requisitos Não Funcionais

- **Plataforma:** deve rodar em Expo/React Native, com suporte a Android, iOS e web conforme configuração do Expo.
- **Performance:** listas devem manter rolagem fluida com `FlatList` e `SectionList`.
- **Persistência local:** o carrinho deve sobreviver ao fechamento do app usando AsyncStorage.
- **Usabilidade:** navegação simples entre cardápio, detalhe do produto e carrinho.
- **Acessibilidade:** botões, inputs e imagens deveriam receber labels acessíveis em evolução futura.
- **Confiabilidade:** ações críticas como remover item e enviar pedido devem ser cobertas por testes.
- **Manutenibilidade:** regras de carrinho devem permanecer isoladas em funções puras sempre que possível.
- **Internacionalização:** textos estão em português brasileiro; preço é formatado em BRL.

## Fluxo do Usuário

1. Usuário abre o aplicativo.
2. O app carrega fontes Inter e exibe loading enquanto necessário.
3. Usuário visualiza o cardápio na tela inicial.
4. Usuário seleciona uma categoria para navegar até a seção desejada.
5. Usuário toca em um produto.
6. Usuário visualiza detalhes, preço e ingredientes.
7. Usuário adiciona o produto ao carrinho.
8. App retorna para a tela anterior.
9. Usuário acessa o carrinho pelo ícone no header quando há itens.
10. Usuário revisa itens e total.
11. Usuário pode remover/decrementar produtos.
12. Usuário informa endereço de entrega.
13. Usuário envia o pedido.
14. App abre o WhatsApp com a mensagem do pedido, limpa o carrinho e retorna.

## Fluxo das Telas

### Layout Global (`src/app/_layout.tsx`)

- Carrega fontes Inter via `@expo-google-fonts/inter`.
- Exibe `Loading` até o carregamento das fontes.
- Envolve as rotas em `SafeAreaView` com tema escuro.
- Renderiza rotas via `Slot` do `expo-router`.

### Home/Cardápio (`src/app/index.tsx`)

- Exibe `Header` com título e quantidade total de itens no carrinho.
- Renderiza categorias com `FlatList`.
- Renderiza produtos agrupados por seção com `SectionList`.
- Usa `Link` para navegar ao detalhe do produto.
- Ao selecionar uma categoria, faz scroll para a seção correspondente.

### Detalhe do Produto (`src/app/product/[id].tsx`)

- Obtém o `id` da rota com `useLocalSearchParams`.
- Busca o produto em `PRODUCTS`.
- Redireciona para a home se o produto não existir.
- Exibe imagem de capa, título, preço, descrição e ingredientes.
- Adiciona o produto ao carrinho e retorna com `navigation.goBack()`.

### Carrinho (`src/app/cart.tsx`)

- Lista produtos adicionados ao carrinho.
- Exibe mensagem de carrinho vazio quando não há produtos.
- Calcula e exibe o total formatado.
- Permite remover/decrementar item após confirmação.
- Recebe endereço de entrega.
- Valida endereço não vazio.
- Gera mensagem para WhatsApp com produtos, endereço e total.
- Abre URL do WhatsApp, limpa carrinho e retorna.

## Arquitetura

O projeto segue uma arquitetura simples baseada em rotas do Expo Router, componentes reutilizáveis, store global e dados locais.

```text
UI/Routing (src/app)
  -> Components (src/components)
  -> Store Zustand (src/stores/cart-store.ts)
  -> Regras puras do carrinho (src/stores/helpers/cart-in-memory.ts)
  -> Dados locais (src/utils/data/products.ts)
  -> Utilitários (src/utils/functions/format-currency.ts)
  -> Assets locais (src/assets)
```

### Estado

- `useCartStore` centraliza produtos do carrinho.
- Zustand é usado com middleware `persist`.
- AsyncStorage armazena o carrinho com a chave `hamburguer:cart`.

### Dados

- Cardápio local em `MENU`.
- `PRODUCTS` é derivado do flatten de `MENU`.
- `CATEGORIES` é derivado dos títulos das seções.
- Não há consumo de API externa para produtos, preços ou pedidos.

### Integrações

- WhatsApp via `Linking.openURL`.
- URL atual: `http://api.whatsapp.com/send?phone=5519988414402&text=...`.

## Estrutura do Projeto

```text
Hamb/
├── app.json
├── babel.config.js
├── package.json
├── tailwind.config.js
├── tsconfig.json
├── assets/
│   └── images/
└── src/
    ├── app/
    │   ├── _layout.tsx
    │   ├── index.tsx
    │   ├── cart.tsx
    │   └── product/
    │       └── [id].tsx
    ├── assets/
    │   ├── logo.png
    │   └── products/
    │       ├── cover/
    │       └── thumbnail/
    ├── components/
    │   ├── button.tsx
    │   ├── category-button.tsx
    │   ├── header.tsx
    │   ├── input.tsx
    │   ├── link-button.tsx
    │   ├── loading.tsx
    │   └── products.tsx
    ├── stores/
    │   ├── cart-store.ts
    │   └── helpers/
    │       └── cart-in-memory.ts
    ├── types/
    │   └── nativewind.d.ts
    └── utils/
        ├── data/
        │   └── products.ts
        └── functions/
            └── format-currency.ts
```

## Componentes

| Componente | Arquivo | Responsabilidade |
| --- | --- | --- |
| `Button` | `src/components/button.tsx` | Botão composto com subcomponentes `Button.Text` e `Button.Icon`. |
| `CategoryButton` | `src/components/category-button.tsx` | Botão de categoria com estado selecionado. |
| `Header` | `src/components/header.tsx` | Logo, título e link para carrinho com contador. |
| `Input` | `src/components/input.tsx` | Campo multiline para endereço. |
| `LinkButton` | `src/components/link-button.tsx` | Link textual de navegação. |
| `Loading` | `src/components/loading.tsx` | Indicador de carregamento global. |
| `Product` | `src/components/products.tsx` | Item de produto clicável usado em cardápio e carrinho. |

## Hooks

Não há hooks customizados no projeto. Hooks utilizados:

- `useState`
- `useRef`
- `useFonts`
- `useLocalSearchParams`
- `useNavigation`
- `useCartStore`

## Serviços e APIs

Não existem serviços HTTP, camada de API ou backend próprio.

Integrações externas:

- **WhatsApp:** abertura de URL via `Linking.openURL`.
- **AsyncStorage:** persistência local do carrinho.

## Banco de Dados

Não há banco de dados remoto ou local estruturado. A persistência atual é local e simples via AsyncStorage. O catálogo é estático e versionado no código.

## Regras de Negócio

- O cardápio é organizado por categorias.
- Produtos têm `id`, `title`, `price`, `description`, `cover`, `thumbnail` e `ingredients`.
- O carrinho armazena produtos com `quantity`.
- Ao adicionar um produto já existente, incrementa-se a quantidade.
- Ao remover um produto:
  - se quantidade for maior que 1, decrementa;
  - se quantidade chegar a 0, o produto é removido da lista.
- O total é calculado por `price * quantity`.
- O pedido só pode ser enviado com endereço preenchido.
- O pedido é enviado para um número fixo de WhatsApp.
- Após iniciar o envio do pedido, o carrinho é limpo.
- Produto inexistente redireciona para a home.

## Tecnologias

- Expo `~53.0.20`
- React `19.0.0`
- React Native `0.79.5`
- Expo Router `~5.1.4`
- TypeScript `~5.8.3`
- NativeWind `^2.0.11`
- Tailwind CSS `^3.3.2`
- Zustand `^5.0.7`
- AsyncStorage `2.1.2`
- Expo Google Fonts Inter
- React Native Keyboard Aware Scroll View
- Jest `^29.2.1`
- Jest Expo `~53.0.9`
- React Test Renderer `19.0.0`

## Dependências Principais

- `expo`
- `expo-router`
- `react`
- `react-native`
- `zustand`
- `@react-native-async-storage/async-storage`
- `nativewind`
- `tailwindcss`
- `@expo-google-fonts/inter`
- `@expo/vector-icons`
- `react-native-keyboard-aware-scroll-view`

## Pontos Fortes

- Fluxo principal simples e objetivo.
- Separação razoável entre telas, componentes, dados e store.
- Regras de carrinho isoladas em helper puro, facilitando testes unitários.
- Persistência do carrinho já implementada.
- Uso de `SectionList` e `FlatList` adequado para listas.
- TypeScript com `strict: true`.
- Expo Router simplifica navegação baseada em arquivos.

## Pontos de Melhoria

- Corrigir textos com encoding corrompido, como `FaÃ§a`, `AtenÃ§Ã£o`, `cardÃ¡pio`.
- Corrigir typo de `handleOder` para `handleOrder`.
- Corrigir typo do parâmetro `vaule` para `value` em `formatCurrency`.
- Corrigir classe do botão: `"5-12"` parece erro de digitação e provavelmente deveria ser algo como `h-12`.
- Codificar o texto da URL do WhatsApp com `encodeURIComponent`.
- Tratar falha de `Linking.openURL`.
- Validar carrinho vazio antes de enviar pedido.
- Extrair `PHONE_NUMBER` para configuração ou variável de ambiente.
- Adicionar testes automatizados.
- Adicionar lint e scripts de typecheck.
- Melhorar acessibilidade com `accessibilityLabel`, `accessibilityRole` e estados.
- Evitar non-null assertion em `cartStore.add(product!)`; apesar do redirect, uma guarda explícita é mais segura.
- Avaliar uso de preços e cardápio vindos de API em versões futuras.

## Testes Unitários Sugeridos

| Arquivo | Função/Componente | Prioridade | Tipo de teste | Motivo |
| --- | --- | --- | --- | --- |
| `src/stores/helpers/cart-in-memory.ts` | `add` | Alta | Unitário puro | Garante incremento de quantidade e inclusão de novo produto sem depender de UI. |
| `src/stores/helpers/cart-in-memory.ts` | `remove` | Alta | Unitário puro | Garante decremento, remoção ao chegar em zero e preservação dos demais itens. |
| `src/stores/cart-store.ts` | `useCartStore.add` | Alta | Store/hook com mock de AsyncStorage | Garante integração da store com helper e persistência. |
| `src/stores/cart-store.ts` | `useCartStore.remove` | Alta | Store/hook com mock de AsyncStorage | Garante atualização correta do estado global. |
| `src/stores/cart-store.ts` | `useCartStore.clear` | Alta | Store/hook com mock de AsyncStorage | Garante limpeza do carrinho após pedido. |
| `src/app/cart.tsx` | `Cart` | Alta | Renderização e interação | Tela concentra total, validação de endereço, remoção e envio por WhatsApp. |
| `src/app/product/[id].tsx` | `Product` | Alta | Renderização e interação com mocks de router/store | Garante exibição do produto, redirect para id inválido e adição ao carrinho. |
| `src/app/index.tsx` | `Home` | Média | Renderização e interação | Garante listagem de categorias/produtos, contador do carrinho e navegação. |
| `src/utils/functions/format-currency.ts` | `formatCurrency` | Média | Unitário puro | Garante formatação BRL para inteiros, decimais, zero e valores negativos. |
| `src/components/header.tsx` | `Header` | Média | Renderização | Garante exibição do logo, título e ícone do carrinho somente quando quantidade > 0. |
| `src/components/products.tsx` | `Product` | Média | Renderização | Garante imagem, título, descrição e quantidade opcional. |
| `src/components/category-button.tsx` | `CategoryButton` | Média | Renderização/interação | Garante estilo de selecionado e chamada de `onPress`. |
| `src/components/button.tsx` | `Button`, `Button.Text`, `Button.Icon` | Média | Renderização/interação | Garante composição, children e callback de toque. |
| `src/components/input.tsx` | `Input` | Baixa | Renderização | Garante props repassadas e placeholder. |
| `src/components/link-button.tsx` | `LinkButton` | Baixa | Renderização | Garante texto e href. |
| `src/components/loading.tsx` | `Loading` | Baixa | Renderização | Garante indicador visual durante carregamento. |
| `src/app/_layout.tsx` | `Layout` | Baixa | Renderização com mock de fontes | Garante loading antes das fontes e renderização do slot depois. |
| `src/utils/data/products.ts` | `MENU`, `PRODUCTS`, `CATEGORIES` | Baixa | Teste de integridade de dados | Garante ids únicos, preços válidos, categorias derivadas e imagens obrigatórias. |

## Sugestões de Cenários de Teste

### Renderização

- Home deve renderizar título, categorias e produtos.
- Produto deve renderizar capa, preço formatado, descrição e ingredientes.
- Carrinho vazio deve exibir mensagem adequada.
- Carrinho com itens deve listar produtos e total.
- Header não deve exibir carrinho quando quantidade for zero ou indefinida.
- Header deve exibir contador quando quantidade for maior que zero.

### Validações

- Carrinho deve bloquear envio com endereço vazio.
- Carrinho deve bloquear envio com endereço contendo apenas espaços.
- Carrinho deveria bloquear envio quando não houver produtos.
- Produto inexistente deve redirecionar para `/`.

### Casos de Sucesso

- Adicionar produto novo ao carrinho com quantidade 1.
- Adicionar produto repetido incrementa quantidade.
- Remover produto com quantidade 2 reduz para 1.
- Remover produto com quantidade 1 remove da lista.
- Enviar pedido com endereço válido abre WhatsApp, limpa carrinho e retorna.

### Casos de Erro

- Falha em `Linking.openURL` deveria ser tratada com alerta.
- AsyncStorage indisponível deveria não quebrar renderização da store.
- Produto sem ingredientes deve renderizar detalhes sem erro.

### Edge Cases

- Preço zero, decimal e negativo em `formatCurrency`.
- Produto com descrição longa.
- Quantidade alta no carrinho e contador com mais de um dígito.
- Categoria inexistente em `handleCategorySelect` deveria ser protegida, embora hoje a origem venha de `CATEGORIES`.
- Mensagem do WhatsApp com caracteres especiais no endereço deve ser codificada.

### Mocks de API/Integração

- Mockar `Linking.openURL` para validar URL gerada.
- Mockar `Alert.alert` para confirmar remoção.
- Mockar `useNavigation` para validar `goBack`.
- Mockar `useLocalSearchParams` para ids válidos e inválidos.
- Mockar AsyncStorage para testes de persistência Zustand.

### Hooks e Store

- Testar `useCartStore` em isolamento com reset entre testes.
- Verificar hidratação/persistência com AsyncStorage mockado.
- Verificar que ações da store chamam helpers com estado correto.

### Serviços e Utilitários

- `formatCurrency` deve ser testado como função pura.
- A montagem da mensagem do WhatsApp deveria ser extraída para função utilitária e testada diretamente.
- As regras de carrinho já estão em helper puro e devem ser a primeira cobertura.

## Checklist Priorizada

- [ ] Criar testes unitários de `cart-in-memory.add` e `cart-in-memory.remove`.
- [ ] Criar testes da store `useCartStore` com AsyncStorage mockado.
- [ ] Criar testes da tela de carrinho, incluindo total, endereço, remoção e envio.
- [ ] Criar testes da tela de detalhe do produto, incluindo id inválido e adicionar ao carrinho.
- [ ] Criar testes da Home para categorias, produtos e contador do carrinho.
- [ ] Criar testes de `formatCurrency`.
- [ ] Cobrir validações de endereço e carrinho vazio.
- [ ] Mockar `Linking.openURL`, `Alert.alert` e navegação do Expo Router.
- [ ] Corrigir encoding dos textos em português.
- [ ] Corrigir typos `handleOder` e `vaule`.
- [ ] Corrigir classe inválida do `Button`.
- [ ] Extrair montagem da mensagem do WhatsApp para utilitário testável.
- [ ] Melhorar tipagem e remover non-null assertions evitáveis.
- [ ] Adicionar script de teste sem watch para CI, por exemplo `jest --runInBand`.
- [ ] Adicionar script de typecheck com `tsc --noEmit`.
- [ ] Refatorar componentes/telas complexas quando os testes estiverem estabelecidos.

## Roadmap

### Curto Prazo

- Corrigir encoding dos textos.
- Corrigir classe do botão principal.
- Adicionar suíte inicial de testes unitários para helpers, store e utilitários.
- Adicionar testes das telas críticas: carrinho e detalhe do produto.
- Codificar mensagem do WhatsApp com `encodeURIComponent`.
- Tratar erros de abertura do WhatsApp.

### Médio Prazo

- Extrair montagem do pedido para serviço/utilitário testável.
- Adicionar validação mais completa de endereço.
- Bloquear envio de pedido com carrinho vazio.
- Melhorar acessibilidade dos componentes.
- Adicionar lint, typecheck e pipeline de CI.
- Tornar telefone e dados da loja configuráveis.

### Longo Prazo

- Criar backend para cardápio, disponibilidade e pedidos.
- Adicionar autenticação ou identificação opcional do cliente.
- Adicionar formas de pagamento.
- Adicionar acompanhamento de status do pedido.
- Adicionar painel administrativo para produtos, categorias e promoções.
- Adicionar analytics de conversão do funil de pedido.
