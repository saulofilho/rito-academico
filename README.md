# rito-academico — O rito

**O percurso acadêmico no Brasil, da iniciação científica ao pós-doutorado.**

Projeto de iniciação científica que estuda como se forma uma pesquisadora ou um pesquisador no Brasil: graduação com IC, mestrado, doutorado, pós-doutorado e carreira. O resultado público é um guia aberto, publicado no GitHub Pages.

🔗 **Guia:** https://saulofilho.github.io/rito-academico/
📄 **Plano de trabalho:** [`plano/plano-de-trabalho.md`](plano/plano-de-trabalho.md)

---

## Sumário

- [Pergunta](#pergunta)
- [Objetivos](#objetivos)
- [O que o guia cobre](#o-que-o-guia-cobre)
- [Método](#método)
- [Cronograma](#cronograma)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Rodar localmente](#rodar-localmente)
- [Publicar no GitHub Pages](#publicar-no-github-pages)
- [Regras do projeto](#regras-do-projeto)
- [Estado atual](#estado-atual)
- [Fontes](#fontes)
- [Como contribuir](#como-contribuir)
- [Licença](#licença)

---

## Pergunta

Quais são as etapas, os requisitos formais e os requisitos não escritos para ir da graduação a uma carreira de pesquisa no Brasil? E onde as pessoas ficam pelo caminho?

## Objetivos

1. **Mapear** cada etapa: entrada, duração, financiamento, produtos exigidos e saída.
2. **Medir** o funil com dados públicos da CAPES e do CNPq em três grandes áreas: Ciências Exatas e da Terra, Ciências Humanas e Ciências da Saúde.
3. **Ouvir** quem está no caminho, com um questionário e entrevistas aprovados por comitê de ética.
4. **Comparar** brevemente com o PhD dos EUA e o doutorado europeu.
5. **Publicar** o guia e a base de dados sob licença aberta.

## O que o guia cobre

| Seção | Conteúdo |
|---|---|
| 01 · Percurso | As 7 etapas: IC no ensino médio, graduação + IC, mestrado acadêmico, mestrado profissional, doutorado, pós-doutorado, carreira |
| 02 · Bolsas | Valores mensais por nível e agência, com fonte e data de consulta |
| 03 · Funil | Matrículas e titulações por nível (em coleta; só entram números gerados pelos scripts) |
| 04 · Estruturas | Glossário: CAPES, CNPq, FAPs, Lattes, Sucupira, Qualis, orientador, qualificação, banca, dedicação exclusiva |
| 05 · Regras não escritas | O que se aprende por fora; será revisado com os relatos coletados |
| 06 · Lá fora | Comparação rápida Brasil × EUA × Europa |
| 07 · Sobre | Origem e método do guia |

## Método

Estudo descritivo de métodos mistos, em três frentes:

1. **Análise documental.** O corpus é a Resolução CNE/CES nº 7/2017, os editais de IC, as regras de bolsas da CAPES, as chamadas de pós-doutorado e os regimentos de seis programas de pós-graduação. São dois por área, um com nota CAPES 4 e outro com nota 6 ou 7. Cada etapa ganha uma ficha padronizada.
2. **Dados quantitativos.** As fontes são o GEOCAPES, os Dados Abertos CAPES/Sucupira, os painéis de fomento do CNPq e os estudos do CGEE. Os indicadores são matriculados e titulados por nível, área e região, tempo até a titulação e bolsas por nível. Tudo é calculado por scripts em Python versionados no repositório.
3. **Questionário e entrevistas.** A meta é cerca de 100 respostas anônimas e de 6 a 10 entrevistas semiestruturadas, com análise temática. Nada é coletado antes da aprovação do CEP pela Plataforma Brasil.

**Limitação declarada:** os dados públicos descrevem estoques anuais, não acompanham pessoas. O funil compara níveis; não mede evasão individual.

## Cronograma

Vigência de 1º/9/2026 a 31/8/2027 (ciclo PIBIC).

| Período | Atividade |
|---|---|
| set–nov/2026 | Revisão de literatura, submissão ao CEP |
| out–dez/2026 | Análise documental |
| nov/2026–fev/2027 | Coleta e tratamento dos dados CAPES/CNPq |
| jan–mar/2027 | Questionário e entrevistas |
| fev/2027 | **Relatório parcial** |
| mar–mai/2027 | Análise e cruzamento das frentes |
| abr–jun/2027 | Redação e publicação do guia |
| jun–jul/2027 | Resumo e painel para o congresso de IC |
| ago/2027 | **Relatório final** |

## Estrutura do repositório

```
rito-academico/
├── index.html                 # o guia (site estático, um arquivo)
├── favicon.svg
├── plano/
│   └── plano-de-trabalho.md   # plano no formato de edital PIBIC/CNPq
├── .nojekyll                  # Pages serve os arquivos como estão
├── .gitignore
├── LICENSE
└── README.md
```

Pastas previstas conforme o projeto avançar:

```
dados/brutos/      # downloads da CAPES/CNPq, sem edição manual
dados/tratados/    # CSVs gerados pelos scripts
scripts/           # Python que gera os indicadores e os gráficos do funil
documentos/        # fichas por etapa da análise documental
relatorios/        # relatório parcial e final
```

## Rodar localmente

Não há build nem dependências. Basta servir a pasta:

```bash
python3 -m http.server 8951
```

e abrir http://localhost:8951.

## Publicar no GitHub Pages

1. Crie o repositório **`rito-academico`** vazio no GitHub, sem README, licença ou `.gitignore`.
2. Ligue o repositório local e envie:

   ```bash
   git remote add origin git@github.com:saulofilho/rito-academico.git
   git push -u origin main
   ```

3. No GitHub, abra **Settings → Pages**. Em *Build and deployment* escolha **Source: Deploy from a branch**, **Branch: `main`**, pasta **`/ (root)`**, e salve.
4. Em um ou dois minutos o guia fica em https://saulofilho.github.io/rito-academico/.

O arquivo `.nojekyll` desliga o Jekyll, então o Pages publica os arquivos exatamente como estão.

## Regras do projeto

- **Nenhum número sem fonte.** Todo valor no guia vem acompanhado da fonte e da data de consulta.
- **Números do funil vêm dos scripts.** Nunca se digitam à mão; o dado bruto fica em `dados/brutos/` e o script que o transforma fica versionado.
- **Ética antes da coleta.** Nenhum questionário ou entrevista antes do parecer do CEP; dados de pessoas são anonimizados antes de qualquer publicação.
- **Datar tudo.** Bolsas e editais mudam; o guia mostra a data da última revisão.

## Estado atual

- [x] Plano de trabalho redigido (faltam nome do estudante, orientador e as referências da revisão de literatura)
- [x] Primeira versão do guia publicada (percurso, bolsas, glossário, regras não escritas, comparação)
- [x] Valores de bolsa conferidos em 6/12/2026: CAPES mestrado R$ 2.100 e doutorado R$ 3.100; PIBIC R$ 700; PIBIC-EM R$ 300
- [ ] Confirmar os valores do CNPq para mestrado, doutorado e pós-doutorado na tabela oficial
- [ ] Submeter ao CEP
- [ ] Baixar e tratar os dados do GEOCAPES e da Sucupira; gerar o funil
- [ ] Aplicar o questionário e as entrevistas
- [ ] Revisar as regras não escritas com os relatos

## Fontes

- CAPES — [FAQ de bolsas, maio de 2026](https://www.gov.br/capes/pt-br/centrais-de-conteudo/documentos/FAQ6demaiode2026.pdf)
- CNPq — [Programa PIBIC](https://www.gov.br/cnpq/pt-br/acesso-a-informacao/acoes-e-programas/programas/programas-ict/pibic)
- Editais PIBIC 2026: [CNEN](https://www.gov.br/crcnne/pt-br/assuntos/noticias/selecao-para-bolsistas-de-iniciacao-cientifica-e-tecnologica-terminam-em-09-de-agosto/EDITAL06_PIBIC_PROPBIC_20261.pdf), [UFMG](https://www.ufmg.br/prpq/noticia/resultados-finais-editais-cnpq-graduacao/), [UFV (PIBIC-EM)](https://www2.dti.ufv.br/sisppg/files/portal/edital_PIBICEmCNPq2026.pdf)
- [GEOCAPES](https://geocapes.capes.gov.br) e [Dados Abertos CAPES](https://dadosabertos.capes.gov.br)
- Resolução CNE/CES nº 7, de 11 de dezembro de 2017 (normas da pós-graduação *stricto sensu*)

## Como contribuir

Correções são bem-vindas, principalmente valores de bolsa desatualizados, regras de programas e relatos de percurso. Abra uma *issue* dizendo o que está errado, qual a fonte e a data da consulta.

## Licença

- **Conteúdo** (textos do guia e do plano): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br)
- **Código** (HTML, CSS e futuros scripts): MIT

Os detalhes estão em [`LICENSE`](LICENSE).
