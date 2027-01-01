# Legislação do Maranhão e de São Luís

Constituição e leis do Estado do Maranhão, com as fontes oficiais do Município de São Luís.

## Onde está cada coisa

| Caminho | Conteúdo |
|---|---|
| [llms.txt](llms.txt) | Índice de todas as normas, por tema. Comece por aqui. |
| `textos/markdown/` | Texto completo de cada norma, com metadados no cabeçalho |
| `textos/jsonl/` | Um artigo, item ou súmula por linha, para busca semântica e RAG |
| `catalogo/` | Fichas das normas, com o link oficial |
| [relatorio-coleta.json](relatorio-coleta.json) | Última verificação e falhas |

## Como usar com uma IA

- **Uma norma inteira:** envie o arquivo de `textos/markdown/`.
- **Busca por assunto:** indexe os arquivos de `textos/jsonl/`. Cada linha traz o texto, a hierarquia (título, capítulo, seção) e a fonte.
- **Acervo inteiro:** aponte a IA para o `llms.txt`.

Confira o campo `fonte` antes de usar um trecho em documento oficial.

## Atualização

O GitHub Actions verifica as fontes toda semana. Um arquivo só muda quando o texto oficial muda, então o histórico do Git mostra o que foi alterado em cada norma. Falhas ficam em `relatorio-coleta.json`, e o último texto bom é mantido.

## Catálogo

| Arquivo | Normas |
|---|---|
| `catalogo/maranhao.toml` | 5 |

Para incluir uma norma, acrescente uma ficha em `catalogo/` e envie. Os campos estão descritos no [br-legislacao-nucleo](https://github.com/Ep3rii/br-legislacao-nucleo).

## Limites

A conversão é automática e pode conter erros. Estes textos não substituem a publicação oficial.

## Fontes oficiais

- [LexML Brasil (filtro estadual e municipal)](https://www.lexml.gov.br/)
- [Assembleia Legislativa do Maranhão](https://www.al.ma.leg.br/)
- [Secretaria da Fazenda do Maranhão](https://www.sefaz.ma.gov.br/)
- [Prefeitura de São Luís](https://www.saoluis.ma.gov.br/)
- [Diário Oficial de São Luís](https://diariooficial.saoluis.ma.gov.br/)
- [Secretaria da Fazenda de São Luís](https://www.semfaz.saoluis.ma.gov.br/)

## Licença

Código e catálogo sob a licença [MIT](LICENSE). Textos de leis, regulamentos e decisões judiciais não são protegidos por direito autoral (Lei nº 9.610/1998, art. 8º, IV).
