# Legislação do Maranhão e de São Luís

Constituição e leis do Estado do Maranhão e leis do Município de São Luís: tributos, servidores, administração e urbanismo.

## Situação do acervo

Por categoria, o que está feito e o que ainda falta. Os detalhes estão em [PENDENCIAS.md](organizacao/PENDENCIAS.md), e os gráficos são refeitos a cada coleta.

![Estado do Maranhão: normas feitas e pendentes por categoria](organizacao/grafico-maranhao.svg)

![Município de São Luís: normas feitas e pendentes por categoria](organizacao/grafico-sao-luis.svg)

## Onde está cada coisa

| Caminho | Conteúdo |
|---|---|
| [llms.txt](llms.txt) | Índice de todas as normas, por tema. Comece por aqui. |
| `textos/markdown/` | Texto completo de cada norma, com metadados no cabeçalho |
| `textos/jsonl/` | Um trecho por linha (artigo, item, súmula ou anexo), para busca semântica e RAG |
| `catalogo/` | Fichas das normas, com o link oficial |
| [organizacao/](organizacao/) | [Qualidade](organizacao/QUALIDADE.md) de cada texto, [pendências](organizacao/PENDENCIAS.md) e [ligações](organizacao/LIGACOES.md) entre as normas |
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
| `catalogo/maranhao.toml` | 4 |
| `catalogo/maranhao-administracao.toml` | 10 |
| `catalogo/maranhao-servidores.toml` | 19 |
| `catalogo/sao-luis.toml` | 10 |
| `catalogo/sao-luis-tributario.toml` | 11 |
| `catalogo/sao-luis-servidores.toml` | 8 |

Para incluir uma norma, acrescente uma ficha em `catalogo/` e envie. Os campos estão descritos no [br-legislacao-nucleo](https://github.com/Ep3rii/br-legislacao-nucleo).

## Limites

**Coleta manual.** A Assembleia Legislativa do Maranhão não responde ao GitHub. A Câmara de São Luís e a Secretaria da Fazenda do Estado não aceitam programas: os PDFs da Lei Orgânica, das Leis municipais nº 8.129 e 8.142/2026 e da Lei estadual nº 7.799/2002 são baixados por uma pessoa, no navegador. Os textos são atualizados por quem rodar o coletor em um computador no Brasil, com esses PDFs salvos em uma pasta:

```bash
pip install -r requirements.txt
br-legislacao coletar --entrada PASTA --exigir-todas
```

**Atenção às versões.**

- **Constituição do Maranhão:** consolidada até a Emenda nº 101/2024. As Emendas nº 102 e 103/2025 estão em arquivos separados.
- **Sistema Tributário do Maranhão (Lei nº 7.799/2002):** consolidado pela Secretaria da Fazenda em 20/11/2026. As redações revogadas, riscadas no original, foram omitidas.
- **Plano Diretor de São Luís (Lei nº 7.122/2023):** a lei saiu com trechos marcados `[VETADO]`. Parte deles foi promulgada depois e está no arquivo `plano-diretor-sao-luis-partes-promulgadas`. Leia os dois juntos. Os anexos, com mapas e coordenadas, só estão na edição do Diário Oficial.
- **Zoneamento de São Luís:** a Lei nº 8.142/2026 está com a eficácia suspensa pela Justiça, e a Lei nº 3.253/1992 voltou a ser aplicada. Há dois arquivos: `sao-luis-lei-3253-1992` é o texto original, e `zoneamento-sao-luis-atualizado` é uma consolidação deste projeto, sem valor oficial, com as alterações encontradas até 2010 e a lei indicada em cada trecho. O aviso aparece no início do texto, em cada linha do JSONL e no índice.
- **Leis digitalizadas de São Luís:** os arquivos oficiais das leis tributárias e de servidores são imagens. Os textos foram lidos por OCR, com conferência das divergências na imagem, e ficam em `transcricoes/`. Cada um avisa que pode ter erros de leitura e traz o link do original.
- **Código Tributário de São Luís:** há dois arquivos. `sao-luis-lei-6289-2017` é o texto de 2017. `codigo-tributario-sao-luis-atualizado` é uma consolidação deste projeto, sem valor oficial: incorpora as alterações encontradas até a Lei nº 7.793/2025 e indica a lei em cada trecho alterado. O roteiro está em `consolidacoes/`.
- **Leis de servidores e de administração:** quase todas estão na redação original. Cada ficha declara as alterações conhecidas que não foram incorporadas; veja [PENDENCIAS.md](organizacao/PENDENCIAS.md).
- **Escrita original mantida.** Erros de grafia, valores que se contradizem e itens sem valor foram transcritos como estão. Uma linha `[nota da transcrição: ...]` logo depois aponta o possível erro. Só foram ajustados os espaços, as palavras partidas no fim da linha e os títulos repetidos a cada página das tabelas.
- **Diário Oficial do Município:** as edições não são copiadas para cá; cada norma traz o link da edição oficial.

**Organização.** A pasta [organizacao/](organizacao/) traz a [qualidade de cada texto](organizacao/QUALIDADE.md), a [lista de pendências](organizacao/PENDENCIAS.md) e as [ligações entre as leis](organizacao/LIGACOES.md). Ela segue as [regras de extração](https://github.com/Ep3rii/br-legislacao-nucleo/blob/main/REGRAS_EXTRACAO.md) e não impede a publicação de nenhum texto.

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
