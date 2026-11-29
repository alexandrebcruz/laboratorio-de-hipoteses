# Hipótese NN · <a pergunta, em uma linha>

> **Hipótese:** <a frase que será testada, com as condições explícitas>

**Resposta curta:** <uma ou duas frases, escritas depois de rodar o experimento>

## Montagem

<O mundo ou os dados: o que é sintético, o que foi controlado e por quê. Os modelos ou o método.>

## Resultado

<Uma seção por resultado, cada uma com a figura, a tabela e o que elas mostram.>

## Limites

<O que o experimento não mostra.>

## Conclusão

> <A frase final, com as condições em que ela vale.>

## Relação com outros trabalhos

<O que já é conhecido e os trabalhos próximos de cada parte do experimento.>

## Como reproduzir

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace experimento_nome.ipynb
```

## Arquivos

| Arquivo | O que é |
|---|---|
| `experimento_<tipo>.ipynb` | um notebook por experimento (geométrico, prático...), salvo já executado; o modelo é `experimento_nome.ipynb` |
| `resultados/` | as saídas dos notebooks, com o tipo do experimento no começo do nome |
| `figuras/` | os gráficos, em versão clara e escura |
| `animacoes/` | GIFs e vídeos, quando houver |
| `requirements.txt` | as versões das bibliotecas |

## Referências

-
