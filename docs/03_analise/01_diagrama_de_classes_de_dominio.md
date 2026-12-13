# ETAPA 3: ANÁLISE DE SISTEMAS

---

> ## INSTRUÇÕES DE PREENCHIMENTO
>
> O objetivo desta etapa é traduzir o **Backlog Refinado (Etapa 2)** em uma modelagem orientada a objetos antes de iniciar o código. Siga este fluxo enxuto em **3 passos conectados**:
>
> 1. **Cartões CRC (Classe - Responsabilidade - Colaborador)**:
>    - Identifique as classes candidatas a partir dos **substantivos** relevantes das suas Histórias de Usuário (`HU-XXX`).
>    - Para cada classe, defina suas **Responsabilidades** (o que ela _sabe_ e o que ela _faz_) e seus **Colaboradores** (outras classes com as quais precisa interagir para cumprir seu papel).
> 2. **Modelo de Domínio (Diagrama de Classes de Análise)**:
>    - Converta os Cartões CRC em um Diagrama de Classes UML:
>      - O que a classe _sabe_ → **Atributos**
>      - O que a classe _faz_ → **Operações principais**
>      - _Colaboradores_ → **Associações** (com **multiplicidades** obrigatórias: `1`, `0..*`, `1..*`)
> 3. **Diagrama de Sequência (1 a 2 Fluxos Críticos)**:
>    - Escolha apenas a(s) história(s) de prioridade **🔴 CRÍTICA** que representam o núcleo do MVP.
>    - Valide na prática se as colaborações definidas no CRC conseguem executar o caminho feliz e ao menos **1 cenário de exceção** (bloco `alt`) do Gherkin da Etapa 2.
> 4. **Imagens**:
>    - Salve os diagramas em `./docs/03_analise/img/` e referencie-os no documento com `![Descrição](./docs/03_analise/img/nome-do-arquivo.png)`.

---

## 1. CARTÕES CRC (ANÁLISE DE RESPONSABILIDADES)

> **Foco:** Descobrir e validar as classes do domínio de forma rápida antes de desenhar a UML. Evite criar classes "faz-tudo" (baixa coesão) ou classes sem função clara.

### Exemplo de Preenchimento (baseado na `HU-001`)

#### Cartão CRC: `Usuario`

| Responsabilidades (O que sabe / O que faz)               | Colaboradores        |
| :------------------------------------------------------- | :------------------- |
| Conhece seu nome, e-mail, senha (hash) e status da conta | `ServicoNotificacao` |
| Valida formato de e-mail e força da senha                |                      |
| Autentica credenciais de acesso                          |                      |

#### Cartão CRC: `ServicoNotificacao`

| Responsabilidades (O que sabe / O que faz)         | Colaboradores |
| :------------------------------------------------- | :------------ |
| Envia e-mail de confirmação de cadastro ao usuário | `Usuario`     |

---

### Cartões CRC do Projeto

> **Instrução:** Duplique o bloco abaixo para cada classe essencial do MVP.

#### Cartão CRC: `[NomeDaClasse]`

| Responsabilidades (O que sabe / O que faz) | Colaboradores           |
| :----------------------------------------- | :---------------------- |
| [O que sabe: dados essenciais]             | `[ClasseColaboradora1]` |
| [O que faz: ações/validações de negócio]   | `[ClasseColaboradora2]` |

> **Validação rápida do CRC:**
>
> - [ ] Cada classe possui um papel único e bem definido (não está sobrecarregada)?
> - [ ] Todo colaborador listado realmente existe como um Cartão CRC (ou é um sistema externo)?
> - [ ] Todas as entidades citadas nas `HU` do MVP foram contempladas?

---

## 2. MODELO DE DOMÍNIO (DIAGRAMA DE CLASSES DE ANÁLISE)

> **Foco:** Consolidar visualmente os Cartões CRC acima em um diagrama UML do problema de negócio, sem detalhes prematuros de framework ou banco de dados.  
> **Localização da imagem:** `./docs/03_analise/img/modelo-dominio.png`

![Modelo de Domínio - MVP](./docs/03_analise/img/modelo-dominio.png)

> **Validação rápida:**
>
> - [ ] Todas as classes e colaborações dos Cartões CRC aparecem no diagrama com os mesmos nomes?
> - [ ] Não há classes desconectadas (órfãs)?
> - [ ] Todas as associações possuem multiplicidade definida nas duas pontas?

---

## 3. DIAGRAMA DE SEQUÊNCIA (FLUXO CRÍTICO DO MVP)

> **Foco:** Demonstrar a troca de mensagens entre o ator, a interface e as classes do domínio no fluxo principal do sistema, testando na prática as colaborações do CRC.  
> **História modelada:** `HU-001` — [Nome da História Crítica]  
> **Localização da imagem:** `./docs/03_analise/img/seq-hu001.png`

![Diagrama de Sequência - HU-001](./docs/03_analise/img/seq-hu001.png)

> **Validação rápida:**
>
> - [ ] Os nomes das classes e mensagens batem com os Cartões CRC e o Modelo de Domínio?
> - [ ] O bloco `alt` (alternativo) reflete um cenário de exceção documentado no Gherkin da Etapa 2?
> - [ ] As interações respeitam os RNFs definidos na Etapa 1?

_(Repita a Seção 3 apenas se houver um segundo fluxo `🔴 CRÍTICA` indispensável.)_

[⬅ Anterior](../../README.md) | [Próximo ➡](99_video_etapa_3.md)
