# 📊 Organizador de Dados para o IRPF — Excel

Projeto desenvolvido como desafio de código do bootcamp **DIO**, com o objetivo de aplicar,
em uma ferramenta prática de Excel, os conceitos de organização de dados, validação de
entradas, navegação por menus e automação de cálculos vistos nas aulas.

A proposta: montar um **agregador de dados** que ajude qualquer pessoa a reunir, de forma
organizada e validada, as informações que normalmente são exigidas na Declaração de Ajuste
Anual do Imposto de Renda de Pessoa Física (IRPF) — sem transmitir a declaração em si, apenas
preparando os dados de apoio antes de lançá-los no programa oficial da Receita Federal.

> ⚠️ Este projeto é uma ferramenta de **organização pessoal de dados** para fins de estudo.
> Ele não substitui o programa oficial da Receita Federal nem qualquer orientação de um
> contador. Sempre confirme regras e limites vigentes no site da Receita Federal.

---

## 🎯 Objetivos do desafio

- Aplicar em um ambiente prático os conceitos de Excel abordados nas aulas (validação de
  dados, fórmulas, formatação condicional, hyperlinks, boas práticas de planilha);
- Documentar todo o processo de forma clara, estruturada e replicável;
- Usar o GitHub como ferramenta de compartilhamento da documentação técnica.

## ✅ Funcionalidades da planilha

- **Menu de navegação** — aba inicial com links internos (`HYPERLINK`) para cada seção da
  planilha e links externos rápidos para os principais serviços da Receita Federal
  (Meu Imposto de Renda, e-CAC, Perguntas e Respostas do IRPF, Consulta à Restituição).
- **Validação de dados (menus suspensos)** — colunas como *Tipo de Rendimento*, *Grupo de
  Bens*, *Tipo de Dívida* e *Grau de Parentesco* usam listas de validação (`Data Validation`),
  evitando erros de digitação e padronizando as categorias.
- **Cálculos automáticos** — totais por categoria (`SUM`, `SUMIF`), variação patrimonial
  (Bens ano atual − ano anterior) e um painel de **Resumo** consolidado que se atualiza
  sozinho conforme os dados são preenchidos.
- **Identidade visual consistente** — cabeçalhos padronizados, legenda de cores (célula de
  entrada × célula calculada) e fonte profissional (Arial) em toda a planilha.
- **Linha de exemplo** — cada aba de dados já vem com uma linha preenchida como modelo,
  mostrando o formato esperado de preenchimento.

## 🗂️ Estrutura da planilha

| Aba | Conteúdo |
|---|---|
| **Menu** | Ponto de partida, com links de navegação e atalhos externos |
| **Instrucoes** | Passo a passo de como usar a ferramenta |
| **Rendimentos** | Salários, pró-labore, aluguéis e demais recebimentos, classificados por tipo |
| **Bens_Direitos** | Imóveis, veículos, contas e aplicações, com variação patrimonial calculada |
| **Dividas_Onus** | Financiamentos, empréstimos e outros ônus |
| **Dependentes** | Dados dos dependentes e gastos com educação/saúde |
| **Pagamentos_Doacoes** | Pagamentos dedutíveis (saúde, educação, previdência) e doações |
| **Resumo** | Painel consolidado com os totais de todas as abas |

Arquivo disponível em: [`/planilha/Organizador_IRPF.xlsx`](./planilha/Organizador_IRPF.xlsx)

## 🖥️ Como usar

1. Baixe o arquivo `Organizador_IRPF.xlsx` e abra no Excel (ou no LibreOffice Calc / Google Sheets).
2. Comece pela aba **Menu** e use os links para navegar até a seção desejada.
3. Preencha apenas as **células em amarelo** — são os campos de entrada. As demais colunas
   contêm fórmulas e não devem ser editadas.
4. Nas colunas com seta de seleção, escolha sempre uma opção da lista suspensa.
5. Acompanhe os totais em tempo real na aba **Resumo**.
6. Use os links rápidos do Menu para consultar o e-CAC ou tirar dúvidas diretamente no site
   da Receita Federal.

## 🛠️ Tecnologias e conceitos aplicados

- Microsoft Excel (fórmulas `SUM`, `SUMIF`, `HYPERLINK`, formatação condicional e numérica)
- Validação de dados (listas suspensas)
- Boas práticas de organização de planilhas (separação clara entre dados de entrada e
  dados calculados, cores padronizadas, legenda)
- Git e GitHub para versionamento e documentação técnica em Markdown

## 📚 O que foi aprendido

- Como estruturar uma planilha para múltiplos usuários, distinguindo visualmente o que deve
  ser editado do que é calculado automaticamente;
- Como usar validação de dados para reduzir erros de entrada em formulários dentro do Excel;
- Como montar uma navegação amigável dentro de uma única planilha usando `HYPERLINK`;
- Como documentar um projeto técnico em Markdown de forma objetiva para o GitHub.

## 🖼️ Capturas de tela

> Screenshots das principais abas da planilha podem ser adicionadas na pasta [`/images`](./images).

## 📄 Licença

Projeto de estudo, livre para uso e adaptação.
