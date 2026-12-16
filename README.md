# Renda Variável com Python: Modelagem de Preços, Volatilidade e Risco

E-book interativo e exercícios práticos de **renda variável aplicada ao setor bancário e ao mercado financeiro**, com Python. O percurso vai dos fundamentos da linguagem e dos retornos de ativos até volatilidade dinâmica (GARCH), rotulagem *Triple-Barrier*, redes neurais, gestão de risco (VaR, CVaR, Kelly e Markowitz), derivativos e hedge com opções, terminando em data storytelling e metodologias ágeis (Scrum, Kanban e XP) para times quantitativos.

> **Aviso:** conteúdo educacional. Tickers, preços e cenários dos exemplos são ilustrativos e não constituem recomendação de investimento.

## Conteúdo do repositório

```
Documentos/
└── Exercícios_de_renda_variável_e_fixa.ipynb   # notebook com os códigos e exercícios
├── renda-variavel-v2.html                   # e-book interativo (Precisa da internet para ler as imagens)
Imagens/
...
├── README.md
```

> O notebook é **compartilhado** com o repositório de Renda Fixa e tem duas partes. Neste repositório, use a **Parte 2: Renda Variável**. A Parte 1 (Renda Fixa) pertence ao repositório complementar.

## O que o e-book cobre

Cada capítulo traz glossário, um cenário profissional, o código em Python, pontos-chave para retenção e um mini-quiz.

| Cap. | Tema | Código no notebook |
|---|---|---|
| 00 | Resumo e fundamentos de Python (tipos, estruturas, funções, POO) | Célula RV 1: herança e escopo |
| 01 | Fundamentos de mercado, retornos e liquidez | Exercícios RV 01 e RV 02 |
| 02 | Arquitetura de dados, CRISP-DM e nuvem (CVM, Airflow, Parquet) | Células RV 2 e RV 3 |
| 03 | NLP: sentimento de notícias e balanços | Exercício RV 04 |
| 04 | Sinais quantitativos, PyTorch e TensorFlow | Células RV 6 a RV 9 (ML e redes neurais) |
| 05 | Volatilidade dinâmica e GARCH(1,1) | Célula RV 4 |
| 06 | Rotulagem *Triple-Barrier* e machine learning | Célula RV 5 |
| 07 | Gestão de risco, Kelly e fronteira de Markowitz | Célula RV 10 e Exercícios RV 08 a RV 10 |
| 08 | Derivativos e hedge com opções (*protective put*) | Exercício RV 11 |
| 09 | Data storytelling e metodologias ágeis (as 15 regras de ouro dos dashboards) | Exercício RV 12 |

Apêndices do e-book:

- **A:** aprendizado visual, com 13 questões baseadas em diagramas.
- **B:** 12 exercícios de fixação com passo a passo (correspondem aos Exercícios RV 01 a RV 12 do notebook).
- **C:** estudos de caso práticos.
- **D:** pratique mais, com 10 exercícios e projetos.

Há ainda referências bibliográficas e índice remissivo. As respostas dos exercícios ficam em seções expansíveis.

## Como usar

### 1. Ler o e-book

Abra `renda-variavel-v2.html` em qualquer navegador moderno. Para ler direto pelo GitHub, ative o **GitHub Pages** (Settings → Pages) e acesse a página publicada.

### 2. Rodar os exercícios

**Opção A: Google Colab (sem instalar nada).** No Colab, vá em *Arquivo → Abrir notebook → GitHub*, cole o endereço do repositório e abra o notebook. As células já instalam PyTorch e TensorFlow com `!pip`.

**Opção B: local.** Requer Python 3.12 ou superior.

```bash
python -m venv .venv
source .venv/bin/activate        # no Windows: .venv\Scripts\activate
pip install numpy pandas scipy scikit-learn jupyter
pip install torch tensorflow     # opcionais: só para as células RV 7 e RV 8
jupyter notebook exercicios_renda_fixa_e_variavel.ipynb
```

Execute as células **em ordem**. A Parte 2 reutiliza a função `analisar_sentimento` (definida na Parte 1) no Exercício RV 04; se for rodar só a Parte 2, copie essa função antes.

Verificado com Python 3.12, pandas 3.0, NumPy 2.5 e scikit-learn 1.9. As células com PyTorch e TensorFlow não foram executadas nessa verificação.

## Resultados esperados (Parte 2)

| Célula | Resultado |
|---|---|
| RV 1: herança e escopo | `Valor na Classe B: 60` |
| RV 2: URL da CVM | Apenas monta o endereço (ver observação de baixar manualmente, porque o firewall da CVM bloqueia nosso colab) |
| RV 3: DAG do Airflow | Mensagem de simulação |
| RV 4: GARCH(1,1) com MLE | Omega 0,00015, Alpha 0,084 e Beta 0,737 (semente 42) |
| RV 5: *Triple-Barrier* | `{'sup': 104.0, 'inf': 96.0, 'horiz': 10}` |
| RV 6: regressão logística | Acurácia em torno de 59% (varia, sem semente) |
| RV 9: MLP com *early stopping* | Número de iterações varia, sem semente |
| RV 10: Kelly | 33,33% |

| Exercício | Tema | Resultado |
|---|---|---|
| RV 01 | Retorno de R$ 50,00 para R$ 53,50 | 7,0% |
| RV 02 | Volatilidade anualizada (log-retornos) | 32,77% |
| RV 03 | Arquitetura de dados | Mensagem (sem cálculo) |
| RV 04 | NLP: sentimento | `Dovish` |
| RV 05 | Sinais quantitativos | Mensagem (sem cálculo) |
| RV 06 | Estacionariedade do GARCH | Alpha + Beta = 1,05, estacionário: `False` |
| RV 07 | *Triple-Barrier* com *break* | Mensagem (sem cálculo) |
| RV 08 | VaR e CVaR de 5% | Varia (ex.: VaR 0,0309 e CVaR 0,0395), sem semente |
| RV 09 | Kelly e Markowitz | Mensagem (sem cálculo) |
| RV 10 | *Max drawdown* | −25,00% (pico de 120 a 90) |
| RV 11 | Derivativos | Mensagem (sem cálculo) |
| RV 12 | Governança ágil | Mensagem (sem cálculo) |

## Observações e problemas conhecidos

1. **URL da CVM incorreta (RV 2).** O notebook monta `.../ITR/DADOS/itr_aberta_{ano}.zip`, mas o arquivo publicado se chama `itr_cia_aberta_{ano}.zip` (por exemplo, `itr_cia_aberta_2023.zip`). Corrija o nome. A função também só monta o texto da URL, sem baixar nada; para baixar, use `requests` e `zipfile`. Os arquivos da CVM usam `sep=';'` e `encoding='latin1'`.
2. **Vários exercícios apenas imprimem uma mensagem.** RV 03, RV 05, RV 07, RV 09, RV 11 e RV 12 não calculam nada; funcionam como lembretes de conceito. Se quiser que sejam executáveis, vale implementar de fato a fronteira de Markowitz (RV 09), o delta de Black-Scholes (RV 11) e o rótulo *Triple-Barrier* (RV 05 e RV 07).
3. **Célula RV 10** tem no título VaR, CVaR, Kelly e Markowitz, mas implementa apenas a fração de Kelly. VaR e CVaR aparecem no Exercício RV 08.
4. **GARCH (RV 4)** estima os parâmetros sobre ruído branco i.i.d. (sem agrupamento de volatilidade) e sem limites no otimizador, que pode caminhar para a região não estacionária (Alpha + Beta ≥ 1). Em uso real, imponha limites e use retornos de um ativo de verdade.
5. **Regressão logística (RV 6)** mede a acurácia nos mesmos dados do treino e com rótulos aleatórios; o valor não diz nada sobre capacidade de previsão. Use sempre amostra de teste e, em séries temporais, `TimeSeriesSplit`.
6. **PyTorch (RV 7) e TensorFlow (RV 8)** apenas definem os modelos, sem treinar. No Keras 3, `input_shape=` na primeira camada gera aviso; prefira `tf.keras.Input(shape=(10,))`.
7. **Dicionário de sentimento (RV 04).** "estímulos" (plural) não casa com "estímulo"; o resultado `Dovish` vem só de "queda". Aplique *stemming* ou lematização em uso real.
8. **Aleatoriedade.** RV 6, RV 9 e o Exercício RV 08 não fixam semente, então os valores mudam a cada execução. Adicione `np.random.seed(42)` antes de cada célula para resultados reprodutíveis.
9. **Volatilidade (RV 02).** `np.std` usa `ddof=0` por padrão; o pandas usa `ddof=1`. Para amostras pequenas, a diferença aparece.

## Dependências externas do e-book

O HTML precisa de internet para exibir os **13 diagramas do Apêndice A** (carregados do Google Drive) e as fontes Inter e JetBrains Mono (Google Fonts). Se o compartilhamento do Drive for removido ou restrito, as imagens deixam de aparecer; sem as fontes, o navegador usa as padrão. Para tornar o e-book autônomo, baixe as imagens para uma pasta `imagens/` e troque os endereços no HTML. O e-book também referencia um notebook no Google Colab.

## Referências principais

- LOPEZ DE PRADO, M. *Advances in Financial Machine Learning*. Wiley, 2018.
- MARKOWITZ, H. Portfolio Selection. *The Journal of Finance*, v. 7, n. 1, p. 77-91, 1952.
- KELLY, J. L. A New Interpretation of Information Rate. 1956.
- ARTZNER, P. et al. Coherent Measures of Risk. 1999.
- MCKINNEY, W. *Python for Data Analysis*. 3. ed. O'Reilly, 2022.
- CVM. Dados abertos de companhias abertas: <https://dados.cvm.gov.br>

A lista completa está no capítulo de referências do e-book.


## 📜 Licença e Atribuição

Material desenvolvido a partir de bibliografias, sendo destinado exclusivamente para fins educacionais e de capacitação profissional.

---
