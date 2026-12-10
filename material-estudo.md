# Material de estudo — fundamentos da proposta de tese

> **Para quê:** dominar os conceitos, as convenções e as decisões por trás do pré-projeto
> (*inspeção de anomalias em alta resolução sob orçamento de computação, com seleção de regiões no
> domínio da frequência e decisão calibrada robusta à iluminação*). O objetivo é conseguir defender
> cada escolha diante de um orientador detalhista.
>
> **Como ler:** as Partes 1 a 3 dão o panorama (o problema, a história e as métricas). As Partes 4 a
> 8 aprofundam cada pilar técnico. A Parte 9 é filosófica e metodológica. A Parte 10 traz as perguntas
> que o orientador provavelmente fará, com respostas. A Parte 11 é o glossário de consulta rápida. A
> Parte 12 é um plano de leitura.
>
> **Convenções:** os termos em inglês ficam em *itálico* na primeira vez, porque é assim que
> aparecem nos artigos. As datas são do primeiro aparecimento público (arXiv ou conferência). Onde
> houver incerteza sobre um detalhe histórico, o texto avisa.

---

## Mapa da tese em uma página

```
PROBLEMA ── imagens de 2,6–5 MP, defeitos de poucos pixels, luz que muda, hardware limitado
   │
   ├─ Decisão 1: aprendizado NÃO supervisionado (só imagens normais)         → Parte 1
   ├─ Decisão 2: medir com SegF1 + AU-PRO₀.₀₅ + |rel| + custo                → Parte 3
   ├─ Decisão 3: usar um backbone fundacional congelado (DINOv2/v3)          → Parte 4
   ├─ Decisão 4: não reduzir a imagem às cegas; escolher ONDE olhar          → Parte 5
   ├─ Decisão 5: escolher com WAVELETS (domínio da frequência)               → Parte 6
   ├─ Decisão 6: normalizar contra iluminação por construção                 → Parte 7
   └─ Decisão 7: limiar com garantia estatística (conformal)                 → Parte 8
```

Cada decisão tem alternativas. O orientador vai perguntar "por que não X?". A resposta padrão,
honesta e defensável, é: **"X é uma alternativa legítima; a escolha por Y tem esta justificativa
teórica, e a tese inclui uma ablação comparando Y com X."** Escolher com base em teoria e confirmar
com experimento é o que separa uma tese de um relatório técnico.

---

# Parte 1 — O problema: detecção de anomalias visuais

## 1.1 O que é uma anomalia (e por que a pergunta é difícil)

A definição clássica é de **Hawkins (1980)**: *"uma observação que se desvia tanto das outras que
levanta a suspeita de ter sido gerada por um mecanismo diferente"*. Repare em três coisas:

1. **É relativa.** Só existe anomalia em relação a uma noção de "normal".
2. **É sobre o mecanismo, não sobre a aparência.** Um risco numa chapa é anômalo porque veio de um
   processo diferente (uma falha), não por ser "feio".
3. **Não diz como o anômalo é.** Por definição, ele pode ser qualquer coisa que o normal não é.

Esse terceiro ponto é a razão de todo o campo. Em inspeção industrial **não se conhecem os
defeitos de antemão**: os defeitos novos são justamente os mais caros. Treinar um classificador
supervisionado "bom × defeito" exige exemplos de todos os tipos de defeito, o que é impossível. Por
isso o problema é formulado como:

- **Detecção de anomalias não supervisionada** (*unsupervised anomaly detection*, UAD) ou
  **classificação de uma classe** (*one-class classification*): treina-se só com amostras
  normais e no teste mede-se o quanto cada amostra (ou pixel) foge do normal.
- O MVTec AD 2 reforça isso como princípio: os autores criticam quem ajusta hiperparâmetros no
  conjunto de teste, porque *"contradiz a definição fundamental de UAD, isto é, não saber quais
  defeitos esperar"*. É por isso que o gabarito do teste é privado.

> **Ponto filosófico para a conversa:** a UAD é um problema de **conjunto aberto** (*open set*).
> Os supervisionados aprendem fronteiras entre classes conhecidas; a UAD aprende o **suporte** da
> distribuição normal e trata tudo fora dele como suspeito. É uma aposta epistemológica: conhecer
> bem o normal é mais viável do que enumerar o anormal.

## 1.2 As tarefas: classificar, localizar, segmentar

| Tarefa | Saída | Nome nos artigos |
|---|---|---|
| Classificação por imagem | um escore por imagem → aceita/rejeita | *image-level detection*, I-AUROC |
| Localização / segmentação | um **mapa de anomalia** (escore por pixel) → máscara binária | *pixel-level*, *anomaly localization/segmentation*, P-AUROC, AU-PRO, SegF1 |

Na indústria a segmentação importa porque (a) explica a decisão ("rejeitei por causa *disto*"), (b)
permite medir a gravidade (tamanho, posição) e (c) ajuda a achar a causa na linha. O MVTec AD 2
avalia principalmente a segmentação.

## 1.3 Tipos de anomalia

- **Estruturais:** riscos, furos, trincas, contaminação. É algo "que não deveria estar ali" e
  aparece localmente na textura ou na forma. **O foco da tese.**
- **Lógicas:** cada parte está normal, mas a combinação viola uma regra (um parafuso a menos, um
  rótulo trocado). Exige raciocínio global (MVTec LOCO AD, 2022) e **não** faz parte da proposta.

## 1.4 Variantes de configuração (convenções que aparecem nos artigos)

- **Um modelo por categoria** (*one-model-per-class*): o padrão clássico (PatchCore, EfficientAD).
- **Multiclasse** / **um-para-todos** (*one-for-all*, *unified*, *multi-class*): um único modelo
  para todas as categorias (UniAD, Dinomaly, HiFRA-AD). É mais prático, porém mais difícil.
- **Zero-shot:** nenhuma imagem da categoria-alvo no treino (WinCLIP, MuSc).
- **Few-shot:** k imagens normais da categoria (k = 1, 2, 4, 8).
- **Sem treino** (*training-free*): não ajusta pesos; usa features de um modelo pré-treinado e
  compara (AnomalyDINO, SuperAD). Relevante para o seu laptop de 6 GB.

---

# Parte 2 — Timelines de evolução

As timelines mostram **de onde vem cada ideia**. Na conversa, situar a proposta numa linhagem
("isto continua X e corrige Y") convence mais do que apresentá-la como algo que surgiu do nada.

## 2.1 Detecção de anomalias visuais e inspeção

| Época | Marco | Ideia central | Por que importa para a tese |
|---|---|---|---|
| anos 1970–2000 | Inspeção óptica automatizada (AOI) clássica | *Golden template*: subtrair a imagem de uma peça boa alinhada; morfologia; limiares | É o que você viu na fábrica. Funciona com peça alinhada e luz controlada e falha com variabilidade |
| anos 1990–2000 | **Inspeção de texturas por Fourier, Gabor e wavelets** (tecidos, aço) | Defeito = quebra de regularidade espectral | **Precedente direto do uso de wavelets.** A novidade da tese não é "usar wavelet", e sim usá-la como **seletor de onde gastar o modelo profundo** |
| 2001 | **Viola–Jones** (detecção de faces) | **Cascata atencional**: estágios baratos descartam o fácil, e só o difícil vai para estágios caros | **Precedente filosófico da arquitetura proposta.** O primeiro estágio precisa de recall altíssimo |
| 2014–2017 | Autoencoders, **AnoGAN** (2017) | Reconstruir o normal; o defeito vira erro de reconstrução | Família "reconstrução"; o Dinomaly e o HiFRA-AD descendem dela |
| 2019 | **SSIM-AE**; **dataset MVTec AD** (CVPR 2019) | Benchmark comum com segmentação pixel a pixel | Fundou a área moderna |
| 2020 | **Uninformed Students** (CVPR); **SPADE**; **PaDiM** | Features de redes pré-treinadas no ImageNet; aluno-professor; gaussianas por posição | Virada: **features pré-treinadas > treinar do zero**. O artigo dos Uninformed Students introduz a métrica PRO |
| 2021 | **CutPaste**, **DRAEM**; fluxos (CFLOW, FastFlow) | Anomalias sintéticas; densidade por fluxos normalizantes | Família "sintético" e família "densidade" |
| 2022 | **PatchCore** (CVPR); **Reverse Distillation** (CVPR); **VisA**; **MVTec LOCO**; **UniAD** | Banco de memória de patches + kNN; destilação reversa; um-para-todos | O PatchCore vira o *baseline* universal |
| 2023 | **WinCLIP**; **SimpleNet**; **RD++**; **EfficientAD** | Zero-shot com CLIP; velocidade em milissegundos | Começa a preocupação com latência (EfficientAD) |
| 2024 | **MuSc** (ICLR); **AnomalyDINO**; **Real-IAD**; **Tiled Ensemble** (VAND) | Foundation models; zero/few-shot sem treino; tiling para alta resolução | Saturação: MVTec AD a ~98 %, VisA perto disso |
| 2025 | **MVTec AD 2** (arXiv mar/25; IJCV 2026); **VAND 3.0**; **Dinomaly**, **INP-Former** (CVPR); **HiAD** (arXiv) | Benchmark difícil: alta resolução, luz, transparência, granel | **O seu ponto de partida** |
| 2026 | **VAND 4.0**; **HiFRA-AD** (nov); DINOv3 dominando | Refinamento esparso; backbones cada vez maiores | **O seu baseline direto** |

**Leitura da timeline:** a área passou de *"modelar o normal à mão"* (anos 1990) para *"usar
features aprendidas"* (2020) e depois para *"usar foundation models gigantes"* (2024–26). A cada
passo a acurácia subiu **e o custo também**. O MVTec AD 2 expõe a conta: com imagens de 5 MP, o
custo explode. A sua proposta resgata uma ferramenta clássica e barata (wavelets) para **dirigir**
a ferramenta moderna e cara (DINOv2). É uma síntese, não um retrocesso.

## 2.2 Backbones (as redes que extraem as features)

| Ano | Modelo | O que trouxe |
|---|---|---|
| 2012 | AlexNet | Redes convolucionais (CNNs) vencem no ImageNet |
| 2014–2016 | VGG, **ResNet**, **Wide ResNet** | Profundidade, conexões residuais; a WideResNet-50 é o backbone do PatchCore |
| 2020 | **ViT** (*Vision Transformer*) | A imagem vira uma sequência de *patches* (tokens) com autoatenção |
| 2021 | **CLIP**; **DINO** | Imagem + texto (permite zero-shot); autossupervisão sem rótulos |
| 2023 | **DINOv2**; **SAM** | Features densas excelentes sem rótulos; segmentação promptável |
| 2025 | **DINOv3** | Features densas ainda melhores, dominantes no VAND 4.0 |

Por que **autossupervisionado** importa: o DINOv2 aprendeu a descrever patches **sem saber o que
é defeito**, então não carrega o viés de classes do ImageNet. Em anomalia, o que se quer é uma
descrição fiel da aparência local, e não um "rótulo".

## 2.3 Análise de frequência (a linhagem das wavelets)

| Ano | Marco | Ideia |
|---|---|---|
| 1807–1822 | **Fourier** | Qualquer sinal é soma de senoides. Localiza a frequência, mas **não** o lugar |
| 1909/1910 | **Haar** | A primeira wavelet: degrau +1/−1 |
| 1946 | **Gabor** | Senoide × gaussiana: localiza no espaço **e** na frequência, no limite do princípio da incerteza |
| anos 1980 | **STFT** e espectrogramas difundidos | Fourier em janelas, mas com janela de tamanho fixo |
| 1983 | **Pirâmide laplaciana** (Burt & Adelson) | Decompor a imagem em faixas de escala; precursora prática |
| 1988 | **Daubechies** | Wavelets ortogonais de suporte compacto |
| 1989 | **Mallat**: análise multirresolução | Teoria unificada + algoritmo rápido O(N) (banco de filtros) |
| 1992–1995 | **Pirâmide orientável** (*steerable*, Simoncelli) | Bandas orientadas e invariantes a deslocamento |
| ~1998–2001 | **DTCWT** (Kingsbury) | Wavelet complexa: quase invariante a deslocamento, 6 orientações |
| 1999–2005 | **Curvelets, contourlets, shearlets** | Representar bordas e curvas com eficiência |
| 2000 | **JPEG 2000** | Wavelets no padrão de compressão: prova da eficiência em imagens reais |
| 2012 | **Transformada de espalhamento** (*scattering*, Mallat) | Wavelets + módulo em cascata = uma "CNN com filtros fixos", estável a deformações |
| 2018–2026 | Wavelets dentro de redes profundas | Pooling por wavelet, WaveMLP, Wave-MambaAD, WE-PaDiM etc. |

## 2.4 Calibração e garantias estatísticas

| Ano | Marco | Ideia |
|---|---|---|
| 1933 | Neyman–Pearson | Teste de hipótese: controlar o erro tipo I (falso alarme) |
| 1979 / 1995 | Holm / Benjamini–Hochberg | Correção para múltiplos testes (FWER / FDR) |
| 2005 | **Predição conformal** (Vovk, Gammerman, Shafer) | Garantias de cobertura em amostra finita, sem supor a distribuição |
| 2019 | Conformal ponderado (Tibshirani et al.) | Corrige o *covariate shift* |
| 2021 | Conformal adaptativo (Gibbs & Candès) | Garantia de longo prazo sob mudança contínua |
| 2022–2023 | **Controle de risco conformal** (Angelopoulos et al.); **p-valores conformais para outliers** (Bates et al., *Annals of Statistics* 2023); **além da trocabilidade** (Barber et al., 2023) | Garantias para perdas gerais; detecção de outliers com FDR controlado; o que fazer quando os dados não são trocáveis |
| 2025 | Conformal na segmentação de defeitos industriais (Mathematics 2025) | Primeira aplicação direta em inspeção que encontramos |

## 2.5 Computação adaptativa ("onde olhar")

| Ano | Marco | Ideia |
|---|---|---|
| 2001 | Viola–Jones | Cascata: rejeitar cedo o que é fácil |
| 2014 | **RAM** (*Recurrent Models of Visual Attention*, Mnih et al.) | Uma rede aprende a "olhar" uma sequência de recortes (*glimpses*) |
| 2015 | **Faster R-CNN** (RPN); **"What makes for effective detection proposals?"** (Hosang et al.) | Propostas de regiões; **recall de propostas × número de propostas** como métrica |
| 2017–2021 | Redes dinâmicas, *early exit*, **DynamicViT** (poda de tokens) | Gastar computação conforme a entrada |
| 2018–2022 | **Lâminas inteiras em histopatologia** (*whole-slide images*, gigapixel) | Zoom hierárquico, *multiple instance learning*. O análogo médico mais próximo |
| 2022 | **SAHI** (fatiamento para objetos pequenos); **ToMe** (fusão de tokens) | Tiling na inferência; fusão de tokens redundantes |
| 2024–2026 | Tiled Ensemble, HiAD, ISVL (tiling denso); **HiFRA-AD** (refinamento esparso por picos) | A versão "anomalias" da ideia |

> **Uso na conversa:** a métrica de **cobertura × orçamento** do piloto não é invenção nossa. Ela é
> o equivalente, em anomalia, do **recall de propostas × número de propostas** consagrado por Hosang
> et al. na detecção de objetos. Isso dá legitimidade metodológica imediata.

---

# Parte 3 — Métricas: conceito, fórmula, intuição e armadilhas

## 3.1 A base: matriz de confusão

Para um limiar fixo, cada pixel (ou imagem) cai em uma de quatro caixas:

|  | Previsto anômalo | Previsto normal |
|---|---|---|
| **Realmente anômalo** | VP (verdadeiro positivo) | FN (falso negativo) |
| **Realmente normal** | FP (falso positivo) | VN (verdadeiro negativo) |

- **TPR** = recall = sensibilidade = VP / (VP + FN). *"Dos defeitos, quanto eu peguei?"*
- **FPR** = FP / (FP + VN). *"Do normal, quanto eu acusei à toa?"*
- **Precisão** = VP / (VP + FP). *"Do que eu acusei, quanto era defeito?"*
- **F1** = 2·P·R / (P + R): média harmônica de precisão e recall. Só é alto se as duas forem altas.

**O desequilíbrio é o ponto-chave em anomalia:** num 5 MP com um defeito de 100 px, existem ~50
mil pixels normais para cada pixel anômalo. Uma FPR de 1 % parece pequena, mas gera ~50 mil pixels
falsos, **500 vezes** o tamanho do defeito. Por isso métricas que usam FPR (ROC) **enganam** em
pixel, e as que usam precisão (AP, F1) são mais honestas.

## 3.2 Métricas independentes de limiar (*threshold-independent*)

Varrem todos os limiares e resumem a curva inteira. Avaliam **a qualidade do mapa**, não a decisão.

- **AUROC** (área sob a curva ROC, TPR × FPR). 0,5 = acaso, 1 = perfeito. *I-AUROC* é por imagem e
  *P-AUROC* por pixel. **Armadilha:** o P-AUROC fica acima de 95 % mesmo com mapas ruins, por
  causa do desequilíbrio (a FPR é dividida por milhões de pixels normais).
- **AP** (*average precision*, área sob a curva precisão × recall). *P-AP* por pixel. É sensível
  a falsos positivos e mais honesta com classes raras. O HiFRA-AD reporta P-AP.
- **PRO** (*per-region overlap*, criado nos Uninformed Students, 2020): para um limiar,
  calcula-se, **para cada componente conexo** do gabarito, a fração dos seus pixels que foi
  detectada, e tira-se a **média entre componentes**.
  - **Por que existe:** o TPR por pixel é dominado pelos defeitos grandes. Pegar um defeito de
    10 mil px e perder três de 10 px dá TPR ≈ 99,7 %, mas PRO = (1 + 0 + 0 + 0)/4 = 25 %. **Na
    indústria, todo defeito conta, de qualquer tamanho**, e o PRO dá voto igual a cada um (Fig. 4
    do MVTec AD 2).
- **AU-PRO_L**: a área sob a curva PRO × FPR integrada **de 0 até um limite L** e normalizada
  por L (divide por L para ficar entre 0 e 1).
  - **L = 0,30** é a convenção histórica (MVTec AD). Admite até 30 % dos pixels normais marcados.
  - **L = 0,05** é a proposta do MVTec AD 2. O argumento dos autores: com um defeito de 10 px num
    5 MP, até FPR = 5 % gera uma área errada **25 mil vezes** maior que o defeito, e 30 % é
    absurdo (Fig. 5). Daí o AU-PRO₀.₀₅ ser **muito** menor (melhor método: 30,8 % contra 58,7 % no
    AU-PRO₀.₃₀).
  - **Uso na conversa:** o HiFRA-AD só reporta AU-PRO₀.₃₀, a versão **tolerante**. Isso merece
    crítica.

## 3.3 Métricas dependentes de limiar (*threshold-dependent*)

Avaliam **a decisão final**, o que a fábrica de fato usa.

- **SegF1**: F1 por pixel depois de binarizar o mapa com um limiar escolhido **só com imagens
  normais**. É a métrica oficial dos rankings do VAND 3.0 e 4.0. O estado da arte é 53,8 % (ISVL,
  VAND 3.0) e ~57 % (VAND 4.0).
- **F1 por imagem**: no MVTec AD 2, a imagem é rejeitada se **algum** pixel passar do limiar.
- **O baseline trivial de "rejeitar tudo":** se tudo for classificado como anômalo, recall = 1 e
  precisão = p (a fração de imagens defeituosas), então **F1 = 2p/(1 + p)**. Em Can, p = 176/321
  = 0,548, logo F1 = 70,8 %, exatamente o valor do DSR na Tabela 12. **Conclusão:** um F1 por
  imagem de 70–80 % no MVTec AD 2 pode significar "não discrimina nada". Sempre compare com
  2p/(1 + p).

**Por que a regra "média + 3σ" falha (é um problema de múltiplos testes):** o baseline do artigo
põe o limiar em μ + 3σ dos escores dos pixels normais da validação. Supondo uma gaussiana, ~0,13 %
dos pixels normais passam. Num mapa de 5 MP isso dá **~6.700 pixels** por imagem **normal**. Com a
regra "basta um pixel", **praticamente toda imagem normal é rejeitada**, o que explica o F1 trivial.
É o problema clássico dos **múltiplos testes**: um teste por pixel, milhões de testes por imagem,
erro tipo I acumulado (FWER). A solução estatística é calibrar o limiar **no nível da decisão**
(ex.: no máximo do mapa por imagem), e é isso que a parte conformal da tese faz (Parte 8).

## 3.4 Robustez

- **|rel|** = |SegF1_priv − SegF1_priv,mix| / SegF1_priv (diferença relativa; usado no VAND 3.0).
  Mede quanto se perde ao mudar a luz. Um |rel| baixo com SegF1 alto é o ideal.
- Cuidado: um |rel| baixo também acontece quando **os dois são ruins** (o PatchCore tem 3,7 → 3,4,
  |rel| = 8 %). Reporte sempre os dois números.

## 3.5 Custo computacional

- **Latência** (ms/imagem, *batch* 1): o tempo de ponta a ponta, que é o que importa na linha. O
  MVTec AD 2 mede da transferência para a GPU até o mapa estar de volta na CPU.
- **Vazão** (*throughput*, imagens/s): com *batch* grande pode ser alta mesmo com latência ruim.
  Não confundir.
- **FLOPs / MACs**: número de operações (1 MAC ≈ 2 FLOPs). Independe de hardware, mas **não**
  captura acesso à memória. Reporte os dois (FLOPs e tempo medido).
- **Pico de VRAM**: decide se o método **cabe** no hardware (6 GB no seu caso).
- **Fronteira de Pareto**: o conjunto de métodos que não são dominados (nenhum outro é melhor em
  acurácia **e** em custo ao mesmo tempo). O gráfico "SegF1 × latência" com a curva de Pareto é o
  argumento visual central da tese.

## 3.6 Métricas da seleção (as do piloto)

- **Cobertura por componente**: a fração dos pixels de cada defeito que cai dentro da união das
  regiões selecionadas (HiFRA-AD, Eq. 38).
- **Recall@50 %**: a fração dos defeitos com pelo menos 50 % de cobertura.
- **Orçamento**: a fração da área da imagem processada em alta resolução (ou FLOPs).
- **Curva cobertura × orçamento**: o análogo do "recall de propostas × número de propostas"
  (Hosang et al.). Estratifique por **tamanho** (pequeno < 0,25 % da área) e por **resposta
  inicial** (fraco/forte no mapa global), como fez o HiFRA-AD.

## 3.7 Rigor estatístico (o que um orientador detalhista vai cobrar)

- **Sementes múltiplas** (3–5): redes têm aleatoriedade; diferenças < 1 pp podem ser ruído (o MVTec
  AD 2 começa justamente com esse argumento).
- **Intervalo de confiança de 95 %** e **teste pareado** (mesma semente, mesma divisão; t pareado
  ou Wilcoxon).
- **Correção de Holm** quando há vários testes (o HiFRA-AD faz isso; é bom padrão).
- **Otimismo de seleção** (*selection optimism*): escolher hiperparâmetros olhando o teste infla o
  resultado. O HiFRA-AD admite isso. Na tese: **escolher tudo na validação ou no TEST_pub, nunca no
  privado**, e não ajustar nada com as imagens de luz alterada.
- **Ablação** (*ablation*): remover um componente por vez para provar que cada um contribui.

---

# Parte 4 — Como os métodos modernos "veem" o normal

## 4.1 Features, patches e tokens

- **Backbone**: a rede pré-treinada que transforma pixels em **features** (vetores que descrevem a
  aparência). Em anomalia ela fica quase sempre **congelada** (*frozen*): não se treinam os seus
  pesos.
- **Mapa de features**: numa CNN, cada camada produz uma grade H′×W′×C. Camadas rasas descrevem
  bordas e texturas finas; camadas profundas descrevem partes e semântica. O PatchCore usa camadas
  **intermediárias**, o meio-termo entre detalhe e contexto.
- **Campo receptivo** (*receptive field*): a região da imagem de entrada que influencia uma
  posição do mapa de features. Ele cresce com a profundidade.
- **ViT e tokens**: o ViT corta a imagem em patches de P×P pixels (P = 14 no DINOv2) e cada patch
  vira um **token**. Uma entrada de 448×448 com P = 14 dá uma grade de **32×32 tokens**; uma de
  392×392 dá 28×28, que é a do HiFRA-AD.
- **Tokens de registro** (*register tokens*, DINOv2-reg): tokens extras que "absorvem" artefatos de
  atenção. Deixam os mapas densos mais limpos, o que é bom para localização.
- **Token CLS**: um token global que resume a imagem.

## 4.2 As cinco famílias de métodos (e onde cada baseline se encaixa)

| Família | Ideia | Escore de anomalia | Exemplos | Ponto fraco |
|---|---|---|---|---|
| **Memória / distância** | Guardar as features dos patches normais | Distância ao vizinho mais próximo (kNN) | PatchCore, SPADE, AnomalyDINO, SuperAD, MuSc | A memória cresce com a resolução; a busca kNN é cara |
| **Densidade** | Modelar a distribuição das features normais | −log p(feature) | PaDiM (gaussiana por posição), CFLOW, FastFlow, MSFlow | Supõe alinhamento (PaDiM) ou é pesado (fluxos) |
| **Reconstrução** | Reconstruir o normal a partir da entrada | Erro entre a entrada e a reconstrução | AE, DRAEM, **Dinomaly, HiFRA-AD** (reconstroem features) | Risco de "reconstruir bem até o defeito" |
| **Aluno–professor** | Um aluno imita o professor só no normal | Discrepância aluno × professor | Uninformed Students, RD, RD++, EfficientAD | Treino por categoria |
| **Sintético / discriminativo** | Criar falsos defeitos e treinar um classificador | Saída do classificador | CutPaste, DRAEM, SimpleNet, GLASS | Defeito sintético ≠ defeito real |

**PatchCore em 4 passos** (você vai precisar explicá-lo):
1. Passar as imagens normais pela WideResNet e pegar as features de cada patch.
2. Guardar todas num **banco de memória** e reduzi-lo por **coreset** (subconjunto que cobre o
   espaço; o MVTec AD 2 usou 0,01 %).
3. No teste, cada patch recebe a distância ao vizinho mais próximo no banco: esse é o mapa de
   anomalia.
4. O escore da imagem é o máximo do mapa.

**Dinomaly** (base do HiFRA-AD): DINOv2 congelado → um *bottleneck* leve → um decodificador
transformer que reconstrói as features de várias camadas. O escore é a distância de cosseno entre
as features originais e as reconstruídas. Os autores usam truques para o decodificador **não**
reconstruir bem o anômalo (atenção "frouxa", *dropout* no bottleneck).

## 4.3 Conceitos de treino e protocolo

- **Treino / validação / teste**: no MVTec AD 2, treino e validação só têm normais; a validação
  serve para escolher hiperparâmetros e o limiar.
- **TEST_pub**: público, com gabarito, de todas as iluminações. Serve para desenvolver.
- **TEST_priv**: privado, com a mesma luz do treino. **TEST_priv,mix**: as mesmas cenas, com luz
  vista e não vista sorteada por imagem. A avaliação é **só pelo servidor**, com submissões
  limitadas.
- **Vazamento** (*data leakage*): qualquer informação do teste que influencie o treino ou o ajuste.
  Ajustar com as imagens de luz alterada do TEST_pub seria vazamento para a alegação de robustez.
- **SOTA** (*state of the art*): o melhor resultado publicado. **Baseline**: o método de referência
  com que se compara.

---

# Parte 5 — Resolução, amostragem e por que os defeitos somem

Esta parte é o **coração do argumento** da tese. Domine as contas.

## 5.1 O teorema da amostragem e o aliasing

- **Nyquist–Shannon**: um sinal só pode ser representado sem perda com uma amostragem de pelo menos
  o dobro da sua frequência mais alta. Detalhes finos = alta frequência espacial.
- **Reduzir a imagem** (*downsampling*) é reamostrar com menos pontos. Para não surgir **aliasing**
  (padrões falsos, como o moiré), as bibliotecas aplicam antes um **filtro passa-baixa**
  (antialiasing). Ou seja, **reduzir é, por definição, jogar fora as altas frequências**.
- Um defeito fino (risco, pinhole, fio) **é** alta frequência. A redução o apaga ou o dilui.

## 5.2 A conta (use na conversa)

Rice: 2448×2048 → 256×256. O fator é ~9,6 na horizontal e 8 na vertical, então **cada pixel
reduzido resume ~77 pixels nativos**.

| Defeito nativo | Depois da redução | Contraste restante (aprox.) |
|---|---|---|
| 30×30 px | ~3×4 px | preservado no centro |
| 10×10 px | ~1 px | parcialmente preservado |
| 3×3 px | 0,3 px | ~9/77 ≈ **12 %**: some no ruído |

Com o ViT é pior. Numa entrada de 448 px com P = 14, cada token cobre 14 px da entrada, ou seja
**~76 px nativos** de lado numa imagem de 2448 px (≈ 5.800 px²). Um defeito de 3×3 px ocupa
**0,16 %** da área do token: a feature do token mal muda.

> **Frase para a conversa:** *"A redução não é neutra: ela é um filtro passa-baixa seguido de
> subamostragem. Tudo o que ela descarta está, por definição, nas bandas de alta frequência. A tese
> propõe olhar justamente essas bandas, em resolução nativa e de forma barata, antes de descartá-las."*

## 5.3 O "paradoxo do estágio coarse"

Na abordagem coarse-to-fine (do grosso ao fino), um estágio barato em baixa resolução decide onde
o caro vai olhar. Mas **o estágio barato não enxerga o que a redução apagou**. O HiFRA-AD mede isso
no MVTec AD original: os defeitos pequenos e fracos no mapa global têm só 28,5 % de cobertura (Tabela
17), e os defeitos fora do center-crop têm cobertura zero.

A saída lógica é que o seletor **não pode** depender do mapa reduzido. Ele precisa de evidência
nativa **barata**, e o tipo mais barato de evidência nativa é uma transformada linear e rápida, como
a wavelet. É a mesma lógica da cascata de Viola–Jones: o primeiro estágio tem de ser **barato e de
recall altíssimo**; a precisão fica para os estágios seguintes.

## 5.4 As alternativas para lidar com alta resolução (e por que não bastam)

| Estratégia | Custo | Problema |
|---|---|---|
| Reduzir tudo (padrão) | baixo | Perde os defeitos pequenos |
| Processar em alta resolução direto | proibitivo (>10×, estoura a memória) | O SimpleNet estoura; o PatchCore leva 2 s/imagem |
| **Tiling** (dividir em blocos e processar todos) | ~N blocos × custo | Caro, perde contexto global, artefatos de borda de bloco |
| **Coarse-to-fine** por mapa reduzido (HiFRA-AD) | ~2× | Paradoxo do coarse |
| **Seleção por evidência nativa barata (proposta)** | ~1× + seletor + K regiões | **A ser demonstrado**: é a tese |

---

# Parte 6 — Domínio da frequência e wavelets

## 6.1 O que é "frequência" numa imagem

A frequência espacial é a rapidez com que a intensidade varia no espaço. **Baixa frequência**:
regiões suaves, gradientes de iluminação, forma geral. **Alta frequência**: bordas, texturas
finas, ruído, **riscos e pontos**.

## 6.2 Fourier, e por que ele sozinho não serve

A **transformada de Fourier** (FFT, O(N log N)) decompõe a imagem em senoides **globais**. Ela diz
**quais** frequências existem, mas **não onde**. Um risco minúsculo vira uma pequena mudança
espalhada por todo o espectro. É útil para texturas **periódicas** (um defeito quebra os picos
regulares do espectro), mas não localiza.

**Princípio da incerteza (Heisenberg–Gabor):** não se pode ter resolução arbitrária em posição e em
frequência ao mesmo tempo: Δx·Δω ≥ constante. Toda transformada escolhe um compromisso:
- **Fourier**: frequência perfeita, posição nenhuma.
- **Pixel**: posição perfeita, frequência nenhuma.
- **STFT / Gabor**: compromisso **fixo** (janela de tamanho único).
- **Wavelet**: compromisso **adaptativo**. Janelas **curtas para alta frequência** (localiza bem
  um risco) e **longas para baixa frequência** (descreve bem a forma). É exatamente o que uma
  imagem com defeitos de vários tamanhos precisa.

## 6.3 Wavelets em termos práticos

- **Wavelet** ("ondinha"): uma função oscilante de **suporte compacto** (vale zero fora de um
  intervalo pequeno). Ela é dilatada (escala) e deslocada (posição) para analisar o sinal.
- **DWT 2D** (transformada wavelet discreta), um nível: um filtro passa-baixa (L) e um passa-alta
  (H) aplicados nas linhas e nas colunas, seguidos de subamostragem por 2. Saem **4 sub-bandas**
  de ½×½ do tamanho:
  - **LL**: aproximação (é praticamente a **imagem reduzida**);
  - **LH, HL**: detalhes horizontais e verticais (bordas);
  - **HH**: detalhes diagonais (cantos, pontos).
  Repetindo sobre o LL, tem-se a **decomposição multinível** (pirâmide). Isso é a **análise
  multirresolução de Mallat (1989)**.
- **Custo: O(N)**, linear no número de pixels (banco de filtros curtos). Para 5 MP, num CPU moderno,
  é da ordem de dezenas de milissegundos. É menos que uma passada do DINOv2.
- **Haar**: os filtros mais simples ([1, 1] e [1, −1]), os mais rápidos, de suporte mínimo (2 px):
  ótimos para detalhes abruptos. **Daubechies (dbN)**: mais suaves, com melhor separação de
  frequências.
- **Problema da DWT: variância a deslocamento** (*shift variance*). Por causa da subamostragem, um
  deslocamento de 1 px muda bastante os coeficientes, o que é ruim para comparar peças que nunca
  estão no mesmo lugar. As soluções:
  - **SWT** / *à trous*: sem subamostragem. Invariante a deslocamento, mas usa mais memória.
  - **DTCWT**: quase invariante a deslocamento, com 6 orientações e redundância de só 4×. É um bom
    candidato para a tese.
- **Estatística das wavelets em imagens naturais**: os coeficientes de detalhe são **esparsos** (a
  maioria perto de zero) e têm **caudas pesadas** (distribuição laplaciana ou gaussiana
  generalizada; Mallat, Simoncelli). Uma superfície normal produz uma distribuição conhecida de
  coeficientes, e um defeito produz coeficientes **fora dessa distribuição**. Isso dá uma base
  estatística para um escore de anomalia no próprio domínio wavelet.

## 6.4 Por que wavelet é boa para **este** problema (os 6 argumentos)

1. **Complementaridade exata com a redução.** A sub-banda LL é (quase) a imagem reduzida que o
   modelo global vê. As sub-bandas de detalhe são **exatamente** o que a redução joga fora. O
   seletor olha **o complemento** do que o modelo global olha. **É o argumento mais forte e mais
   elegante.**
2. **Localização em espaço e escala.** Defeitos são locais e de tamanhos variados. A wavelet diz
   **onde** e **em que escala** há energia anormal. O Fourier não diz onde, e o Gabor fixa uma
   escala por filtro.
3. **Custo linear e sem treino.** Roda na resolução nativa em CPU ou GPU por uma fração do custo de
   uma passada do backbone. Sem isso o seletor anularia a economia.
4. **Invariância à iluminação por construção** (detalhada na Parte 7). A iluminação lenta é de
   **baixa frequência** e vai quase toda para o LL. Dividir a energia dos detalhes pela energia
   local do LL (normalização de contraste, lei de Weber) cancela o **ganho** de iluminação. O
   **offset** (soma constante) já é eliminado pelos filtros passa-alta, que têm média zero, a
   mesma ideia da convolução de média zero do YOLA.
5. **Interpretabilidade e teoria.** Reconstrução perfeita, ortogonalidade e base matemática madura
   (Mallat, Daubechies). Cada região escolhida tem uma justificativa legível ("energia diagonal 5σ
   acima do normal na escala 2").
6. **Continuidade com a sua formação.** O TCC trabalhou com filtros de correlação no domínio da
   frequência. Bancas valorizam trajetórias coerentes. Não é argumento técnico, mas pesa.

## 6.5 Por que não outra transformada ou outro método (com a resposta honesta)

| Alternativa | O que tem de bom | Por que não é a escolha principal | Papel na tese |
|---|---|---|---|
| **Fourier / FFT** | Ótimo para texturas periódicas (Fabric) | Não localiza: um defeito pequeno se dilui no espectro | Comparação conceitual |
| **STFT / DCT em blocos** (estilo JPEG) | Localização por bloco | Escala única por bloco; artefatos de borda de bloco | Ablação opcional |
| **Banco de Gabor** | Orientação e escala finas; modela bem o córtex visual V1; clássico em têxteis | Redundante e caro (muitos filtros × escalas × orientações); não ortogonal | **Ablação** |
| **Pirâmide laplaciana** | Simples, rápida, multiescala | Sem orientação (não distingue risco horizontal de vertical) | **Ablação** (é a alternativa mais forte pela simplicidade) |
| **Pirâmide orientável / DTCWT** | Orientação + invariância a deslocamento | Mais cara que a Haar | **Variante principal** se a DWT simples sofrer com deslocamento |
| **Curvelets / shearlets** | Ótimas para bordas curvas longas | Pesadas; o defeito típico é pequeno, não uma borda longa | Citar, não usar |
| **Espalhamento** (*scattering*) | Wavelets + módulo, estável a deformações, teoria forte | Bem mais pesado; é quase uma CNN fixa | Discussão teórica |
| **Gradiente / Sobel / LoG** | Trivial e rápido | É uma "wavelet de uma escala só"; sem multiescala | Baseline mínimo da ablação |
| **Primeiras camadas de uma CNN** (features rasas aprendidas) | Adaptadas aos dados | Precisam de treino ou pré-treino; menos interpretáveis; mais caras em 5 MP | **Ablação crucial** (responde ao "por que não aprender?") |
| **Wavelets dentro da rede** (WE-PaDiM, Wave-MambaAD) | Melhoram as features | Atuam **depois** da redução, então não resolvem o "onde olhar" | Trabalhos relacionados: mostrar a diferença |

> **Posição acadêmica recomendada:** *"A wavelet é a hipótese principal por razões teóricas
> (complementaridade com a redução, localização espaço-escala, custo linear, invariância por
> construção). Mas a escolha é empírica: a tese inclui uma ablação contra a pirâmide laplaciana,
> Gabor, gradiente e features rasas aprendidas, sob o mesmo orçamento."* Isso desarma o "por que não
> X?" e mostra maturidade.

## 6.6 Outros métodos para "identificar diferenças" (o leque completo)

Detectar anomalia é, no fundo, **medir diferença em relação a uma referência**. As formas de medir:

| Método | Diferença medida contra | Invariância | Comentário |
|---|---|---|---|
| **Subtração de golden template** | Uma peça boa alinhada | Nenhuma (exige alinhamento e mesma luz) | AOI clássica; falha em granel e rotação |
| **Correlação cruzada normalizada** (NCC) | Um template | **Ganho e offset de luz** (normaliza média e variância) | **Ligação com o TCC** (filtros de correlação: MACE, OTSDF) |
| **SSIM** | Uma reconstrução ou referência | Parcial (luminância, contraste, estrutura separados) | Usado no SSIM-AE (2019) |
| **Congruência de fase** (Kovesi, 1999) | — (mede onde as componentes de Fourier estão em fase) | **Invariante a contraste e iluminação** | **Alternativa teórica forte ao seletor wavelet** — citar e talvez testar |
| **LBP / census / transformadas de posto** | Textura local | Invariantes a mudanças **monotônicas** de brilho | Clássicos em têxteis; baratos |
| **Mahalanobis / gaussiana** | Estatística das features normais | Depende das features | PaDiM |
| **kNN em features** | Banco de memória | Depende das features | PatchCore, AnomalyDINO |
| **Erro de reconstrução** | O que o modelo "acha" normal | Depende do modelo | Dinomaly, AE |
| **Discrepância aluno–professor** | Duas redes | Depende do treino | EfficientAD, RD |
| **Verossimilhança** | Densidade aprendida | Depende | Fluxos normalizantes |
| **Saliência visual** | O entorno (contraste centro–periferia) | Variável | Itti-Koch (1998); "o que chama a atenção" |
| **Testes estatísticos locais** | A distribuição local normal (χ², KS de histogramas) | Configurável | Base para p-valores por região |

## 6.7 Outros domínios com o mesmo problema (para a "generalidade")

- **Histopatologia** (lâminas inteiras, gigapixel): o mesmo dilema de "onde dar zoom". Usam
  *multiple instance learning*, zoom hierárquico e atenção. **É o trabalho relacionado
  interdomínio mais importante.**
- **Mamografia e imagem médica de alta resolução**: microcalcificações de poucos pixels, como os
  seus defeitos.
- **Sensoriamento remoto**: objetos minúsculos em imagens enormes (SAHI nasceu daí).
- **Inspeção de wafers e PCB/SMT**: o padrão repetitivo é um bom terreno para wavelets e é próximo
  do PIM. O próprio HiFRA-AD cita wafers como trabalho futuro.
- **Astronomia**: detecção de transientes por imagem-diferença, a versão extrema do "golden
  template".
- **Direção autônoma**: segmentação de anomalias na pista (Fishyscapes, SegmentMeIfYouCan). É o
  elo com o seu mestrado.
- **Sinais 1D** (vibração, RF): wavelets são padrão na detecção de falhas em máquinas. É o elo com
  os seus 14 anos de RF.

---

# Parte 7 — Iluminação: física, invariância e mudança de distribuição

## 7.1 Como a imagem se forma

Modelo simplificado (lambertiano / Retinex): **I(x) = R(x) · L(x)**, onde R é a **refletância** (a
propriedade da peça, que é onde está o defeito) e L é a **iluminação** (a propriedade da cena). O
objetivo da invariância é olhar para R e ignorar L.

- **Retinex** (Land & McCann, 1971): a iluminação varia **lentamente** (baixa frequência) e a
  refletância tem **bordas** (alta frequência). Aplicando log, log I = log R + log L: o produto vira
  soma, e um passa-alta remove boa parte de log L. **É a justificativa física do argumento 4 da
  Parte 6.4.**
- **Superfícies especulares** (metal, vidro, líquido): o **modelo dicromático** (Shafer, 1985)
  separa a reflexão difusa da especular. O **brilho especular é de alta frequência** e depende do
  ângulo da luz, então **não** é removido por passa-alta. **É a principal limitação esperada da
  invariância por wavelet:** Can, Vial e Sheet Metal com spots. Declare isso como limitação e
  hipótese de estudo, não esconda.
- **Técnicas de iluminação industrial** (do MVTec AD 2):
  - **Campo claro** (*bright-field*): luz difusa frontal.
  - **Campo escuro** (*dark-field*): luz rasante; o fundo fica escuro e os riscos brilham.
  - **Contraluz** (*back-light*): silhueta e transparência.

## 7.2 As mudanças de luz no MVTec AD 2

1. **Exposição** (sub/superexposta): para uma câmera linear, é quase um **ganho** global → invariante
   por normalização.
2. **Fontes adicionais** (spots): **gradientes** (baixa frequência, em grande parte removíveis) e
   **reflexos especulares** (alta frequência, difíceis).
3. **Temperatura de cor** (Rice, Walnuts): um ganho por canal → normalização por canal.

## 7.3 Três estratégias contra a mudança de luz

| Estratégia | Ideia | Exemplos | Prós | Contras |
|---|---|---|---|---|
| **Aumento de dados** (*data augmentation*) | Simular a luz no treino | Brilho, contraste, gama, spots sintéticos (RoBiS, Filter-Former) | Simples; funciona em parte | Só cobre o que você simulou; o próprio artigo pergunta se prejudica o caso regular |
| **Invariância por construção** | A representação não "vê" a luz | Convolução de média zero (YOLA), razão de canais em frequência (FRBNet), NCC, congruência de fase, **detalhe wavelet normalizado** | Não depende de adivinhar a mudança | Pode remover sinal útil (um defeito que é só "mais escuro") |
| **Adaptação em tempo de teste** (TTA) | Ajustar o modelo ou o limiar com dados de teste não rotulados | Recalibrar estatísticas, *batch norm* adaptativo | Reage a mudanças reais | Risco de se adaptar ao defeito; exige vários exemplos de teste |

**Posição da tese:** invariância por construção no **seletor** (barato e teórico) + recalibração em
tempo de teste no **limiar**. O aumento de dados fica como baseline de comparação.

## 7.4 Tipos de mudança de distribuição (vocabulário)

- **Covariate shift**: muda p(x), a aparência das imagens; a relação "normal/defeito" não muda.
  **É o caso da luz no MVTec AD 2.**
- **Label shift**: muda a proporção de defeitos.
- **Concept shift**: muda o que conta como defeito.
- **Generalização de domínio** (*domain generalization*): treinar para funcionar em domínios não
  vistos sem acesso a eles. **Adaptação de domínio** (*domain adaptation*): ter acesso a dados do
  domínio-alvo.

---

# Parte 8 — Decisão: limiares, calibração e predição conformal

## 8.1 O problema do limiar

O modelo produz **escores** contínuos, mas a fábrica precisa de **aceita ou rejeita**. Sem
defeitos na validação, o limiar só pode vir **das normais**, controlando os **falsos alarmes**, não
a perda de defeitos. As opções:
- **μ + kσ**: supõe uma distribuição gaussiana (falsa para escores de anomalia, que têm cauda
  pesada).
- **Quantil empírico**: ex.: o 99º percentil dos escores normais. Sem suposição de forma, mas sem
  garantia formal em amostra finita.
- **Conformal**: o quantil "corrigido" com **garantia em amostra finita**.

## 8.2 Predição conformal em 5 minutos

**Hipótese de trocabilidade** (*exchangeability*): os dados de calibração e de teste vêm do mesmo
processo, em qualquer ordem. É mais fraca que i.i.d.

**Algoritmo (versão "split", para anomalia por imagem):**
1. Separe n imagens normais de **calibração** (que não foram usadas no treino).
2. Calcule o escore de cada uma, s₁…sₙ (ex.: o máximo do mapa de anomalia).
3. Escolha o nível de falso alarme α (ex.: 5 %).
4. O limiar t é o ⌈(n+1)(1−α)⌉-ésimo menor escore.
5. **Garantia:** para uma nova imagem normal trocável, P(escore > t) ≤ α.

**O p-valor conformal** de uma imagem de teste é p = (1 + #{sᵢ ≥ s_teste}) / (n + 1). Um p pequeno
indica anomalia. Isso permite **controlar o FDR** sobre um lote (Bates et al., 2023).

**Detalhe que um orientador detalhista pode levantar: o tamanho da validação.** O menor α
alcançável é ~1/(n+1). No MVTec AD 2 a validação tem de **19 (Sheet Metal) a 48 imagens** por
categoria, então o α mínimo fica entre ~5 % e ~2 %. Com tão poucas imagens, a garantia é **fraca e
granular**. Saídas a discutir:
- calibrar com **regiões** em vez de imagens (mais amostras, mas correlacionadas, o que viola a
  trocabilidade);
- usar validação cruzada ou jackknife+ para reaproveitar o treino;
- declarar a limitação.

**Mostre que você sabe disso antes que ele pergunte.**

## 8.3 Por que a mudança de luz quebra a garantia

Com calibração na luz regular e teste com luz nova, os escores normais de teste **ficam maiores**
(o modelo estranha a luz). A trocabilidade cai e a taxa de falsos alarmes real **excede α**. É
exatamente a lacuna L2+L3. As linhas de solução da literatura:
- **Conformal ponderado** (Tibshirani et al., 2019): repondera a calibração pela razão de
  densidades teste/treino. Precisa estimar essa razão.
- **Conformal adaptativo** (Gibbs & Candès, 2021): ajusta α online com base nos erros recentes.
  Precisa de retorno (*feedback*).
- **Recalibração não supervisionada**: usar a distribuição dos escores de um **lote de teste** não
  rotulado, supondo maioria normal, para reajustar o limiar. **Cuidado:** no MVTec AD 2 os testes
  têm **mais imagens defeituosas do que normais** (p ≈ 0,55–0,75), o que viola a hipótese de
  maioria normal. Na linha de produção real a maioria é normal. **Diga isso: é uma diferença entre
  benchmark e realidade que a tese precisa tratar.**
- **Invariância antes da calibração**: se o escore já for invariante à luz, a trocabilidade é
  aproximadamente restaurada. **É a sinergia entre as contribuições C2 e C3.**

## 8.4 Orçamento com garantia (a parte original da C1)

- **Controlar o que é possível**: com imagens normais dá para garantir, de forma conformal, que a
  **área processada em peças normais** não exceda B (o desperdício de computação).
- **Estimar o que não é possível garantir**: o **recall de defeitos** não pode ser garantido sem
  defeitos. A tese o **estima** com defeitos sintéticos minúsculos e o **valida** no TEST_pub.
  **Seja explícito: a garantia formal vale para o custo; para o recall há uma estimativa empírica.**

---

# Parte 9 — Filosofia, metodologia e posicionamento

## 9.1 Feito à mão × aprendido: "a lição amarga"

Rich Sutton ("The Bitter Lesson", 2019): na história da IA, os métodos gerais que **escalam com
computação** sempre venceram o conhecimento embutido à mão. Um orientador pode usar isso contra as
wavelets: *"por que usar um filtro feito à mão em 2027?"*

**Respostas:**
1. A lição vale **quando computação e dados escalam**. A tese é justamente sobre o regime em que
   **não escalam**: hardware de 6–8 GB na linha, latência de milissegundos e 137 a 432 imagens de
   treino por categoria.
2. A tese **não substitui** o modelo aprendido: usa o feito à mão para **dirigir** o aprendido. É
   um híbrido, como um sistema de atenção biológico (a fóvea).
3. **Viés indutivo** (*inductive bias*): com poucos dados, um bom prior vence. A wavelet codifica
   priors verdadeiros (localidade, multiescala, iluminação suave).
4. A teoria (garantias, invariância exata) **não vem de graça** em modelos aprendidos.
5. E a tese **testa** isso: a ablação contra features rasas aprendidas dá a resposta empírica.

## 9.2 O "Quadrante de Pasteur"

Stokes (1997) classificou a pesquisa por dois eixos: busca de entendimento × consideração de uso.
- **Bohr**: ciência pura.
- **Edison**: aplicação pura.
- **Pasteur**: **pesquisa básica inspirada pelo uso**.

**A tese está no quadrante de Pasteur:** o problema vem da fábrica (orçamento, luz, defeitos
minúsculos), mas a contribuição é conceitual (seleção com garantia, invariância por construção).
É a resposta para *"isso não é engenharia?"*.

## 9.3 Benchmarks, saturação e a Lei de Goodhart

*"Quando uma medida vira meta, deixa de ser uma boa medida"* (Goodhart). O MVTec AD saturou: a
área otimizou o benchmark, não o problema. O MVTec AD 2 reage com teste privado, AU-PRO₀.₀₅ e
custo reportado. **A tese adota a postura crítica:** reportar o que importa (SegF1, |rel|,
latência, cobertura de defeitos pequenos), mesmo que pareça pior no ranking.

## 9.4 Ineditismo: o que exatamente é novo

Numa tese, "inédito" não significa "nunca usaram wavelets" (já usaram desde os anos 1990), e sim
**uma combinação nova que resolve um problema aberto, com evidência**. A formulação defensável:

> *"Até onde a revisão alcança, nenhum trabalho usa evidência de frequência em resolução nativa
> para decidir, sob orçamento controlado, onde aplicar um detector de anomalias profundo, nem avalia
> essa seleção sob mudança de iluminação real (MVTec AD 2, TEST_priv,mix)."*

Cada parte é verificável e foi checada nas buscas até 12/2026. Se o orientador conhecer algo
contrário, a resposta é: *"ótimo, preciso ler; muda o posicionamento, não o problema"*.

## 9.5 Resultados negativos

O piloto pode mostrar que a wavelet **não** cobre melhor os defeitos. Isso também é conhecimento:
*"a evidência de alta frequência nativa não discrimina defeitos de textura normal em X, Y e Z"*.
Publicável como diagnóstico. É por isso que existe o plano B.

## 9.6 Reprodutibilidade e ética

- Código aberto, sementes fixas, versões de bibliotecas, *hardware* declarado.
- Licença do MVTec AD 2: **CC BY-NC-SA 4.0** (não comercial). Dados de empresa: NDA e autorização.
- O uso de IA na escrita e no código deve seguir as regras do PPGEE e dos periódicos (declarar
  quando exigido).

---

# Parte 10 — Perguntas prováveis do orientador (e como responder)

**1. "O que exatamente é inédito? Wavelet em inspeção é dos anos 90."**
Concordar: a wavelet como detector é antiga. O inédito é usá-la como **seletor sob orçamento** para
um detector profundo moderno, em resolução nativa, com o custo controlado e avaliada sob luz real
(Parte 9.4). O trabalho mais próximo, o HiFRA-AD, seleciona pelo mapa reduzido e mede o próprio
ponto cego (28,5 %).

**2. "Por que não simplesmente fazer tiling de tudo?"**
Custo: 17 a 50 passadas contra ~5 (Tabela 9 do HiFRA-AD), e 6 GB de VRAM. O tiling é o **teto de
acurácia** da comparação (H2: ≥ 95 % dele com ≤ 25 % do custo).

**3. "Por que wavelet e não Gabor ou uma CNN rasa?"**
Os seis argumentos (6.4), com destaque para a complementaridade com a redução e o custo O(N). E a
ablação (6.5) responde empiricamente.

**4. "Textura normal tem muita alta frequência (Fabric). O seletor não vai disparar em tudo?"**
Sim, se usar a energia bruta. Por isso o escore é o **desvio em relação à estatística normal** dos
coeficientes (por posição quando a peça é alinhada; por kNN de descritores locais quando não é,
como nos itens a granel). É a pergunta Q1 do piloto.

**5. "E os reflexos especulares? Não são alta frequência?"**
São. É a limitação conhecida (7.1). Hipótese: a forma e a orientação dos coeficientes de um
reflexo diferem das de um risco. Se não diferirem, a recalibração em tempo de teste e o estágio
profundo filtram. Medir separadamente por tipo de luz no TEST_pub.

**6. "Como garantir que o seletor não perde defeitos?"**
Não dá para garantir sem defeitos. Garante-se o **custo** com normais (conformal) e **estima-se** o
recall com defeitos sintéticos, validando no TEST_pub (8.4). Honestidade sobre o que é garantia e
o que é estimativa.

**7. "Por que não supervisionado se a fábrica tem alguns defeitos?"**
Os defeitos novos são os mais caros, e a supervisão enviesa para os conhecidos. Extensão possível:
*few-shot* de defeitos para **calibrar o recall**, mantendo o detector não supervisionado.

**8. "Por que DINOv2 e não um modelo treinado (Dinomaly)?"**
O laptop de 6 GB não treina o Dinomaly no regime do artigo (12,5 GB). O DINOv2 sem treino
(AnomalyDINO, SuperAD) é competitivo e **o seletor é agnóstico ao detector**: ele vale para
qualquer modelo do estágio 2. Testar com dois detectores mostra essa generalidade.

**9. "Qual a métrica principal e por quê?"**
SegF1, porque é a decisão real e o ranking oficial. Secundárias: AU-PRO₀.₀₅ (rigor de localização),
|rel| (luz), cobertura × orçamento (seletor) e latência/VRAM (custo).

**10. "Como você evita ajustar no teste?"**
Hiperparâmetros na validação e no TEST_pub com **a luz regular**. As imagens de luz alterada do
TEST_pub ficam só para análise. O privado só pelo servidor, com submissões contadas.

**11. "Generaliza para além do MVTec AD 2?"**
MVTec-HD, VisA-HD, RealIAD-HD (HiAD) e um domínio externo (wafer, PCB ou histopatologia). **Não** o
Real-IAD original, que se resolve em baixa resolução.

**12. "Quanto tempo leva? Cabe no prazo?"**
O piloto de 2 meses decide. As contribuições são incrementais e cada uma rende um artigo. O plano B
(Tema 1) reaproveita tudo.

**13. "O que acontece se o HiAD ou outro publicar isso antes?"**
O posicionamento muda para comparação e extensão (garantias, luz). Por isso: publicar o piloto
cedo e manter alertas de citação.

**14. "Qual a sua contribuição teórica, além de um pipeline?"**
(a) A formalização seleção-sob-orçamento com controle conformal do custo; (b) a análise de
invariância (o que o detalhe wavelet normalizado cancela e o que não cancela: ganho e offset sim,
especular não); (c) a decomposição complementar LL × detalhes como justificativa do seletor.

---

# Parte 11 — Glossário

> Ordem alfabética. (→) indica um termo relacionado no glossário.

- **Ablação** (*ablation study*): experimento que remove ou troca um componente para medir a sua
  contribuição.
- **Aliasing**: artefato de amostragem insuficiente; altas frequências viram baixas (moiré).
  Evitado com um passa-baixa antes de reduzir.
- **Análise multirresolução** (*multiresolution analysis*, MRA): a teoria de Mallat (1989) para
  decompor um sinal em aproximações e detalhes em escalas sucessivas (→ DWT).
- **Anomalia estrutural / lógica**: ver Parte 1.3.
- **Antialiasing**: filtragem passa-baixa antes da subamostragem.
- **AP** (*average precision*): área sob a curva precisão × recall.
- **AU-PRO_L**: área sob a curva PRO × FPR até FPR = L, normalizada. L = 0,30 (tolerante) ou 0,05
  (MVTec AD 2).
- **AUROC**: área sob a curva ROC. I- (imagem) e P- (pixel).
- **Backbone**: a rede pré-treinada que extrai features.
- **Banco de memória** (*memory bank*): o conjunto de features normais guardadas para comparação
  (→ PatchCore).
- **Baseline**: o método de referência para comparação.
- **Bottleneck**: uma camada estreita que força compressão (no Dinomaly, evita reconstruir o
  anômalo).
- **Bright-field / dark-field / back-light**: campo claro / campo escuro / contraluz (Parte 7.1).
- **Calibração**: ajustar escores ou limiares para que tenham um significado probabilístico ou de
  taxa de erro.
- **Campo receptivo**: a região de entrada que afeta uma posição do mapa de features.
- **Cascata** (*cascade*): uma sequência de estágios de custo crescente que descartam casos fáceis
  (Viola–Jones).
- **Center-crop**: recorte central depois do redimensionamento; descarta as bordas (o HiFRA-AD
  perde ~23 % da área).
- **CLIP**: modelo imagem-texto (2021); base do zero-shot (WinCLIP).
- **Coarse-to-fine**: do grosso ao fino; uma passada barata global, depois uma refinada local.
- **Cobertura** (*coverage*): a fração de cada defeito dentro das regiões selecionadas.
- **Congruência de fase** (*phase congruency*): medida de borda invariante a contraste (Kovesi).
- **Congelado** (*frozen*): pesos não treinados.
- **Conformal (predição)**: método de garantia de cobertura em amostra finita sob trocabilidade
  (Parte 8).
- **Coreset**: um subconjunto representativo que reduz o banco de memória.
- **Covariate shift**: mudança em p(x) com p(y|x) fixa (Parte 7.4).
- **CutPaste**: cria anomalias sintéticas recortando e colando pedaços da própria imagem.
- **Daubechies (dbN)**: família de wavelets ortogonais de suporte compacto.
- **DINOv2 / DINOv3**: ViTs autossupervisionados (Meta) com features densas excelentes.
- **Divisive normalization**: dividir uma resposta pela energia do entorno (modelo do córtex;
  Heeger, 1992) (→ lei de Weber).
- **Domínio da frequência**: a representação por componentes de frequência (Fourier, wavelet).
- **DTCWT**: wavelet complexa de árvore dupla; quase invariante a deslocamento, com 6 orientações.
- **DWT**: transformada wavelet discreta (com subamostragem) → 4 sub-bandas por nível.
- **Early exit**: rede que para antes quando já está confiante.
- **Escore de anomalia** (*anomaly score*): um número que cresce com a "anormalidade" (por pixel →
  mapa; por imagem → máximo ou média do topo).
- **Exchangeability** (trocabilidade): a distribuição conjunta não muda ao permutar as amostras;
  hipótese do conformal.
- **F1**: média harmônica de precisão e recall.
- **FDR** (*false discovery rate*): a fração esperada de falsos entre os rejeitados
  (Benjamini–Hochberg).
- **Feature**: um vetor que descreve a aparência; a saída de uma camada da rede.
- **Few-shot / zero-shot**: poucas / nenhuma imagem da categoria-alvo.
- **FLOPs / MACs**: operações em ponto flutuante / multiplicações-acumulações (1 MAC ≈ 2 FLOPs).
- **Fluxo normalizante** (*normalizing flow*): rede inversível que mapeia features para uma
  gaussiana; o escore é −log p.
- **Foundation model**: um modelo grande pré-treinado em dados amplos, reutilizado em várias tarefas.
- **Fóvea / visão foveada**: alta resolução só no centro de atenção (biologia → computação
  seletiva).
- **FPR / TPR**: taxa de falsos / verdadeiros positivos.
- **FWER** (*family-wise error rate*): a probabilidade de pelo menos um falso alarme em um conjunto
  de testes (→ Holm).
- **Gabor (filtro)**: senoide × gaussiana; localização ótima espaço-frequência para uma escala e
  orientação.
- **Golden template**: imagem de referência de uma peça boa para subtração.
- **Haar**: a wavelet mais simples ([1, 1], [1, −1]).
- **Holm (correção)**: ajuste sequencial de p-valores para múltiplos testes, controlando o FWER.
- **Inductive bias** (viés indutivo): suposições embutidas no modelo que guiam a generalização.
- **Invariância**: a saída não muda sob uma transformação (ex.: ganho de luz).
- **kNN**: k vizinhos mais próximos; o escore é a distância.
- **Lei de Weber**: a percepção de diferença é proporcional à intensidade de base → normalizar o
  detalhe pela intensidade local.
- **LL / LH / HL / HH**: sub-bandas da DWT 2D (aproximação, horizontal, vertical, diagonal).
- **Mapa de anomalia** (*anomaly map*): escore por pixel.
- **Modelo dicromático**: reflexão = difusa + especular (Shafer, 1985).
- **Multi-class / one-for-all / unified**: um modelo para todas as categorias.
- **NCC**: correlação cruzada normalizada; invariante a ganho e offset.
- **Nyquist–Shannon**: amostrar a pelo menos o dobro da maior frequência.
- **One-class classification**: aprender só com uma classe (normal).
- **Otimismo de seleção**: inflar resultados por escolher configurações olhando o teste.
- **Pareto (fronteira)**: os métodos não dominados em acurácia × custo.
- **Patch / token**: um pedaço da imagem; no ViT, cada patch P×P vira um token.
- **PatchCore**: banco de memória de patches + coreset + kNN (CVPR 2022).
- **Pirâmide laplaciana**: decomposição multiescala por diferenças de gaussianas (Burt & Adelson,
  1983).
- **Pirâmide orientável** (*steerable pyramid*): multiescala e multiorientação, invariante a
  deslocamento (Simoncelli).
- **PRO** (*per-region overlap*): a média, entre componentes de defeito, da fração detectada.
- **P-valor conformal**: (1 + #{calibração ≥ teste}) / (n + 1).
- **Quadrante de Pasteur**: pesquisa básica inspirada pelo uso (Stokes, 1997).
- **Recall de propostas**: a fração de objetos cobertos por um conjunto de propostas de região
  (Hosang et al.).
- **Reconstrução (métodos)**: o escore é o erro entre a entrada e a reconstrução "normal".
- **Register tokens**: tokens extras do DINOv2 que limpam artefatos de atenção.
- **Retinex**: teoria de separar refletância e iluminação (Land, 1971).
- **ROI** (*region of interest*): uma região selecionada para processamento.
- **Scattering transform**: cascata wavelet + módulo, estável a deformações (Mallat, 2012).
- **SegF1**: F1 por pixel depois do limiar (métrica oficial do VAND).
- **Shift variance**: sensibilidade da DWT a pequenos deslocamentos.
- **SOTA**: estado da arte.
- **Especular**: reflexão tipo espelho; alta frequência e dependente do ângulo.
- **STFT**: Fourier em janelas de tamanho fixo.
- **Suporte compacto**: a função é zero fora de um intervalo finito.
- **SWT** / *à trous*: wavelet estacionária (sem subamostragem), invariante a deslocamento.
- **TEST_pub / TEST_priv / TEST_priv,mix**: partições do MVTec AD 2 (Parte 4.3).
- **Tiling**: dividir a imagem em blocos e processar cada um.
- **Training-free**: sem ajuste de pesos.
- **TTA** (*test-time adaptation*): adaptação em tempo de teste com dados não rotulados.
- **UAD**: detecção de anomalias não supervisionada.
- **Vazamento** (*leakage*): informação do teste contaminando o treino ou o ajuste.
- **ViT**: Vision Transformer.
- **Wavelet**: função oscilante de suporte compacto usada em análise multiescala.
- **|rel|**: diferença relativa de SegF1 entre a luz regular e a mista.

---

# Parte 12 — Plano de leitura (8 semanas, cerca de 1 h por dia)

| Semana | Ler | Objetivo |
|---|---|---|
| 1 | MVTec AD 2 (de novo, agora com este material ao lado); Bergmann et al., MVTec AD (IJCV 2021), seção de métricas | Dominar o protocolo e as métricas |
| 2 | **PatchCore** (CVPR 2022); **PaDiM** (2020); **EfficientAD** (WACV 2024) | As três famílias clássicas |
| 3 | **Dinomaly** (CVPR 2025); **AnomalyDINO** (WACV 2025); DINOv2 (só a introdução e a seção de features densas) | Foundation models em anomalia |
| 4 | **HiFRA-AD** (o PDF que você tem); **HiAD**; **Tiled Ensemble**; o relatório do **VAND 3.0** | O estado da arte em alta resolução |
| 5 | Mallat, *A Wavelet Tour of Signal Processing* (caps. 1, 4, 7) **ou** Gonzalez & Woods, *Processamento Digital de Imagens* (cap. de wavelets); um survey de inspeção de tecidos por Gabor/wavelets | Base de wavelets |
| 6 | Angelopoulos & Bates, *"A Gentle Introduction to Conformal Prediction"* (arXiv 2107.07511); Bates et al., *"Testing for outliers with conformal p-values"* | Base de conformal |
| 7 | Viola–Jones (2001); Hosang et al., *"What makes for effective detection proposals?"*; um artigo de zoom em lâminas de histopatologia | Computação seletiva e analogias |
| 8 | YOLA (NeurIPS 2024); FRBNet; Land & McCann (Retinex); Kovesi (congruência de fase) | Invariância à iluminação |

**Dica de leitura de artigos** (método das três passadas, de Keshav):
1. Título, resumo, figuras e conclusão (10 min): *de que se trata?*
2. Introdução, método por alto e tabelas (1 h): *o que fizeram e o que mostraram?*
3. Detalhes, equações e protocolo (várias horas): *conseguiria reproduzir? onde está o ponto fraco?*

Para cada artigo, anote **lacuna, método, métrica, número principal e ponto fraco**.
