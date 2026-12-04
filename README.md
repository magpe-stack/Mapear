# Mapear

**Manual do Usuário**

Mapear é um aplicativo de mapas mentais simples, rápido e completo. Com ele você organiza ideias, planeja projetos, estrutura textos, estuda e esboça qualquer assunto em uma tela visual feita de caixas e linhas.

O Mapear funciona no celular, no tablet e no computador. Ele pode ser instalado como um aplicativo, salva tudo automaticamente e funciona sem internet.

---

## Sumário

1. [Introdução](#1-introdução)
2. [Conceitos básicos](#2-conceitos-básicos)
3. [Instalação](#3-instalação)
4. [Conhecendo a interface](#4-conhecendo-a-interface)
5. [Primeiros passos: seu primeiro mapa](#5-primeiros-passos-seu-primeiro-mapa)
6. [Trabalhando com caixas](#6-trabalhando-com-caixas)
7. [Selecionando uma ou várias caixas](#7-selecionando-uma-ou-várias-caixas)
8. [Trabalhando com ligações](#8-trabalhando-com-ligações)
9. [Cores](#9-cores)
10. [Navegação: mover a tela e zoom](#10-navegação-mover-a-tela-e-zoom)
11. [Desfazer e refazer](#11-desfazer-e-refazer)
12. [Tema claro e escuro](#12-tema-claro-e-escuro)
13. [Gerenciando vários mapas](#13-gerenciando-vários-mapas)
14. [Exportar, importar e backup](#14-exportar-importar-e-backup)
15. [Atalhos de teclado](#15-atalhos-de-teclado)
16. [Modelos de uso](#16-modelos-de-uso)
17. [Boas práticas](#17-boas-práticas)
18. [Publicação e atualização](#18-publicação-e-atualização)
19. [Solução de problemas](#19-solução-de-problemas)
20. [Perguntas frequentes](#20-perguntas-frequentes)
21. [Privacidade, segurança e limites](#21-privacidade-segurança-e-limites)
22. [Estrutura dos arquivos](#22-estrutura-dos-arquivos)
23. [Glossário](#23-glossário)

---

## 1. Introdução

### O que é um mapa mental?

Um mapa mental é um desenho que organiza informações ao redor de uma ideia central. Cada ideia fica dentro de uma **caixa**, e as caixas se conectam por **linhas**. Em vez de uma lista longa e linear, você enxerga o assunto inteiro de uma só vez e percebe como as partes se relacionam.

### Para que serve o Mapear?

- Planejar projetos, tarefas e metas.
- Estruturar textos, roteiros, apresentações e histórias.
- Estudar e resumir conteúdos.
- Fazer brainstorming e organizar as ideias depois.
- Representar processos, fluxos e hierarquias.
- Planejar reuniões, viagens e eventos.

### Principais recursos

| Recurso | Descrição |
|---|---|
| Tela infinita | Espaço ilimitado para mover e ampliar, de 20% a 300% |
| Caixas flexíveis | A altura cresce com o texto e a largura é ajustável |
| Ligações com seta | Linhas curvas que acompanham as caixas automaticamente |
| Seleção de uma ou várias caixas | Mova, duplique, pinte ou exclua grupos inteiros de uma só vez |
| Duplicar caixas | Copia texto, cor e largura, e também as ligações internas de um grupo |
| Cores | Sete opções para classificar as ideias |
| Vários mapas | Quantos mapas você quiser, cada um com seu nome |
| Desfazer e refazer | Até 150 passos por mapa aberto |
| Tema claro e escuro | Um botão alterna entre os dois, e a escolha fica salva |
| Salvamento automático | Tudo é gravado no próprio aparelho |
| Uso offline | Funciona sem internet depois do primeiro acesso |
| Exportar e importar | Arquivo completo (`.json`) e esboço em texto (`.md`) |
| Instalável | Vira um aplicativo na tela inicial ou na área de trabalho |

---

## 2. Conceitos básicos

| Termo | Significado |
|---|---|
| **Mapa** | Um documento completo, com todas as suas caixas e ligações |
| **Caixa** (ou nó) | Um retângulo com um texto, que representa uma ideia |
| **Ligação** | Uma linha com seta que conecta duas caixas |
| **Caixa pai** | A caixa de onde sai a seta |
| **Caixa filha** | A caixa para onde a seta aponta |
| **Caixas irmãs** | Caixas ligadas ao mesmo pai |
| **Seleção** | A caixa, o grupo de caixas ou a linha em destaque, que receberá a próxima ação |
| **Grupo** | Conjunto de várias caixas selecionadas ao mesmo tempo |
| **Tela** | A área de desenho, que se estende sem limites |

---

## 3. Instalação

O Mapear pode ser usado direto no navegador ou instalado como aplicativo. Instalar é opcional, mas deixa o acesso mais rápido e dá uma experiência de tela cheia.

### Android (Chrome)

1. Abra o endereço do Mapear.
2. Toque em **☰** e depois em **📲 Instalar o app**.
3. Se o botão não aparecer, toque no menu do Chrome (⋮) e escolha **Instalar app** ou **Adicionar à tela inicial**.

### iPhone e iPad (Safari)

1. Abra o endereço do Mapear no **Safari**.
2. Toque no botão **Compartilhar**.
3. Escolha **Adicionar à Tela de Início**.

### Computador (Chrome ou Edge)

1. Abra o endereço do Mapear.
2. Clique no ícone de instalação na barra de endereços, ou use o botão **📲 Instalar o app** do menu **☰**.

> **Importante:** após o primeiro acesso, o Mapear fica guardado no aparelho e abre normalmente mesmo sem conexão com a internet.

---

## 4. Conhecendo a interface

```
┌────────────────────────────────────────────────┐
│ ☰  Nome do mapa           ☀   −  100%  ＋  ⤢   │  ← Barra superior
│                                                │
│               (área de desenho)                │
│                                                │
│ [＋Nó] [⬚Vários] [↳Filho] [⇣Irmão] [✎Editar] [⧉Duplicar]… │  ← Barra de ferramentas
└────────────────────────────────────────────────┘
```

### Barra superior

| Elemento | Função |
|---|---|
| **☰** | Abre o menu: lista de mapas, novo mapa, exportar, importar, instalar e ajuda |
| **Nome do mapa** | Toque para renomear. Confirme com Enter ou tocando fora |
| **☀ / 🌙** | Alterna entre tema claro e escuro (veja a seção 12) |
| **−** e **＋** | Diminuem e aumentam o zoom |
| **Porcentagem** | Mostra o zoom atual (oculta em telas muito estreitas) |
| **⤢** | Ajusta o mapa inteiro para caber na tela |

### Barra de ferramentas (parte inferior)

A barra mostra **apenas o que faz sentido para o que está selecionado**. Quando há várias caixas selecionadas, o botão **⬚ Vários** passa a mostrar quantas são (por exemplo, *3 caixas*). Em telas pequenas, deslize-a para os lados para ver todos os botões.

| Botão | Aparece quando | Função |
|---|---|---|
| **＋ Nó** | Sempre | Cria uma caixa nova no centro da tela |
| **⬚ Vários** | Sempre | Liga e desliga o modo de seleção de várias caixas (veja a seção 7) |
| **↳ Filho** | Caixa selecionada | Cria uma caixa ligada, à direita da selecionada |
| **⇣ Irmão** | Caixa selecionada | Cria outra caixa ligada ao mesmo pai |
| **✎ Editar** | Caixa selecionada | Edita o texto da caixa |
| **⧉ Duplicar** | Uma ou mais caixas selecionadas | Cria uma cópia da caixa ou do grupo |
| **Bolinhas coloridas** | Uma ou mais caixas selecionadas | Mudam a cor das caixas selecionadas |
| **⇄ Inverter** | Linha selecionada | Inverte a direção da seta |
| **🗑 Excluir** | Caixa, grupo ou linha selecionados | Remove o que está selecionado |
| **↶ Voltar** | Sempre | Desfaz a última alteração |
| **↷ Refazer** | Sempre | Refaz a alteração desfeita |

### Área de desenho

É a tela onde as caixas e as linhas aparecem. Um fundo pontilhado ajuda a perceber o movimento e o zoom. Quando o mapa está vazio, uma mensagem orienta como começar.

---

## 5. Primeiros passos: seu primeiro mapa

Ao abrir o Mapear pela primeira vez, você verá uma única caixa com o texto **Novo nó**. Vamos transformá-la em um mapa completo.

**Passo 1 — Edite a caixa central**
Toque duas vezes em **Novo nó**, apague o texto, escreva o tema do seu mapa (por exemplo, *Viagem de férias*) e pressione **Enter**.

**Passo 2 — Crie ideias ligadas**
Com a caixa selecionada, toque em **↳ Filho**. Uma nova caixa aparece ligada à primeira, já pronta para digitar. Escreva *Destino* e pressione **Enter**.

**Passo 3 — Crie outra ideia do mesmo nível**
Com *Destino* selecionada, toque em **⇣ Irmão**. Escreva *Hospedagem* e confirme.

**Passo 4 — Aprofunde**
Selecione *Hospedagem*, toque em **↳ Filho** e escreva *Hotel*. Repita para criar quantos níveis quiser.

**Passo 5 — Organize**
Arraste as caixas para onde achar melhor. As linhas acompanham automaticamente.

**Passo 6 — Dê cores**
Selecione uma caixa e toque em uma bolinha colorida. Use cores para separar categorias.

**Passo 7 — Ajuste a visão**
Toque em **⤢** para enquadrar o mapa inteiro na tela.

Tudo é salvo sozinho. Você não precisa fazer nada para guardar o trabalho.

---

## 6. Trabalhando com caixas

### 6.1 Criar caixas

Há quatro formas de criar uma caixa:

| Forma | Como fazer | Resultado |
|---|---|---|
| **Nó solto** | Botão **＋ Nó** | Caixa nova no centro da tela, sem ligação |
| **Filho** | Selecione uma caixa e toque em **↳ Filho** (ou tecla `Tab`) | Caixa ligada, à direita da selecionada, com a mesma cor |
| **Irmão** | Selecione uma caixa e toque em **⇣ Irmão** (ou `Shift+Enter`) | Caixa ligada ao mesmo pai. Se a caixa não tiver pai, a nova aparece logo abaixo |
| **Pela bolinha** | Arraste a bolinha da lateral direita para um espaço vazio | Caixa nova na posição onde você soltou, já ligada |

O Mapear procura um espaço livre para não sobrepor caixas existentes.

### 6.2 Selecionar uma caixa

Toque ou clique na caixa. Uma borda roxa indica a seleção. Toque no fundo para remover a seleção. Para selecionar várias caixas de uma vez, veja a [seção 7](#7-selecionando-uma-ou-várias-caixas).

### 6.3 Editar o texto

**Como entrar na edição:**
- Dê **dois toques** (ou duplo clique) na caixa; ou
- Selecione a caixa e toque em **✎ Editar**; ou
- Selecione a caixa e pressione `Enter`.

**Durante a edição:**

| Ação | Como fazer |
|---|---|
| Salvar o texto | `Enter`, ou toque fora da caixa |
| Quebrar a linha | `Shift+Enter` |
| Salvar e sair | `Esc` |
| Salvar e criar uma caixa filha | `Tab` |

**Detalhes úteis:**
- A caixa cresce automaticamente conforme o texto.
- Ao colar um texto, o Mapear cola sempre como **texto simples**, sem formatação externa.
- O corretor ortográfico do navegador funciona durante a edição.
- Se você criar uma caixa e sair **sem escrever nada**, ela é descartada automaticamente.
- Cada caixa aceita até 5.000 caracteres.

### 6.4 Mover caixas

Arraste a caixa com o dedo ou com o mouse. As linhas ligadas a ela acompanham o movimento em tempo real.

Para mover **várias caixas ao mesmo tempo**, como um grupo ligado ou uma região do mapa, selecione-as antes (veja a [seção 7](#7-selecionando-uma-ou-várias-caixas)) e arraste qualquer uma delas: todas se movem juntas e mantêm a posição relativa entre si.

### 6.5 Ajustar a largura

Com a caixa selecionada, arraste o **canto inferior direito** (o marcador roxo em forma de "L"). A largura pode variar de 80 a 520 pixels. A altura se ajusta sozinha ao texto, então um texto longo pode ser acomodado alargando a caixa.

### 6.6 Duplicar uma caixa ou um grupo

Use a duplicação para criar rapidamente caixas parecidas, como itens de uma mesma categoria, sem precisar digitar e formatar de novo.

**Como duplicar:**
1. Selecione a caixa (ou várias caixas, veja a seção 7).
2. Toque em **⧉ Duplicar** (ou pressione `Ctrl+D`, ou `⌘D` no Mac).

**Ao duplicar uma única caixa:**
- Surge uma cópia com o **mesmo texto, a mesma cor e a mesma largura**.
- A cópia aparece levemente abaixo e à direita do original. Se o espaço estiver ocupado, ela procura o próximo lugar livre.
- A cópia fica **selecionada**, pronta para você editar, mover ou duplicar de novo.
- A cópia **não herda as ligações** do original. Ela nasce solta e você a liga onde quiser.

**Ao duplicar um grupo de caixas:**
- Cada caixa do grupo é copiada com texto, cor e largura.
- As **ligações que existem entre as caixas do grupo também são copiadas**, então o grupo inteiro é reproduzido com a mesma estrutura.
- As ligações entre o grupo e caixas de fora **não** são copiadas.
- O grupo copiado aparece **abaixo do original**, mantendo a posição relativa das caixas, em um espaço livre.
- O novo grupo fica selecionado, pronto para ser movido para onde você quiser.

Em ambos os casos, a duplicação pode ser desfeita com **↶ Voltar**.

**Dica:** duplique um ramo inteiro (uma caixa com seus filhos) para reaproveitar uma estrutura que se repete, como as etapas de cada fase de um projeto.

### 6.7 Excluir uma caixa

Selecione a caixa (ou um grupo de caixas) e toque em **🗑 Excluir** (ou pressione `Delete` ou `Backspace`). As linhas ligadas às caixas excluídas também são removidas. Se excluir sem querer, toque em **↶ Voltar**.

---

## 7. Selecionando uma ou várias caixas

O Mapear permite trabalhar com **uma caixa** ou com **várias caixas ao mesmo tempo**. Isso facilita mover grupos inteiros, reorganizar regiões do mapa, pintar uma categoria de uma só vez e duplicar ou excluir blocos.

### 7.1 Selecionar uma caixa

Toque ou clique na caixa. Uma borda roxa indica a seleção. Com uma única caixa selecionada, todas as ferramentas ficam disponíveis: **↳ Filho**, **⇣ Irmão**, **✎ Editar**, **⧉ Duplicar**, cores e **🗑 Excluir**, além da bolinha de ligação e do marcador de largura.

### 7.2 Selecionar várias caixas

Há três maneiras, e você pode combiná-las.

**Maneira 1 — Modo "Vários" (ideal para celular e tablet)**

1. Toque no botão **⬚ Vários** na barra inferior. Ele fica destacado em roxo, indicando que o modo está ligado.
2. **Toque nas caixas** que quer incluir. Cada toque marca uma caixa. Tocar de novo em uma caixa marcada a **desmarca**.
3. Ou **arraste o dedo sobre o fundo** para desenhar um retângulo tracejado: todas as caixas que o retângulo tocar são marcadas.
4. Para encerrar, toque em **⬚ Vários** novamente.

> No modo "Vários", arrastar o fundo com um dedo desenha o retângulo de seleção em vez de mover a tela. Para mover ou ampliar a tela nesse modo, use **dois dedos** (movimento de pinça).

**Maneira 2 — Teclado e mouse (computador)**

| Ação | Como fazer |
|---|---|
| Marcar ou desmarcar uma caixa | `Shift` + clique na caixa (também funciona com `Ctrl`) |
| Selecionar uma região | Segure `Shift` e arraste no fundo para desenhar o retângulo |
| Selecionar todas as caixas | `Ctrl+A` (`⌘A` no Mac) |

**Maneira 3 — Somando à seleção atual**

Tanto o toque no modo "Vários" quanto o `Shift` **acrescentam** caixas ao que já está selecionado. Você pode, por exemplo, laçar uma região e depois marcar ou desmarcar caixas individuais para ajustar o grupo.

Quando há mais de uma caixa selecionada, todas ficam com a borda roxa e o botão **⬚ Vários** mostra a quantidade (por exemplo, *4 caixas*).

### 7.3 O que dá para fazer com várias caixas selecionadas

| Ação | Resultado |
|---|---|
| **Arrastar** qualquer caixa do grupo | Todas se movem juntas, mantendo a posição relativa. As ligações acompanham |
| **⧉ Duplicar** ou `Ctrl+D` | O grupo é copiado, **incluindo as ligações entre as caixas do grupo** |
| **Bolinhas coloridas** | Todas as caixas do grupo recebem a cor escolhida |
| **🗑 Excluir** ou `Delete` | Todas as caixas do grupo e suas ligações são removidas |
| **↶ Voltar** | Desfaz a ação aplicada ao grupo inteiro de uma só vez |

Algumas ferramentas valem para **uma caixa por vez** e ficam ocultas quando há várias selecionadas: **↳ Filho**, **⇣ Irmão**, **✎ Editar**, a bolinha de ligação e o ajuste de largura. Para usá-las, selecione apenas uma caixa.

### 7.4 Voltar a uma única caixa ou limpar a seleção

| Ação | Resultado |
|---|---|
| Tocar (sem arrastar) em uma caixa do grupo, fora do modo "Vários" | Mantém só essa caixa selecionada |
| Tocar em uma caixa marcada, no modo "Vários" | Desmarca essa caixa |
| Tocar no fundo vazio | Limpa a seleção |
| Tecla `Esc` | Limpa a seleção |

### 7.5 Exemplos de uso

- **Mover um ramo inteiro:** use o modo "Vários", laço sobre a caixa e seus filhos e arraste. A estrutura inteira se desloca sem perder as ligações.
- **Abrir espaço no mapa:** selecione todas as caixas de um lado e afaste-as para criar lugar para novas ideias.
- **Pintar uma categoria:** marque as caixas do mesmo assunto e toque em uma cor.
- **Reaproveitar uma estrutura:** selecione um bloco, duplique e depois edite os textos da cópia.
- **Limpar uma área:** laço sobre as caixas que não servem mais e toque em **🗑 Excluir**.

---

## 8. Trabalhando com ligações

As ligações mostram como as ideias se relacionam. Cada ligação é uma linha curva com uma seta que vai da caixa de **origem** para a de **destino**.

### 8.1 Ligar duas caixas existentes

1. Toque na caixa de origem para selecioná-la. Uma **bolinha roxa com "+"** aparece na lateral direita. No computador, ela também aparece ao passar o mouse sobre a caixa.
2. **Arraste a bolinha** até a caixa de destino. Durante o arrasto, uma linha tracejada acompanha seu dedo e a caixa de destino é destacada.
3. Solte sobre a caixa de destino. A ligação é criada.

### 8.2 Criar uma caixa nova já ligada

Arraste a bolinha e **solte em um espaço vazio**. Uma caixa nova nasce naquele ponto, já ligada à origem e pronta para receber o texto.

### 8.3 Regras das ligações

- Uma caixa não pode ser ligada a ela mesma.
- Duas caixas só podem ter **uma** ligação entre elas, em qualquer direção. Se você tentar repetir, o Mapear avisa.
- As linhas escolhem sozinhas o melhor lado de cada caixa (lateral, em cima ou embaixo), conforme a posição relativa das duas.

### 8.4 Selecionar uma linha

Toque sobre a linha. A área de toque é generosa, então não é preciso acertar o traço exato. A linha selecionada fica roxa e os botões **⇄ Inverter** e **🗑 Excluir** aparecem.

### 8.5 Inverter a direção da seta

Selecione a linha e toque em **⇄ Inverter**. A origem e o destino trocam de lugar.

### 8.6 Excluir uma ligação

Selecione a linha e toque em **🗑 Excluir**. Apenas a linha é removida. As caixas continuam no mapa.

---

## 9. Cores

Selecione uma caixa (ou várias) e toque em uma das bolinhas coloridas da barra de ferramentas. A bolinha com borda escura indica a cor atual. Quando as caixas selecionadas têm cores diferentes, nenhuma bolinha fica marcada, e a cor escolhida é aplicada a todas.

| Cor | Nome | Sugestão de uso |
|---|---|---|
| ⚪ Branco/cinza | Neutro | Títulos, anotações gerais |
| 🔴 Vermelho | Conflito | Problemas, riscos, obstáculos, pendências críticas |
| 🟠 Laranja | Cena | Etapas, ações, passos de um processo |
| 🟡 Amarelo | Ideia | Ideias soltas, dúvidas, possibilidades |
| 🟢 Verde | Personagem | Pessoas, papéis, responsáveis |
| 🔵 Azul | Local | Lugares, contextos, ambientes |
| 🟣 Roxo | Tema | Conceitos, categorias, mensagens |

**Importante:** os nomes são apenas sugestões. Você pode atribuir qualquer significado a cada cor e usar o seu próprio código. Ao passar o cursor sobre uma bolinha, o nome sugerido aparece. Na exportação do esboço em texto, o nome da cor é incluído como etiqueta (por exemplo, `[Conflito]`).

**Dica:** caixas criadas com **↳ Filho**, **⇣ Irmão** ou arrastando a bolinha herdam a cor da caixa de origem, o que facilita manter uma categoria inteira na mesma cor.

---

## 10. Navegação: mover a tela e zoom

| Ação | Celular e tablet | Computador |
|---|---|---|
| **Mover a tela** | Arraste o fundo com um dedo | Arraste o fundo com o mouse |
| **Ampliar e reduzir** | Pinça com dois dedos | Roda do mouse, sobre o ponto desejado |
| **Zoom pelos botões** | **−** e **＋** na barra superior | **−** e **＋** na barra superior |
| **Ver o mapa inteiro** | Botão **⤢** | Botão **⤢** ou `Ctrl+0` |

**Detalhes:**
- O zoom vai de **20% a 300%**.
- O zoom pela roda do mouse e pela pinça acontece **em torno do ponto onde você está**, o que permite aproximar exatamente a região de interesse.
- O botão **⤢** enquadra todas as caixas, com margem confortável, e usa uma animação suave.
- O Mapear **lembra a posição e o zoom de cada mapa**. Ao reabrir, você volta ao ponto onde parou.

---

## 11. Desfazer e refazer

| Ação | Botão | Teclado |
|---|---|---|
| Desfazer | **↶ Voltar** | `Ctrl+Z` (`⌘Z` no Mac) |
| Refazer | **↷ Refazer** | `Ctrl+Shift+Z` ou `Ctrl+Y` |

- Cada mapa guarda até **150 passos** enquanto está aberto.
- São registrados como passos: criar, duplicar, excluir, mover (inclusive grupos), redimensionar, editar texto, mudar cor, ligar e inverter.
- Mover a tela, dar zoom e selecionar caixas **não** entram no histórico.
- Os botões ficam esmaecidos quando não há nada para desfazer ou refazer.
- O histórico é reiniciado ao trocar de mapa ou fechar o aplicativo, mas o **conteúdo continua salvo**.

---

## 12. Tema claro e escuro

O botão de tema fica na barra superior, ao lado dos controles de zoom. Ele não tem texto, apenas um ícone:

| Ícone | Significado |
|---|---|
| ☀ **Sol** | O tema atual é o **claro**. Toque para ir ao escuro |
| 🌙 **Lua** | O tema atual é o **escuro**. Toque para voltar ao claro |

**Como funciona:**
- O Mapear **sempre abre no tema claro** na primeira vez.
- Ao escolher o escuro, a preferência **fica salva** e é aplicada automaticamente nas próximas aberturas.
- A troca é instantânea e vale para todos os mapas.
- A barra de status do celular e a tela de abertura do aplicativo instalado acompanham o tema.

**Quando usar o escuro:** ambientes com pouca luz, uso noturno ou preferência pessoal. O tema escuro reduz o brilho da tela e pode ser mais confortável para os olhos à noite.

---

## 13. Gerenciando vários mapas

Abra o menu **☰** para ver a lista dos seus mapas.

| Ação | Como fazer |
|---|---|
| **Abrir um mapa** | Toque no nome dele na lista |
| **Criar um mapa novo** | Toque em **＋ Novo mapa**. Ele nasce com uma caixa **Novo nó** |
| **Renomear o mapa aberto** | Toque no nome na barra superior, digite o novo nome e confirme |
| **Excluir um mapa** | Toque em **🗑** ao lado do mapa e confirme |

**Observações:**
- A lista mostra a quantidade de caixas de cada mapa.
- O mapa aberto aparece destacado.
- **Excluir um mapa é definitivo** e não pode ser desfeito. Exporte antes, se tiver dúvida.
- Se você excluir todos os mapas, o Mapear cria automaticamente um mapa novo com uma caixa **Novo nó**.
- O nome do mapa aceita até 80 caracteres.

**Sugestão de organização:** crie um mapa para cada projeto ou assunto. Para trabalhos grandes, use mapas diferentes para cada área, em vez de um único mapa enorme.

---

## 14. Exportar, importar e backup

Todos os recursos de arquivo ficam no menu **☰**.

### 14.1 Exportar mapa (.json)

Salva o mapa **completo** (caixas, textos, cores, posições, ligações e posição da tela) em um arquivo chamado `nome-do-mapa.mapear.json`.

**Para que serve:**
- **Backup** de segurança.
- **Transferir** o mapa para outro aparelho.
- **Compartilhar** com outra pessoa que também use o Mapear.

### 14.2 Exportar esboço (.md)

Gera um **texto em tópicos** a partir do mapa, pronto para ser colado em um editor de texto, documento, e-mail ou anotações.

**Como o esboço é montado:**
- As caixas que não recebem nenhuma seta são os **pontos de partida**.
- Os filhos de cada caixa aparecem **de cima para baixo**, na ordem em que estão na tela. Por isso, organize verticalmente a sequência desejada.
- Caixas coloridas recebem uma etiqueta com o nome da cor, por exemplo `[Conflito]`.
- Caixas com várias linhas de texto mantêm as quebras.
- Caixas ligadas em círculo aparecem marcadas com `↺`, para o esboço não se repetir infinitamente.
- Caixas soltas, sem ligações, também aparecem no esboço.

**Exemplo de resultado:**

```markdown
# Viagem de férias

- Viagem de férias
  - [Local] Destino
  - Hospedagem
    - Hotel
    - [Ideia] Pousada
  - [Conflito] Orçamento
```

### 14.3 Importar mapa (.json)

Escolha um arquivo exportado pelo Mapear. O mapa importado é **adicionado** à sua lista e **não substitui** os existentes. O Mapear valida o arquivo e avisa se ele for inválido.

### 14.4 Levar mapas para outro aparelho

Os dados **não sincronizam sozinhos** entre aparelhos. Para transferir:

1. No aparelho de origem, exporte o mapa em `.json`.
2. Envie o arquivo para o outro aparelho (e-mail, mensagem, nuvem ou cabo).
3. No aparelho de destino, abra **☰ → Importar mapa (.json)** e escolha o arquivo.

### 14.5 Rotina de backup recomendada

Como os dados ficam no navegador do aparelho, faça backup com regularidade:

- Exporte o `.json` ao concluir cada sessão importante.
- Guarde os arquivos em um serviço de nuvem ou em outro dispositivo.
- Antes de limpar dados do navegador ou trocar de aparelho, exporte todos os seus mapas.

---

## 15. Atalhos de teclado

### Com uma caixa selecionada

| Tecla | Ação |
|---|---|
| `Enter` | Editar o texto |
| `Tab` | Criar caixa filha |
| `Shift+Enter` | Criar caixa irmã |
| `Ctrl+D` (`⌘D`) | Duplicar a caixa |
| `Delete` ou `Backspace` | Excluir |
| `Esc` | Remover a seleção |

### Com várias caixas selecionadas

| Tecla | Ação |
|---|---|
| `Ctrl+D` (`⌘D`) | Duplicar o grupo, com as ligações internas |
| `Delete` ou `Backspace` | Excluir o grupo |
| `Esc` | Limpar a seleção |

### Com uma linha selecionada

| Tecla | Ação |
|---|---|
| `Delete` ou `Backspace` | Excluir a ligação |

### Em qualquer momento

| Tecla | Ação |
|---|---|
| `Tab` (sem seleção) | Criar uma caixa nova no centro |
| `Ctrl+Z` (`⌘Z`) | Desfazer |
| `Ctrl+Shift+Z` ou `Ctrl+Y` | Refazer |
| `Ctrl+0` | Ajustar o mapa à tela |
| `Ctrl+A` (`⌘A`) | Selecionar todas as caixas |
| `Shift` + clique em uma caixa | Marcar ou desmarcar a caixa na seleção |
| `Shift` + arrastar no fundo | Desenhar um retângulo de seleção |

### Durante a edição do texto

| Tecla | Ação |
|---|---|
| `Enter` | Salvar |
| `Shift+Enter` | Quebrar a linha |
| `Esc` | Salvar e sair |
| `Tab` | Salvar e criar uma caixa filha |

> No Mac, use `⌘` no lugar de `Ctrl`.

---

## 16. Modelos de uso

Estas estruturas servem de inspiração. Monte-as do seu jeito.

### 16.1 Planejamento de projeto

- **Centro:** nome do projeto.
- **Primeiro nível:** Objetivos, Prazos, Equipe, Recursos, Riscos.
- **Segundo nível:** tarefas dentro de cada área.
- **Cores:** vermelho para riscos, verde para pessoas responsáveis, laranja para etapas.

### 16.2 Estudo e resumo

- **Centro:** matéria ou capítulo.
- **Primeiro nível:** grandes tópicos.
- **Segundo nível:** definições, exemplos, fórmulas.
- **Cores:** amarelo para dúvidas, roxo para conceitos-chave.
- **Resultado:** exporte o esboço `.md` como resumo para revisão.

### 16.3 Brainstorming

1. Escreva o tema no centro.
2. Crie muitas caixas rapidamente com **＋ Nó** ou **↳ Filho**, sem julgar as ideias.
3. Agrupe arrastando as caixas parecidas para perto umas das outras.
4. Ligue as ideias relacionadas.
5. Marque as melhores com uma cor de destaque.

### 16.4 Estrutura de texto, roteiro ou história

- **Centro:** título ou premissa.
- **Primeiro nível:** capítulos, atos ou seções.
- **Segundo nível:** cenas, tópicos e argumentos, **de cima para baixo na ordem em que aparecem**.
- **Resultado:** o esboço `.md` já sai na ordem para virar a base do texto.

### 16.5 Fluxo ou processo

- Use **＋ Nó** para cada etapa e ligue-as com setas na sequência.
- Use **⇄ Inverter** se criar uma seta no sentido contrário ao desejado.
- Use cores para diferenciar decisões, ações e resultados.

### 16.6 Planejamento de reunião ou evento

- **Centro:** nome do evento.
- **Ramos:** Pauta, Participantes, Local, Materiais, Pendências.
- **Dica:** use **⧉ Duplicar** para criar vários itens de lista com a mesma cor e largura.

---

## 17. Boas práticas

- **Frases curtas.** O mapa serve para enxergar a estrutura. Textos longos cabem melhor em um documento.
- **Uma ideia por caixa.** Isso facilita reorganizar e ligar.
- **Do geral para o específico.** Comece pelos grandes temas e vá detalhando.
- **Use cores com critério.** Poucas cores, com significados claros, comunicam melhor do que muitas cores aleatórias.
- **Alinhe verticalmente a sequência.** Se você pretende exportar o esboço, organize a ordem desejada de cima para baixo.
- **Duplique em vez de redigitar.** Para itens do mesmo tipo, **⧉ Duplicar** economiza tempo.
- **Mova em grupo.** Para reorganizar, selecione um ramo inteiro e arraste. É mais rápido e preserva as ligações.
- **Pinte em lote.** Selecione todas as caixas de uma categoria e aplique a cor uma única vez.
- **Use vários mapas.** Mapas pequenos e focados são mais fáceis de entender do que um mapa gigante.
- **Faça backup com frequência.** Exporte o `.json` regularmente.
- **Use ⤢ para ter a visão geral.** Isso ajuda a perceber lacunas, excessos e caixas esquecidas.

---

## 18. Publicação e atualização

Esta seção é para quem hospeda o próprio Mapear.

### 18.1 Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `mapear`).
2. Envie para a **raiz** do repositório todos os arquivos listados na [seção 22](#22-estrutura-dos-arquivos).
3. Acesse **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)` e salve.
6. Aguarde de 1 a 2 minutos. O endereço será:
   `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`

> O Mapear usa caminhos relativos, portanto funciona dentro de subpastas como `/mapear/`. O GitHub Pages usa HTTPS, requisito para instalar um aplicativo web.

### 18.2 Publicar usando o GitHub Desktop

1. Copie todos os arquivos para a pasta local do repositório, na raiz.
2. No GitHub Desktop, escreva uma mensagem de commit e clique em **Commit to main**.
3. Clique em **Push origin**.

### 18.3 Atualizar depois de publicado

Sempre que você alterar qualquer arquivo do aplicativo:

1. Abra o arquivo `sw.js`.
2. Na linha `const CACHE = '...';`, altere o **número no final do nome** (por exemplo, aumente-o em uma unidade). Isso avisa os aparelhos de que há conteúdo novo.
3. Envie as alterações ao GitHub.
4. Nos aparelhos, abra o aplicativo **duas vezes**: a primeira abertura baixa a novidade em segundo plano e a segunda já a utiliza.

Seus mapas **não são apagados** durante as atualizações.

---

## 19. Solução de problemas

| Problema | Solução |
|---|---|
| O botão "Instalar o app" não aparece | Use o menu do navegador (**Instalar app** ou **Adicionar à tela inicial**). No iPhone, a instalação só é possível pelo Safari, em **Compartilhar**. Confirme que o endereço começa com `https://` |
| A tela abre em branco | Verifique se todos os arquivos estão na raiz do repositório e se os nomes estão exatamente corretos, em minúsculas |
| Alterei um arquivo e nada mudou | Altere o número do cache no `sw.js` (seção 18.3) e abra o aplicativo duas vezes |
| O teclado não abre ao dar dois toques (iPhone) | Selecione a caixa e toque em **✎ Editar** |
| Não consigo ligar duas caixas | Selecione a caixa de origem e arraste a **bolinha roxa** da lateral direita. Se já houver ligação entre as duas, o Mapear avisa |
| Não consigo selecionar uma linha | Toque exatamente sobre o traço ou muito perto dele. Se necessário, aproxime com zoom |
| Os botões de ferramentas sumiram | Eles dependem da seleção. Selecione uma caixa, um grupo ou uma linha |
| **Filho**, **Irmão** e **Editar** sumiram | Essas ferramentas valem para uma caixa por vez. Toque em uma só caixa para selecioná-la |
| Arrastar o fundo não move a tela | O modo **⬚ Vários** está ligado e o arrasto desenha o retângulo de seleção. Mova a tela com dois dedos ou desligue o modo |
| Não consigo desmarcar uma caixa do grupo | Ligue o modo **⬚ Vários** (ou segure `Shift`) e toque nela. Para limpar tudo, toque no fundo ou use `Esc` |
| A seleção por retângulo pegou caixas demais | Basta tocar nas caixas indesejadas no modo **⬚ Vários** para desmarcá-las |
| Não vejo todos os botões da barra inferior | Deslize a barra para os lados |
| A caixa duplicada não apareceu onde eu esperava | A cópia procura um espaço livre perto do original. Use **⤢** para ver o mapa inteiro |
| Meus mapas sumiram | Os dados ficam no navegador do aparelho. Limpar os dados do site, usar aba anônima ou trocar de navegador ou aparelho faz os mapas "sumirem". Importe seu backup `.json` |
| Aparece o aviso de armazenamento cheio ou bloqueado | Libere espaço no aparelho ou saia da navegação anônima. Exporte o `.json` por segurança |
| O download não funciona no aplicativo instalado | Abra o Mapear no navegador comum, exporte por lá e depois volte ao aplicativo |
| O tema voltou para o claro | A preferência fica guardada no navegador. Limpar os dados do site apaga essa escolha. Toque no botão de tema novamente |

---

## 20. Perguntas frequentes

**Preciso de conta ou de internet?**
Não. O Mapear não tem conta nem cadastro. Depois do primeiro acesso, funciona totalmente offline.

**Meus mapas ficam salvos automaticamente?**
Sim. Cada alteração é gravada no aparelho em instantes. Ao sair do aplicativo, o salvamento é feito imediatamente.

**Posso usar os mesmos mapas no celular e no computador?**
Sim, por meio de **exportar** e **importar**. Não há sincronização automática.

**Existe limite de caixas?**
Não há limite fixo. Mapas muito grandes (milhares de caixas) podem ficar mais lentos. Prefira dividir em vários mapas.

**Posso selecionar várias caixas ao mesmo tempo?**
Sim. Use o botão **⬚ Vários** (toque nas caixas ou arraste um retângulo no fundo) ou, no computador, `Shift`+clique, `Shift`+arrastar e `Ctrl+A`. Veja a seção 7.

**A caixa duplicada copia as ligações?**
Ao duplicar uma única caixa, não: a cópia leva texto, cor e largura, e nasce sem ligações. Ao duplicar um grupo, as ligações entre as caixas do grupo são copiadas, e as ligações com caixas de fora não.

**Como movo um conjunto de caixas ligadas sem desmontar o mapa?**
Selecione todas elas (modo **⬚ Vários** ou retângulo de seleção) e arraste qualquer uma. Todas se movem juntas e as ligações acompanham.

**Posso mudar a altura da caixa?**
A altura é automática e acompanha o texto. Para uma caixa mais baixa, aumente a largura.

**Posso exportar o mapa como imagem?**
Não há exportação em imagem. Use **⤢** para enquadrar o mapa e faça uma captura de tela.

**Como volto a um estado anterior depois de várias alterações?**
Use **↶ Voltar** repetidamente. O histórico guarda até 150 passos enquanto o mapa estiver aberto.

**Posso usar o Mapear no tema escuro por padrão?**
Ele sempre abre no claro na primeira vez. Depois de você escolher o escuro, essa escolha fica salva neste aparelho.

---

## 21. Privacidade, segurança e limites

### Privacidade

- O Mapear **não possui servidor, conta ou cadastro**.
- Seus textos **nunca saem do seu aparelho**, a menos que você exporte um arquivo e o envie a alguém.
- Não há rastreamento, anúncios nem coleta de dados.
- O aplicativo solicita ao navegador armazenamento **persistente**, para reduzir o risco de os dados serem apagados automaticamente.

### Segurança dos dados

- Os dados ficam no armazenamento local do navegador, associados ao endereço do aplicativo.
- Importações de arquivos passam por validação e limpeza, o que protege contra arquivos malformados.
- O texto das caixas é sempre tratado como texto simples, nunca como código.

### Limites

| Item | Limite |
|---|---|
| Texto de uma caixa | 5.000 caracteres |
| Nome do mapa | 80 caracteres |
| Largura da caixa | 80 a 520 pixels |
| Zoom | 20% a 300% |
| Histórico de desfazer | 150 passos por mapa aberto |
| Seleção | Uma caixa, um grupo de caixas ou uma linha por vez |
| Sincronização entre aparelhos | Manual, por exportar e importar |

---

## 22. Estrutura dos arquivos

Todos os arquivos ficam na **raiz** do repositório.

| Arquivo | Função |
|---|---|
| `index.html` | Estrutura da página, barras e menu |
| `style.css` | Aparência e temas claro e escuro |
| `app.js` | Lógica: mapas, caixas, ligações, zoom, histórico, salvamento, exportação |
| `sw.js` | Armazena o aplicativo para funcionar offline |
| `manifest.webmanifest` | Dados de instalação (nome, cores, ícones) |
| `icon-180.png` | Ícone para iPhone e iPad |
| `icon-192.png` | Ícone do aplicativo |
| `icon-512.png` | Ícone do aplicativo em alta resolução |
| `icon-maskable-512.png` | Ícone adaptável do Android |
| `README.md` | Este manual |

---

## 23. Glossário

| Termo | Definição |
|---|---|
| **Backup** | Cópia de segurança dos seus mapas, feita pela exportação em `.json` |
| **Caixa / Nó** | Retângulo que contém uma ideia |
| **Cache** | Cópia do aplicativo guardada no aparelho para uso offline |
| **Duplicar** | Criar uma cópia de uma caixa, com texto, cor e largura iguais |
| **Esboço** | Texto em tópicos gerado a partir do mapa |
| **Exportar** | Salvar o mapa ou o esboço em um arquivo |
| **Filho / Pai / Irmão** | Relações entre caixas ligadas por setas |
| **Importar** | Trazer um mapa de um arquivo `.json` para o aplicativo |
| **Grupo** | Conjunto de caixas selecionadas ao mesmo tempo |
| **Laço / retângulo de seleção** | Retângulo tracejado desenhado no fundo para marcar várias caixas de uma vez |
| **Ligação** | Linha com seta entre duas caixas |
| **Mapa mental** | Diagrama que organiza ideias ao redor de um tema central |
| **Offline** | Funcionamento sem conexão com a internet |
| **PWA** | Aplicativo web que pode ser instalado e funcionar offline |
| **Seleção** | Caixa, grupo de caixas ou linha em destaque que recebe a próxima ação |
| **Tela infinita** | Área de desenho sem limites, navegável por arraste e zoom |
| **Tema** | Aparência clara ou escura do aplicativo |
| **Zoom** | Ampliação ou redução da visualização do mapa |

---

**Mapear** — organize suas ideias com clareza.
