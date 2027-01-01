# Legislação do Maranhão e de São Luís

Constituição e leis do Estado do Maranhão, e Lei Orgânica, Plano Diretor e fontes tributárias do Município de São Luís.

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
| `catalogo/sao-luis.toml` | 13 |

Para incluir uma norma, acrescente uma ficha em `catalogo/` e envie. Os campos estão descritos no [br-legislacao-nucleo](https://github.com/Ep3rii/br-legislacao-nucleo).

## Limites

**Coleta manual.** A Assembleia Legislativa do Maranhão não responde ao GitHub. A Câmara de São Luís e a Secretaria da Fazenda do Estado não aceitam programas: os PDFs da Lei Orgânica e da Lei nº 7.799/2002 são baixados por uma pessoa, no navegador. Os textos são atualizados por quem rodar o coletor em um computador no Brasil, com os dois PDFs salvos em uma pasta:

```bash
pip install -r requirements.txt
br-legislacao coletar --entrada PASTA --exigir-todas
```

**Atenção às versões.**

- **Constituição do Maranhão:** consolidada até a Emenda nº 101/2024. As Emendas nº 102 e 103/2025 estão em arquivos separados.
- **Sistema Tributário do Maranhão (Lei nº 7.799/2002):** consolidado pela Secretaria da Fazenda em 20/11/2026. As redações revogadas, riscadas no original, foram omitidas.
- **Plano Diretor de São Luís (Lei nº 7.122/2023):** a lei saiu com trechos marcados `[VETADO]`. Parte deles foi promulgada depois e está no arquivo `plano-diretor-sao-luis-partes-promulgadas`. Leia os dois juntos. Os anexos, com mapas e coordenadas, só estão na edição do Diário Oficial.
- **Código Tributário de São Luís (Lei nº 6.289/2017) e nove leis tributárias:** os arquivos oficiais são digitalizações. Os textos foram lidos por OCR, com conferência das divergências na imagem, e ficam em `transcricoes/`. Cada um avisa que pode ter erros de leitura e traz o link do original. O Código está na redação de 2017: as alterações estão nas leis seguintes, em arquivos separados.
- **Escrita original mantida.** Erros de grafia, valores que se contradizem e itens sem valor foram transcritos como estão. Uma linha `[nota da transcrição: ...]` logo depois aponta o possível erro. Só foram ajustados os espaços, as palavras partidas no fim da linha e os títulos repetidos a cada página das tabelas.
- **Diário Oficial do Município:** as edições não são copiadas para cá; cada norma traz o link da edição oficial.

A conversão é automática e pode conter erros. Estes textos não substituem a publicação oficial.

## Fontes oficiais

- [LexML Brasil (filtro estadual e municipal)](https://www.lexml.gov.br/)
- [Assembleia Legislativa do Maranhão](https://www.al.ma.leg.br/)
- [Secretaria da Fazenda do Maranhão](https://portal-sgc.sefaz.ma.gov.br/portal/legislacao)
- [Prefeitura de São Luís](https://www.saoluis.ma.gov.br/)
- [Câmara Municipal de São Luís](https://www.cmsaoluis.ma.gov.br/legislacao)
- [Diário Oficial de São Luís](https://diariooficial.saoluis.ma.gov.br/)
- [Secretaria da Fazenda de São Luís](https://www.semfaz.saoluis.ma.gov.br/)

## Licença

Código e catálogo sob a licença [MIT](LICENSE). Textos de leis, regulamentos e decisões judiciais não são protegidos por direito autoral (Lei nº 9.610/1998, art. 8º, IV).
