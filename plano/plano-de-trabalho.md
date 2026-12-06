# PLANO DE TRABALHO — INICIAÇÃO CIENTÍFICA (PIBIC/CNPq)

| Campo | Preenchimento |
|---|---|
| **Título do projeto** | O rito: o percurso acadêmico no Brasil, da iniciação científica ao pós-doutorado |
| **Estudante** | _[nome, curso, matrícula]_ |
| **Orientador(a)** | _[nome, departamento, link do Lattes]_ |
| **Grande área (CNPq)** | Ciências Humanas — Educação (Política Educacional / Ensino Superior) |
| **Vigência** | 1º/9/2026 a 31/8/2027 (12 meses) |
| **Palavras-chave** | pós-graduação; formação de pesquisadores; iniciação científica; políticas de fomento; trajetória acadêmica |

---

## 1. Resumo

A formação de pesquisadores no Brasil percorre uma sequência de etapas pouco explicada a quem está no começo: iniciação científica (IC), trabalho de conclusão de curso, mestrado, doutorado, pós-doutorado e, por fim, a carreira docente ou de pesquisa. Cada etapa tem regras próprias de entrada, duração, financiamento e conclusão, espalhadas por editais, regimentos e portarias. Este projeto vai (i) sistematizar essas regras em um mapa único; (ii) descrever, com dados públicos da CAPES e do CNPq, quantas pessoas passam por cada etapa e quanto tempo levam, em três grandes áreas; e (iii) registrar, por questionário e entrevistas, as exigências não escritas percebidas por estudantes. O produto final é um guia aberto, *O rito*, publicado na web, acompanhado da base de dados e dos relatórios exigidos pelo programa.

## 2. Introdução e justificativa

O sistema brasileiro de pós-graduação *stricto sensu* é regulado nacionalmente (Resolução CNE/CES nº 7/2017) e avaliado pela CAPES a cada quatro anos, com notas de 3 a 7 que condicionam o funcionamento dos programas e a distribuição de bolsas. O financiamento das etapas vem de agências diferentes — CNPq (IC, bolsas de produtividade, pós-doutorado), CAPES (mestrado, doutorado, doutorado sanduíche) e fundações estaduais de amparo à pesquisa (FAPs) —, com valores e regras que mudam por edital.

Para quem está na graduação, essa informação está fragmentada. A decisão de seguir carreira acadêmica costuma depender de capital informal: ter um orientador que explique o caminho, conhecer alguém que já passou pela seleção, saber o que é a Plataforma Lattes antes de precisar dela. Essa assimetria tende a favorecer estudantes que já vêm de famílias ou redes ligadas à universidade.

Justifica-se, portanto, um trabalho que (a) reúna as regras formais em linguagem acessível, (b) mostre com dados onde está a evasão ao longo do percurso e (c) torne explícitas as regras não escritas. O tema também é pertinente para a própria IC: o estudante pesquisa, de forma metódica, a trajetória que está começando.

## 3. Objetivos

### 3.1 Objetivo geral

Descrever o percurso de formação de pesquisadores no Brasil, da IC ao pós-doutorado, nas suas dimensões normativa, quantitativa e vivida, e publicar um guia aberto com os resultados.

### 3.2 Objetivos específicos

1. Sistematizar, para cada etapa, as regras de entrada, a duração, as fontes e os valores de financiamento, os produtos exigidos e as condições de conclusão.
2. Construir, com dados abertos da CAPES (GEOCAPES e Dados Abertos/Sucupira) e do CNPq, indicadores de matrícula, titulação e tempo médio até a titulação para três grandes áreas: Ciências Exatas e da Terra, Ciências Humanas e Ciências da Saúde.
3. Aplicar um questionário a estudantes de IC, mestrado e doutorado e realizar entrevistas semiestruturadas sobre motivações, financiamento, dificuldades e intenção de seguir na carreira.
4. Comparar brevemente o modelo brasileiro com o PhD nos Estados Unidos e com o doutorado europeu pós-Bolonha.
5. Publicar o guia *O rito* e a base de dados sob licença aberta.

## 4. Metodologia

**Desenho:** estudo descritivo de métodos mistos, com três frentes que se cruzam na etapa de análise.

### 4.1 Análise documental

- **Corpus:** Resolução CNE/CES nº 7/2017; chamadas e editais vigentes de IC (CNPq), as regras de bolsas da CAPES, os editais de pós-doutorado (CNPq e FAPs) e os regimentos de seis programas de pós-graduação, dois em cada grande área, escolhidos por nota CAPES (um com nota 4 e um com nota 6 ou 7 por área).
- **Procedimento:** ficha padronizada por etapa, com os campos entrada, duração, financiamento, valor, produtos, banca e prazos; a tabela final é versionada com a data de consulta de cada fonte.

### 4.2 Dados quantitativos

- **Fontes:** GEOCAPES; Dados Abertos CAPES (discentes e titulados por programa); painéis de fomento do CNPq; estudos do Centro de Gestão e Estudos Estratégicos (CGEE) sobre mestres e doutores.
- **Indicadores:** matriculados e titulados por nível, área e região; tempo médio até a titulação; bolsas concedidas por nível. O resultado é um "funil" do percurso.
- **Ferramentas:** Python (pandas) e scripts versionados, para que cada número do guia possa ser reproduzido a partir do dado bruto.
- **Limitação:** os dados mostram fluxos agregados, não trajetórias individuais. O funil é uma comparação entre estoques, não um acompanhamento de coortes, e o guia dirá isso de forma explícita.

### 4.3 Questionário e entrevistas

- **Questionário on-line**, anônimo, com meta de 100 respostas entre estudantes de IC, mestrado e doutorado da instituição, divulgado por listas de programas e coletivos de pós-graduandos.
- **Entrevistas semiestruturadas:** entre 6 e 10, cobrindo as etapas (IC, mestrado, doutorado, pós-doc, docente recém-concursado). São gravadas com consentimento, transcritas e analisadas por análise temática.
- **Aspectos éticos:** submissão ao Comitê de Ética em Pesquisa pela Plataforma Brasil no 1º mês. A coleta com pessoas só começa após a aprovação. Os participantes assinam um TCLE, e os dados são anonimizados antes de qualquer publicação.

## 5. Cronograma (set/2026 – ago/2027)

| Atividade | S | O | N | D | J | F | M | A | M | J | J | A |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Revisão de literatura | ● | ● | ● |  |  |  |  |  |  |  |  |  |
| Submissão ao CEP / ajustes | ● | ● |  |  |  |  |  |  |  |  |  |  |
| Análise documental (fichas por etapa) |  | ● | ● | ● |  |  |  |  |  |  |  |  |
| Coleta e tratamento de dados CAPES/CNPq |  |  | ● | ● | ● | ● |  |  |  |  |  |  |
| Questionário e entrevistas |  |  |  |  | ● | ● | ● |  |  |  |  |  |
| **Relatório parcial** |  |  |  |  |  | ● |  |  |  |  |  |  |
| Análise e cruzamento das frentes |  |  |  |  |  |  | ● | ● | ● |  |  |  |
| Redação e publicação do guia |  |  |  |  |  |  |  | ● | ● | ● |  |  |
| Resumo e painel para o congresso de IC |  |  |  |  |  |  |  |  |  | ● | ● |  |
| **Relatório final** |  |  |  |  |  |  |  |  |  |  |  | ● |

## 6. Resultados esperados

1. Uma tabela-mapa do percurso, com as etapas, as regras e o financiamento, datada e com fontes.
2. Uma base de dados aberta em CSV e os scripts que geram os indicadores.
3. O guia público *O rito*, em site estático.
4. Relatório parcial, relatório final e apresentação no congresso de IC da instituição.
5. Um resumo expandido ou artigo curto submetido a um evento da área de Educação.

## 7. Atividades do bolsista

- Ler e fichar a literatura e os documentos normativos.
- Baixar, limpar e analisar os dados públicos sob orientação.
- Aplicar o questionário, conduzir e transcrever entrevistas.
- Redigir os relatórios e o guia; apresentar os resultados.
- Manter o Currículo Lattes atualizado e participar das reuniões do grupo de pesquisa.

## 8. Referências (conferir edições e datas antes de submeter)

BRASIL. Ministério da Educação. Conselho Nacional de Educação. Câmara de Educação Superior. **Resolução nº 7, de 11 de dezembro de 2017**. Estabelece normas para o funcionamento de cursos de pós-graduação *stricto sensu*. Brasília, DF, 2017.

CAPES. **Plano Nacional de Pós-Graduação (PNPG) 2011–2020**. Brasília, DF: CAPES, 2010.

CAPES. **GEOCAPES**: sistema de informações georreferenciadas. Brasília, DF. Disponível em: https://geocapes.capes.gov.br. Acesso em: _[data]_.

CAPES. **Dados Abertos CAPES**. Disponível em: https://dadosabertos.capes.gov.br. Acesso em: _[data]_.

CGEE — CENTRO DE GESTÃO E ESTUDOS ESTRATÉGICOS. **Brasil: mestres e doutores**. Brasília, DF: CGEE, _[edição mais recente]_.

CNPq. **Manual do bolsista de iniciação científica e tecnológica**. Brasília, DF: CNPq. Acesso em: _[data]_.

_[Acrescentar 3 a 5 artigos da área sobre evasão na pós-graduação, formação de pesquisadores e IC, levantados no SciELO e no Portal de Periódicos CAPES durante a revisão de literatura.]_
