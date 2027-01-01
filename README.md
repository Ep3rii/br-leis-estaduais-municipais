# Legislação do Maranhão e de São Luís

Constituição e leis do Estado do Maranhão, com as fontes oficiais do Município de São Luís.

## Onde está cada coisa

| Caminho | Conteúdo |
|---|---|
| [llms.txt](llms.txt) | Índice de todas as normas, por tema. Comece por aqui. |
| `textos/markdown/` | Texto completo de cada norma, com metadados no cabeçalho |
| `textos/jsonl/` | Um trecho por linha (artigo, item, súmula ou anexo), para busca semântica e RAG |
| `catalogo/` | Fichas das normas, com o link oficial |
| [relatorio-coleta.json](relatorio-coleta.json) | Última verificação e falhas |

## Como usar com uma IA

- **Uma norma inteira:** envie o arquivo de `textos/markdown/`.
- **Busca por assunto:** indexe os arquivos de `textos/jsonl/`. Cada linha traz o texto, a hierarquia, a fonte e se o dispositivo está revogado. Veja os [campos](https://github.com/Ep3rii/br-legislacao-nucleo#campos-do-jsonl).
- **Acervo inteiro:** aponte a IA para o `llms.txt`.

Confira o campo `fonte` antes de usar um trecho em documento oficial.

## Atualização

A coleta é manual; veja os limites abaixo. Um arquivo só muda quando o texto da fonte muda, então o histórico do Git mostra o que foi alterado em cada norma.

## Catálogo

| Arquivo | Normas |
|---|---|
| `catalogo/maranhao.toml` | 5 |

Para incluir uma norma, acrescente uma ficha em `catalogo/` e envie. Os campos estão descritos no [br-legislacao-nucleo](https://github.com/Ep3rii/br-legislacao-nucleo).

## Limites

**Coleta manual.** O site da Assembleia Legislativa do Maranhão não responde ao GitHub, então os textos são atualizados por quem rodar o coletor em um computador no Brasil:

```bash
pip install -r requirements.txt
br-legislacao coletar
```

**Atenção às versões.** A Constituição está consolidada até a Emenda nº 101/2024, e as Emendas nº 102 e 103/2025 estão em arquivos separados. O Sistema Tributário (Lei nº 7.799/2002) é o texto original, sem as alterações posteriores. O Estatuto dos Servidores traz as alterações que a Assembleia incluiu no arquivo.

**São Luís só tem links por enquanto.** Falta localizar, em site oficial, arquivo estável da Lei Orgânica, do Código Tributário (Lei nº 6.289/2017) e do Plano Diretor (Lei nº 7.122/2023). Com o endereço oficial de cada texto, basta acrescentar a ficha em `catalogo/`.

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
