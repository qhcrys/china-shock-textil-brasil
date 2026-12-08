# China Shock e o setor têxtil brasileiro

**Crystian Alex Queiroz Viana · Monografia de Relações Internacionais · FGV RI, 2025**

[Página da pesquisa](https://china-shock-textil-brasil.qhcrys.chatgpt.site) · [Monografia em PDF](https://china-shock-textil-brasil.qhcrys.chatgpt.site/monografia.pdf) · [Material completo em ZIP](https://china-shock-textil-brasil.qhcrys.chatgpt.site/China_Shock_Textil_Brasil.zip)

O comércio com a China gera incentivos diferentes dentro de uma mesma cadeia produtiva. Esta pesquisa analisa como fabricantes, lojistas e representantes comerciais do setor têxtil brasileiro avaliam a concorrência chinesa e quais políticas de importação defendem.

![Preferência sobre importações têxteis chinesas. Apoiam elevar as barreiras 62% dos fabricantes, 60% dos representantes comerciais e 36% dos lojistas da amostra.](https://github.com/user-attachments/assets/5833e73e-2215-4101-9eaf-b3568eee77ab)

## O que apareceu nos dados

- **Preferências por ocupação.** Apoiaram elevar as barreiras 31 de 50 fabricantes, 43 de 72 representantes e 18 de 50 lojistas. Entre os lojistas, a opção mais frequente foi manter as tarifas, escolhida por 20 de 50.
- **Exposição comercial.** Uma exposição maior à China esteve associada a menor apoio ao aumento de barreiras nos modelos ordinal e binário. A medida representa a proporção de insumos, estoque ou vendas ligados à China, conforme a ocupação.
- **Percepções de impacto.** Nos modelos ordinais, avaliações negativas do impacto sobre a própria renda e sobre o setor estiveram associadas a posições mais protecionistas. Os resultados para ocupação e percepções variam entre especificações. Veja a [Tabela 4](https://china-shock-textil-brasil.qhcrys.chatgpt.site/resultados/modelos-com-erros-clusterizados.tex) para os coeficientes e erros-padrão.

## Como a pesquisa foi feita

O questionário online reuniu 172 respostas de três ocupações em 15 estados. A análise combinou estatística descritiva, regressão logística ordinal e regressão logística binária, com erros-padrão agrupados por município. As especificações com todos os controles usaram 156 observações completas. Com 63,4% dos participantes em São Paulo, os resultados descrevem esta amostra. O desenho transversal permite estimar associações.

## Gráficos e arquivos

| Material | Arquivo |
| --- | --- |
| Preferências por ocupação | [Gráfico](https://china-shock-textil-brasil.qhcrys.chatgpt.site/graficos/preferencias-por-ocupacao.png) · [CSV](https://china-shock-textil-brasil.qhcrys.chatgpt.site/dados/preferencias-por-ocupacao.csv) |
| China no comércio exterior brasileiro, 2000–2024 | [Gráfico](https://china-shock-textil-brasil.qhcrys.chatgpt.site/graficos/china-no-comercio-brasileiro.png) · [CSV](https://china-shock-textil-brasil.qhcrys.chatgpt.site/dados/comexstat-brasil-china-2000-2024.csv) |
| Comércio de produtos têxteis entre Brasil e China, SH 50–63 | [Gráfico](https://china-shock-textil-brasil.qhcrys.chatgpt.site/graficos/comercio-brasil-china-texteis.png) |
| Comércio de vestuário entre Brasil e China, SH 61–62 | [Gráfico](https://china-shock-textil-brasil.qhcrys.chatgpt.site/graficos/comercio-brasil-china-vestuario.png) |
| Exposição à China e preferência comercial | [Gráfico](https://china-shock-textil-brasil.qhcrys.chatgpt.site/graficos/exposicao-e-politica-comercial.png) |
| Percepção de impacto sobre a renda e sobre o setor | [Gráfico](https://china-shock-textil-brasil.qhcrys.chatgpt.site/graficos/impacto-percebido-por-ocupacao.png) |
| Regressões e teste de proporcionalidade | [Com agrupamento por município](https://china-shock-textil-brasil.qhcrys.chatgpt.site/resultados/modelos-com-erros-clusterizados.tex) · [Sem agrupamento por município](https://china-shock-textil-brasil.qhcrys.chatgpt.site/resultados/modelos-sem-erros-clusterizados.tex) · [Teste](https://china-shock-textil-brasil.qhcrys.chatgpt.site/resultados/teste-de-odds-proporcionais.tex) |

## Reproduzir os gráficos com dados públicos

Baixe e descompacte o [ZIP](https://china-shock-textil-brasil.qhcrys.chatgpt.site/China_Shock_Textil_Brasil.zip). Na raiz do pacote, execute os comandos com Python 3.

```sh
python -m pip install -r requirements.txt
python scripts/gerar_graficos.py
```

O script regenera os gráficos de preferências por ocupação e de participação da China no comércio brasileiro. Os demais gráficos e as tabelas são resultados publicados da análise original. Os microdados e comentários livres dos participantes são privados. Consulte [as fontes, os campos e os limites de reprodução](https://china-shock-textil-brasil.qhcrys.chatgpt.site/#materiais).

## Como citar

Viana, Crystian Alex Queiroz. 2025. *China Shock: o impacto nas preferências de política comercial do setor têxtil brasileiro, uma análise intrassetorial*. Monografia de conclusão de curso, Escola de Relações Internacionais, Fundação Getulio Vargas, São Paulo.
