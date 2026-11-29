# Laboratório de Hipóteses

Experimentos didáticos de ciência de dados: cada pasta testa uma hipótese num mundo controlado.

Cada experimento parte de uma frase que parece verdadeira e monta um mundo em que a resposta é conhecida, em geral com dados sintéticos. Depois, mede quando a frase vale e quando ela quebra.

## Hipóteses

| # | Hipótese | Resposta curta |
|---|---|---|
| 01 | [Com dados suficientes, o boosting dispensa engenharia de variáveis?](01_boosting_e_engenharia_de_variaveis/) | Se a base de treino cobre todo o domínio de aplicação, sim. Com cobertura parcial, só dentro da região coberta: onde é preciso extrapolar, mais dados não resolvem, e um pacote de contas sem a conta certa reduz só parte do erro. |

## Como cada hipótese é organizada

Cada hipótese tem uma pasta com o número e o assunto (`01_boosting_e_engenharia_de_variaveis`, por exemplo). Dentro dela ficam:

- `README.md`: o relatório, no formato **Hipótese → Montagem → Resultado → Limites → Conclusão**, com a relação com outros trabalhos e as referências;
- um ou mais notebooks `experimento_<tipo>.ipynb`, salvos já executados. Por exemplo:
  - um **geométrico**, para ver o mecanismo em duas dimensões;
  - um **prático**, que simula uma situação real;
- `resultados/`: as saídas dos notebooks, com números e tabelas em CSV e JSON; o nome começa pelo tipo do experimento;
- `figuras/`: os gráficos, em versão clara e escura;
- `animacoes/`: GIFs e vídeos, quando houver;
- `requirements.txt`: as versões das bibliotecas usadas;
- o que mais o experimento pedir, como dados ou scripts.

Para começar uma hipótese nova, copie a pasta [`_modelo/`](_modelo/).

## Como rodar

Com Python 3.11 ou mais novo:

```bash
python -m venv .venv
.venv/bin/pip install -r 01_boosting_e_engenharia_de_variaveis/requirements.txt
cd 01_boosting_e_engenharia_de_variaveis
../.venv/bin/jupyter nbconvert --to notebook --execute --inplace experimento_geometrico.ipynb experimento_pratico.ipynb
```

No Windows, use `.venv\Scripts\` no lugar de `.venv/bin/`.

## Dados

Os dados são sintéticos ou públicos. A fonte de cada um está na pasta da hipótese.

## Licença

- Código: [MIT](LICENSE).
- Textos, figuras e animações: [CC BY 4.0](LICENSE-CONTEUDO.md). Você pode copiar e adaptar, desde que cite a fonte.
