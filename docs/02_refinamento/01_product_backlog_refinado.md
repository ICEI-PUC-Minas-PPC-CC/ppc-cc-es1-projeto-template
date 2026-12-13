<<<<<<< HEAD

# PRODUCT BACKLOG

## 1. Product Backlog Itens

> O objetivo desta tarefa é elaborar a versão preliminar do backlog do produto, contendo dez funcionalidades que atendam às necessidades do usuário. Utilize os modelos de tabela a seguir.

| #   | Persona (Quem) | Dor/Necessidade (Por Quê) | Expectativa (Para Quê) | Funcionalidade (O Quê - Ação) |
| --- | -------------- | ------------------------- | ---------------------- | ----------------------------- |
| F1  |                |                           |                        |                               |
| F2  |                |                           |                        |                               |
| F3  |                |                           |                        |                               |
| F4  |                |                           |                        |                               |
| F5  |                |                           |                        |                               |
| F6  |                |                           |                        |                               |
| F7  |                |                           |                        |                               |
| F8  |                |                           |                        |                               |
| F9  |                |                           |                        |                               |
| F10 |                |                           |                        |                               |

## 2. Revisão Técnica, UX e Negócios

> Avalie as funcionalidades listadas na tabela anterior com base em quatro perspectivas: Valor para o Negócio, Esforço Técnico de Implementação, Experiência do Usuário (UX) e Nível de Confiança (O quê / Como).

**Métricas:**

- **Valor de Negócio:** `$` (Baixo) a `$$$` (Alto)
- **Esforço Técnico:** `E` (Baixo) a `EEE` (Alto)
- **Valor UX:** ❤️ (Baixo) a ❤️❤️❤️ (Alto)
- **Confiança:** 🟢 (Alto), 🟡 (Médio), 🔴 (Baixo)

| #       | Esforço Técnico | Valor UX | Valor de Negócio | Nível de Confiança (O que/Como) |
| :------ | :-------------- | :------- | :--------------- | :------------------------------ |
| **F1**  | $$$             | EEE      | ❤️❤️❤️           | 🟢 Alto/Médio                   |
| **F2**  | $$              | EE       | ❤️❤️             | 🟡 Médio/Médio                  |
| **F3**  | $               | E        | ❤️               | 🔴 Baixo/Médio                  |
| **...** |                 | ...      | ...              | ...                             |
| **F10** | $               | E        | ❤️               | 🔴 Baixo/Médio                  |

### Justificativas

> Justifique a análise da tabela acima para cada funcionalidade, explicando a racionalidade por trás das métricas atribuídas.

- **F1:** Justificativa da racionalidade.
- **F2:** Justificativa da racionalidade.
- **F3:** Justificativa da racionalidade.
- **...**
- **F10:** Justificativa da racionalidade.

## 3. Product Backlog Itens (priorizado)

> Liste os itens do backlog do produto, priorizados conforme as regras do sequenciador vistas em aula. Ordene-os da maior para a menor prioridade dentro de cada onda.

**Regras do Sequenciador:**

- **Regra 1:** Uma onda pode conter, no máximo, três funcionalidade.
- **Regra 2:** Uma onda não pode conter mais de uma funcionalidade em vermelho.
- **Regra 3:** Uma onda não pode conter três funcionalidades em amarelo e vermelho.
- **Regra 4:** A soma de esforço dos cartões não pode ultrapassar cinco Es.
- **Regra 5:** A soma de valor dos cartões de uma onda não pode ser menos de quatro $s e quatro corações.
- **Regra 6:** Se um cartão depende de outro cartão, esse outro deve estar em alguma onda anterior.

| #       | Esforço<br>Técnico | Valor<br>UX | Valor de<br>Negócio | Nível de Confiança <br> (O que/Como) | Nível de Confiança <br>(O que/Como) | Onda |
| :------ | :----------------- | :---------- | :------------------ | :----------------------------------- | :---------------------------------- | ---- |
| -       |                    |             |                     |                                      |                                     |      |
| -       |                    |             |                     |                                      |                                     |      |
| -       |                    |             |                     |                                      |                                     |      |
| **...** |                    | ...         | ...                 | ...                                  |                                     |      |
| -       |                    |             |                     |                                      |                                     |      |

## 4. Especificação Suplementar de Requisitos Não Funcionais

> Especifique os requisitos não funcionais do produto de software, certificando-se de que atendam aos critérios SMART.

| Requisito não-funcional | Descrição                                                                                                 | Categoria       | Prioridade |
| :---------------------- | :-------------------------------------------------------------------------------------------------------- | :-------------- | :--------- |
| RNF.1                   | O tempo de resposta para todas as operações de pesquisa por palavra-chave não deverá exceder a 5 segundos | Desempenho      | Alta       |
| RNF.2                   | O produto de software deverá ser compatível com o navegador Chrome (versão >= 100).                       | Suportabilidade | Alta       |

---

# [⬅ Anterior](01_visao_do_produto.md) | [Próximo ➡](99_video_etapa_1.md)

# ETAPA 2: BACKLOG DO PRODUTO REFINADO

---

> ## INSTRUÇÕES DE PREENCHIMENTO

> 1. **Para cada Funcionalidade do MVP**:
>
> - Quebre em 3–5 **histórias de usuário**
> - Para cada história, escreva:
>   - ID único (ex: `HU-001`, `HU-002`)
>   - Descrição no formato da Connextra
>   - De 3 a 4 critérios de aceitação em Gherkin (Dado que-Quando-Então)
>   - Estimativa (Planning Poker: 1, 2, 3, 5, 8, 13 pontos)
> - Referência para o(s) wireframes da funcionalidade
>
> 2. Crie Wireframes:
>
> - Salve as imagens em `./img/` (ex: `wireframe-nome-da-funcionalidade.png`)
> - Referencie-as no documento com sintaxe `![Descrição](./img/wireframe-nome-da-funcionalidade.png)`
>
> 3. Valide com INVEST:
>
> - Cada história é **independente**? (Podem ser desenvolvidas em qualquer ordem? Ou há dependências?)
> - É **negociável**? (Há espaço para discussão com o cliente/product owner?)
> - É **valiosa**? (Entrega valor direto ao usuário ou negócio?)
> - É **estimável**? (A equipe consegue estimar esforço?)
> - É **pequena**? (Cabe em um sprint, \~2-3 dias de desenvolvimento?)
> - É **testável**? (Há critérios de aceitação claros e observáveis?)

---

## 1\. Artefatos da Etapa 1

Consulte os seguintes artefatos da etapa anterior para alinhar o contexto e as decisões que fundamentarão esta etapa.

| Artefato                 | Localização                                                                          | Propósito                                                |
| :----------------------- | :----------------------------------------------------------------------------------- | :------------------------------------------------------- |
| **Visão do Produto**     | [`../01_descoberta/01_visao_do_produto.md`](../01_descoberta/01_visao_do_produto.md) | Estabelece a proposta de valor e diferencial competitivo |
| **Personas**             | [`../01_descoberta/02_personas.md`](../01_descoberta/02_personas.md)                 | Define os públicos-alvo, dores e expectativas            |
| **Product Backlog (v1)** | [`../01_descoberta/03_product_backlog.md`](../01_descoberta/03_product_backlog.md)   | Lista as funcionalidades preliminares e sua priorização  |

---

## 2\. BACKLOG DO PRODUTO REFINADO

> **Esta tabela consolida todas as histórias de usuário** do MVP, priorizada por funcionalidades e sequência de desenvolvimento.

### 2.1 Legenda de prioridade da tabela

- 🔴 **CRÍTICA**: Essencial para MVP; sem ela o produto não funciona
- 🟠 **ALTA**: Muito importante; afeta experiência do usuário ou negócio significativamente
- 🟡 **MÉDIA**: Importante; agrega valor complementar
- 🟢 **BAIXA**: Implementar se houver tempo no sprint

### 2.2. Tabela Consolidada

| ID         | Funcionalidade | História de Usuário (Conextra)                                  | Prioridade | Estimativa | Status          |
| :--------- | :------------- | :-------------------------------------------------------------- | :--------- | :--------- | :-------------- |
| **HU-001** | FN-01          | Como um \[Persona\], eu quero \[ação\], para que \[benefício\]. | 🔴 CRÍTICA | 8          | ⬜ Não iniciado |
| **HU-002** | FN-01          | Como um \[Persona\], eu quero \[ação\], para que \[benefício\]. | 🔴 CRÍTICA | 5          | ⬜ Não iniciado |
| **HU-003** | FN-01          | Como um \[Persona\], eu quero \[ação\], para que \[benefício\]. | 🟠 ALTA    | 3          | ⬜ Não iniciado |
| **...**    | ...            | ...                                                             | ...        | ...        | ...             |

> **Instruções para preenchimento:**

> - Preencha uma linha por história de usuário
> - Use os IDs `HU-001`, `HU-002`, etc., em sequência (mantendo rastreabilidade)
> - Coluna "Funcionalidade": Referencie a seção do documento (ex: `FN-01`, `FN-02`)
> - Coluna "Estimativa": Use Fibonacci (1, 2, 3, 5, 8, 13); 8–13 significa história muito grande, considere decomposição
> - Coluna "Status": Use ⬜ Não iniciado \| 🟨 Em Progresso \| ✅ Concluído \| 🟥 Bloqueado

---

## 2.3. ESPECIFICAÇÃO DETALHADA DAS HISTÓRIAS DE USUÁRIO

> **Padrão obrigatório:** Cada história deve seguir a estrutura abaixo. Duplique a seção para cada história.

### FN-01: \[Nome da Funcionalidade\]

> **Valor de Negócio:** \[Descreva por que esta funcionalidade importa para o negócio e usuários\]

#### HU-001:

**Descrição (Padrão Connextra):**

```
Como um(a) [PERSONA],
eu quero [AÇÃO / FUNCIONALIDADE],
para que [BENEFÍCIO / VALOR DE NEGÓCIO].
```

**Exemplo prático:**

```
Como um usuário visitante,
eu quero criar uma conta de acesso com e-mail e senha,
para que possa acessar as funcionalidades personalizadas da plataforma.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [ ] Depende de: \[HU-XXX\]

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD \- Gherkin):**

```gherkin
História: Criar conta de usuário

  Cenário 1: Usuário cria conta com dados válidos
    Dado que o usuário está na página de registro
    E o e-mail "user@example.com" não está registrado no sistema
    Quando o usuário preenche os campos:
      | Campo | Valor |
      | Email | user@example.com |
      | Senha | Senha@123 |
      | Confirmação de Senha | Senha@123 |
    E clica no botão "Criar Conta"
    Então o sistema valida os dados
    E cria uma nova conta no banco de dados
    E exibe mensagem de sucesso: "Conta criada com sucesso!"
    E redireciona para a página de login

  Cenário 2: Usuário tenta criar conta com e-mail já registrado [Exceção]
    Dado que o e-mail "existing@example.com" já está registrado
    Quando o usuário tenta registrar uma conta com e-mail "existing@example.com"
    Então o sistema valida o e-mail
    E exibe mensagem de erro: "E-mail já registrado"
    E não cria nova conta
    E mantém o usuário na página de registro

  Cenário 3: Usuário tenta criar conta com senha fraca [Validação]
    Dado que o usuário está na página de registro
    Quando o usuário preenche os campos:
      | Campo | Valor |
      | Email | newuser@example.com |
      | Senha | 123 |
      | Confirmação de Senha | 123 |
    E clica no botão "Criar Conta"
    Então o sistema valida a força da senha
    E exibe mensagem de erro: "Senha deve ter no mínimo 8 caracteres"
    E não cria nova conta

  Cenário 4: Senhas não conferem [Validação]
    Dado que o usuário está preenchendo o formulário de registro
    Quando o usuário preenche:
      | Campo | Valor |
      | Email | newuser@example.com |
      | Senha | Senha@123 |
      | Confirmação de Senha | Senha@124 |
    E clica no botão "Criar Conta"
    Então o sistema valida a confirmação de senha
    E exibe mensagem de erro: "As senhas não conferem"
    E não cria nova conta
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-nome-da-funcionalidade.png`

![Wireframe - Nome da Funcionalidade](./img/wireframe-nome-da-funcionalidade.png)

---

> **Instruções:** Duplique a seção de cada história (HU-001, HU-002, etc.) para todas as funcionalidades e histórias do seu MVP.

[⬅ Anterior](../../README.md) | [Próximo ➡](99_video_etapa_2.md)
