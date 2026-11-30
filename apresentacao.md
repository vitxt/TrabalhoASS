---
marp: true
theme: default
paginate: true
backgroundColor: #F7FAFC


style: |
  @import url('https://fonts.googleapis.com/css2?family=Fira+Sans:ital,wght@0,200..900;1,200..900&display=swap');
  section {
   font-family: 'Fira Sans', sans-serif;
    font-weight: 350;
    font-size: 26px;
    color: #3F5150;
    line-height: 1.6;
    padding: 110px 90px 70px 75px;
    display: flex !important;
    flex-direction: column;
    justify-content: center !important;
    position: relative;
  }
  
  /* CAPA */
  section.lead {
    justify-content: center !important;
    align-items: flex-start !important;
    text-align: left;
    padding: 80px 90px 60px 90px;
  }
  
  /* SLIDES CENTRALIZADOS */
  section.center {
    justify-content: center !important;
    align-items: center !important;
    text-align: center !important;
  }
  
  section.center h1,
  section.center h2 {
    position: static;
    margin: 0 0 20px 0;
  }
  
  /* H1 */
  h1 {
    font-size: 47px;
    font-weight: 380;
    color: #123F46;
  }
  
  /* BARRA SUPERIOR E H2 */
  h2 {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    box-sizing: border-box;
    padding: 3px 30px;
    margin: 0;
    font-size: 32px;
    font-weight: 400;
    color: #F7FAFC;
    background-color: #10383e;
  }
  
  /* LISTAS */
  ul {
    list-style-type: disc;
  }
  
  ul li::marker {
    font-size: 0.6em;
    color: #2c2c2c;
  }
  
  /* COLUNAS */
  .columns {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  
  /* DESTAQUES */
  strong {
    font-weight: 420;
  }
  
  blockquote {
    font-size: 1.5em;
    color: #5b4f4f;
  }
  
  /* TÍTULOS DA CAPA */
  section.lead h2 {
    position: static;
    width: auto;
    padding: 0;
    margin-top: 20px;
    color: #123F46;
    background: transparent;
  }
  
  section.lead h3 {
    color: #222B3A;
    font-size: 30px;
    font-weight: 400;
    margin-top: 12px;
  }
  
  /* H3 */
  h3 {
    font-size: 27px;
    font-weight: 400;
    color: #222B3A;
    margin: 12px 0;
  }
  

  /* LINKS */
  a {
    color: #548B8C;
  }
  
  a:hover {
    color: #286A70;
  }
  
  /* LINKS NO RODAPÉ DA CAPA */
  section.lead .rodape-links {
    position: absolute;
    bottom: 22px;
    left: 0;
    width: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 18px;
    font-size: 19px;
  }
  
  section.lead .rodape-links a {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    color: #548B8C;
    text-decoration: none;
  }
  
  section.lead .rodape-links img {
    width: 34px;
    height: 34px;
    object-fit: contain;
  }
  
  section.lead .rodape-links .separador {
    color: #A0AAA7;
  }

    /* BLOCO DE CÓDIGO */
  pre {
    background-color: transparent !important;
    border: none !important;
    padding: 0 !important;
    box-shadow: none !important;
  }


  /* BLOCO DE CÓDIGO */
  pre {
    background-color: transparent !important;
    border: none !important;
    padding: 0 !important;
    box-shadow: none !important;
  }

  pre code {
    display: block;
    background: transparent !important;
    font-family: 'Fira Code', 'Consolas', monospace !important;
    font-size: 16px !important;
    font-weight: 500 !important;
    line-height: 1.45 !important;
  }

  /* CORES DO GLEAM (ALTO CONTRASTE PARA FUNDO CLARO) */
  .gl-kw  { color: #7e22ce !important; font-weight: 600 !important; } /* pub, type, fn, case (Roxo) */
  .gl-tp  { color: #0f766e !important; font-weight: 600 !important; } /* Jogador, List, Int, True (Verde-petróleo) */
  .gl-fn  { color: #1d4ed8 !important; font-weight: 600 !important; } /* buscar_ambiente, ambiente_vazio (Azul royal) */
  .gl-var { color: #c2410c !important; } /* inventario, nome, primeiro, resto (Terracota) */
  .gl-op  { color: #e11d48 !important; font-weight: 700 !important; } /* ->, .., == (Carmesim) */
  .gl-br  { color: #b45309 !important; font-weight: 600 !important; } /* { } ( ) [ ] (Dourado escuro) */
  .gl-pn  { color: #475569 !important; font-weight: 600 !important; } /* : , . (Cinza grafite) */
  .gl-str { color: #15803d !important; } /* Strings (Verde folha) */
  .gl-cm  { color: #64748b !important; font-style: italic !important; } /* Comentários (Cinza) */

---

# Apresentação


<div class="columns">
  <div>

Universidade Estadual de Maringá
Departamento de Informática
Análise de Sistemas de Softwere



  </div>
  <div>

Prof. Dr. João Choma Neto
Arthur Spirandelli - 144136
Vitor Teodoro Correa - 143757


  </div>
</div>


---

## Apresentação do produto

**Plataforma de Conexão entre Empresas e Influenciadores / Criadores de Conteúdo**



Um SaaS marketplace que conecta empresas (Contratantes) a influenciadores digitais (Contratados).


Imagine um **aplicativo que conecta empresas a influenciadores digitais**.

- Do lado de um, tem a **empresa** que quer divulgar um produto ou serviço.
- Do lado de outro, tem o **influenciador** que cria conteúdo (vídeos, fotos, posts).
- No meio, tem a **plataforma**, que funciona como um intermediário seguro: ela publica vagas, guarda o dinheiro até o trabalho ser entregue e aprovado, e depois libera o pagamento.

É um **marketplace de campanhas publicitárias**, uma vitrine onde empresas anunciam o que precisam e influenciadores se candidatam.


---

## Apresentação do produto

Intermedia todo o ciclo de contratação de campanhas publicitárias.
Como funciona (visão geral):

- A empresa publica uma vaga/campanha no hub de oportunidades.
- O influenciador se candidata ou é convidado.
- As partes assinam contrato digital com cláusula LGPD.
- A empresa paga o valor bruto, que fica retido em custódia (escrow).
- O influenciador entrega o conteúdo.
- A empresa aprova (ou prazo expira → aprovação tácita).
- O pagamento líquido é liberado ao influenciador, com desconto da comissão de 12,5% da plataforma.
- Avaliação mútua de reputação ao final.
- Atores: Contratante, Contratado, Suporte Técnico, Gateway de Pagamentos.

---

## Caso de uso escolhido
**Identificador:** UC-004

**Nome:** Publicar Vaga de Campanha Publicitária

**Obs**.: Não é caso de uso de login nem de geração de relatórios.

**Objetivo:**

Permitir que a empresa anunciante crie e disponibilize no hub de oportunidades uma demanda de criação de conteúdo, definindo orçamento, nicho, prazo e requisitos, com cálculo automático do valor líquido ao influenciador (com desconto da comissão de 12,5%).

---

## Atores envolvidos e Pré-condições

<div class="columns">

<div>

**Atores envolvidos**

- **Contratante (Empresa):** Ator principal; publica a vaga.

- **Sistema (Plataforma):** Valida campos, calcula comissão e publica no catálogo.
- **Contratado (Influenciador):** Ator secundário; visualiza e candidata-se.

</div>

<div>

**Pré-condições**

- Contratante autenticado com perfil ativo.

- Sessão válida do usuário logado no front-end.

</div>

</div>

---

## Fluxo principal
**1.** O contratante seleciona a opção "Criar Nova Vaga".
**2.** O sistema apresenta o formulário com título, nicho, briefing, prazo e orçamento bruto.
**3.** O contratante preenche os campos e informa o valor bruto pretendido.
**4.** O sistema calcula automaticamente o valor líquido: Líquido = Bruto × 0,875 (RN-001).
**5.** O contratante confirma a publicação.
**6.** O sistema valida campos obrigatórios e publica a vaga no catálogo público.
**7.** A vaga fica disponível para visualização e candidaturas.


---

## Fluxos alternativos e Pós-condições



<div class="columns">

<div>

**Alternativos:**

- **Alt 1:** Encerramento ou edição da vaga antes de firmar contrato.
Exceções:

- **E1:** Orçamento bruto não informado ou inválido → HTTP 400.

- **E2:** Data limite anterior à data presente → impedido com alerta.

</div>

<div>

**Pós-condições**

- Vaga visível para toda a base de influenciadores.

- Vaga armazenada na tabela campaigns do SQLite.

- Valor líquido calculado e exposto na resposta da API.

</div>

</div>



---

## Regras de negócio aplicadas


| **Regra** | **Descrição** | **Onde implementada** |
| :--- | :--- | :--- |
| **RN-001** (Comissão 12,5%) | Plataforma retém 12,5% sobre o valor bruto; contratado recebe o líquido. | `backend/src/routes/campaigns.js` e `frontend/app.js` |
| **RN-004** (LGPD + Direitos de Imagem) | Dados pessoais protegidos; consentimento expresso. | `backend/src/database.js` (tabela `users`) |


---

## Regras de negócio aplicadas


**Como foram implementadas:**

- **Back-end:** ao listar/detalhar campanhas, calcula platform_fee = gross × 0,125 e net_budget = gross − fee.

- **Front-end:** calculadora em tempo real no modal de nova vaga mostra taxa e valor líquido ao digitar o orçamento.

---

## Requisitos funcionais e não funcionais


| **Requisito** | **Tipo** | **Atendido?** | **Como verificar** |
| :--- | :--- | :--- | :--- |
| **RF-004** — Publicação de Vaga pelo Contratante | Funcional |  Sim | Front-end → "Vagas & Campanhas" → "+ Publicar Vaga" → publicar → verificar no hub |
| **RF-005** — Consulta e Candidatura a Vagas | Funcional |  Sim | Contratado visualiza vaga publicada e clica em "Candidatar-se" |
| **RNF-003** — Tempo de Resposta (≤ 3s) | Não funcional |  Parcial | `GET /api/campaigns` responde em < 3s localmente |
| **RNF-005** — Usabilidade Mobile-First | Não funcional |  Sim | Interface responsiva em telas a partir de 360px |

---

## Diagrama de sequência

**Diagrama Mermaid mostrando:**

Usuário → Interface → API REST → Controlador → Banco de Dados → Resposta → Interface.

**Interações consideradas:**

- Usuário dispara a ação no front-end.
- Envio HTTP POST para /api/campaigns.
- Validação e persistência no SQLite.
- Aplicação da regra RN-001 no back-end.
- Resposta JSON e exibição da vaga publicada na interface.

---

## Diagrama de classes

**Classes destacadas:**

- Campaign (tabela de campanhas)
- User (tabela de usuários)
- Proposal (tabela de propostas/candidaturas)
- CampaignController (controlador Express)
- Database (camada de acesso ao SQLite)
- Relacionamentos: Campaign Controller gerencia Campaign e usa Database; Campaign referencia User; Campaign tem Proposals.

---


<div class="columns">

<div>

## Onde as classes estão implementadas (Back-end)/ (Front-end)


**Beck-end**
- **Classe** → Responsabilidade → Arquivo → Relacionamentos
- **Campaign** → `backend/src/database.js` 
- **User** → `backend/src/database.js` 
- **Proposal** → `backend/src/database.js` 
- **Campaign Controller** → `backend/src/routes/campaigns.js`
- **Database** → `backend/src/database.js`


</div>

<div>

**Front-end**

Interface SPA que consome a API e renderiza vagas.

- **Arquivo:** `frontend/app.js` (chama fetch(/api/campaigns)).
- **Arquivo:** `frontend/index.html` (modal "Publicar Nova Vaga").


</div>

</div>


---



## Demonstração do funcionamento (fluxo completo)
Passo a passo ao vivo:

- Abrir http://localhost:4000.
- Selecionar usuário "Contratante" no seletor superior.
- Ir para aba "Vagas & Campanhas".
- Clicar em "+ Publicar Vaga (RF-004)".
- Preencher formulário (título, nicho, briefing, prazo, orçamento bruto ex: R$ 3.000,00).
- Ver cálculo em tempo real (taxa 12,5% = R$ 375,00; líquido = R$ 2.625,00).
- Clicar em "Publicar Vaga".
- Ver vaga publicada no mural com valor líquido.
- Comando para rodar: cd backend && npm install && npm run seed && npm start

---

## Integração — Front-end

**Interface:** Modal "Publicar Nova Vaga de Campanha (RF-004)" — `frontend/index.html`.

Trecho que envia a requisição — `frontend/app.js` (evento submit do formulário, fetch POST para ${API_URL}/campaigns com Content-Type: application/json e corpo em JSON).

---


## Integração — Back-end

- Endpoint: POST /api/campaigns — backend/src/routes/campaigns.js.

- Recebe company_id, title, description, niche, budget_gross, deadline, requirements.

- Valida campos obrigatórios (senão retorna HTTP 400).

- Insere na tabela campaigns.

- Aplica regra RN-001 (comissão 12,5%) nos endpoints de listagem/detalhe.

- Responde JSON com dados da campanha criada (id, status: 'aberta', platform_fee, 
net_budget_for_creator).

---

## Integração — Banco de dados
SGBD: SQLite (backend/data.sqlite).
Tabelas envolvidas no UC-004:



| **Tabela** | **Colunas principais** | **Finalidade** |
| :--- | :--- | :--- |
| `users` | `id`, `name`, `email`, `role`, `niche`... | Armazena o contratante (`company_id`). |
| `campaigns` | `id`, `company_id`, `title`, `description`, `niche`, `budget_gross`, `deadline`, `requirements`, `status`, `created_at` | Armazena a vaga. |
| `proposals` | `id`, `campaign_id`, `creator_id`, `proposed_gross`, `proposed_net`, `status` | Armazena candidaturas. |




---

## Organização no Jira (tarefas e responsáveis)
Tabela com TASK-001 a TASK-012, responsável (Vitor ou Arthur), estado (Done) e funcionalidade.

**Exemplo:**

TASK-004 — Arthur Spirandelli — Done — Publicação de vaga (UC-004, RF-004) ← caso de uso apresentado.

----


## Concluído, pendente e problemas

**Concluído:** 
Todas as 12 tarefas implementadas (backend com 9 recursos de API, front-end SPA com 5 abas, banco SQLite com 10 tabelas, documentação em docs/).

**Pendente:** 
Nenhuma funcionalidade crítica do MVP.

**Problemas encontrados:**
Integração front-end/back-end exigiu ajuste de CORS e base URL da API.
Gateway de pagamentos (PCI-DSS) simulado como mock.
Validação de CPF/CNPJ e criptografia AES-256 simplificadas no MVP.



---

## Branches, commits e Pull Requests e Contribuição por integrante

<div class="columns">

<div>

**Branches, commits e Pull Requests**

Trabalho desenvolvido diretamente na branch main.

Não houve PRs formais (organização por tarefas no Jira + commits descritivos no Git).

Commits relacionados: dc1650d, 34664e0, 4a02a83, 6709c4a, 8a19aff ("fim do trabalho").

</div>

<div>

**Contribuição por integrante**

Vitor Teodoro Correa (RA 143757)	UC-001, UC-003, UC-005, UC-007, UC-009, UC-011, UC-012 (~50%)

Arthur Spirandelli (RA 144136)	UC-002, UC-004, UC-006, UC-008, UC-010 (~50%)

Ambos integraram front-end, back-end e documentação, com revisão mútua.


</div>

</div>

---


## Conclusão
**A demonstração conectou o que foi:**

Especificado (caso de uso UC-004, requisitos, regras de negócio, diagramas UML).
Planejado (tarefas TASK-004 no Jira).

Implementado (front-end app.js + index.html, back-end campaigns.js + database.js, banco SQLite).
Entregue (repositório GitHub, commits, documentação em docs/).

**O que funciona:** publicação de vaga com cálculo automático de comissão 12,5%, visualização no hub, integração completa front-end → API REST → SQLite.

---

<!-- _class: center -->
**Fim**
**Obrigado!**