# Pré-projeto de doutorado — versão 0 (para a conversa com o orientador)

> Preparado em 10/12/2026 a partir da leitura do MVTec AD 2 (IJCV, 2026) e da literatura de 2024–2026.
> É um ponto de partida para a conversa, não um texto para submissão. As afirmações de ineditismo valem
> **para as buscas feitas até 10/12/2026** e precisam ser confirmadas no Google Scholar, no arXiv e com
> o orientador.

---

## 0. Resumo em um parágrafo

Câmeras industriais capturam imagens de 2,6 a 5 MP, mas os detectores de anomalia trabalham em
256–448 px. No MVTec AD 2, aumentar a resolução **dobra** a qualidade da localização (PatchCore vai
de 28,8 % para 62,3 % de AU-PRO₀.₀₅), mas o custo cresce **mais de 10×**. Os métodos que tentam
economizar só refinam as regiões que já parecem suspeitas na imagem reduzida (HiFRA-AD, 2026). Por
isso perdem justamente os **defeitos pequenos e fracos**, que somem na redução: o próprio HiFRA-AD
cobre só 28,5 % deles, e isso no MVTec AD **original**, onde os defeitos são maiores. **Ninguém mediu
essa cobertura no MVTec AD 2**, e nenhum desses métodos foi avaliado sob **mudança de iluminação**. A proposta é um
**rastreador barato em resolução nativa, invariante à iluminação e baseado no domínio da
frequência**. Ele decide *onde* gastar a computação cara, sob um orçamento de computação controlado.
A ele se junta uma **decisão calibrada** (limiar) que continua válida quando a iluminação muda. Tudo
é medido como o problema real: SegF1 com limiar tirado só de imagens normais, latência e memória em
GPU de 6 GB.

**Título provisório:** *Inspeção visual de anomalias em alta resolução sob orçamento de computação:
seleção de regiões no domínio da frequência e decisão calibrada robustas à iluminação.*

---

## 1. Lacunas do MVTec AD 2 e o que já foi feito sobre elas

Fonte: Seção 4.3 e "Limitations and Future Work" do artigo, mais os números das Tabelas 7–12.

| # | Lacuna | Explícita no artigo? | Quem já atacou (até 12/2026) | O que sobra | Serve de tese? |
|---|---|---|---|---|---|
| L1 | **Alta resolução eficiente.** Ganho grande com a resolução, mas custo >10× | Sim | Tiled Ensemble (CVPRW 2024), HiAD (arXiv 2025/26), HiFRA-AD (Symmetry 2026), tiling no VAND 3.0 | **Escolher onde olhar sem depender do mapa reduzido**, com orçamento controlado | **Sim (núcleo)** |
| L2 | **Limiar só com imagens normais.** O PatchCore tem bom AU-PRO e F1 de 3,7 % | Sim | Pós-processamento morfológico (ISVL, RoBiS no VAND 3.0); conformal com FPR por imagem (Mathematics 2025) | **Limiar que continua válido sob luz nunca vista**: o conformal assume dados trocáveis, o que o TEST_priv,mix quebra | **Sim (contribuição 3)** |
| L3 | **Robustez à iluminação.** EfficientAD 30,8→19,2; MSFlow 24,3→11,9 | Sim | Data augmentation (RoBiS, Filter-Former); DINOv2 sem treino (SuperAD/SuperADD) | O \|rel\| ainda vai de 4 a 12 %, e **em alta resolução a queda piora** (MSFlow em Wall Plugs: 65,1→1,1) | Sim, como requisito transversal |
| L4 | **Benchmark em hardware embarcado** (Jetson, Hailo int8) | Sim | Ninguém no VAND 3.0 informou latência nem memória | Medir sempre | Não sozinha; vira o protocolo |
| L5 | Avaliar mais métodos | Sim | VAND 3.0 e 4.0, leaderboard | — | Não |
| L6 | **A decisão por imagem não vale mais que rejeitar tudo.** O F1 por imagem do DSR = 2p/(1+p) (Can: 70,8 %) | Não (achado nosso) | — | Entra na motivação de L2 | Motivação |
| L7 | **Can não é um problema de resolução.** Em metade da resolução ainda fica em 13–27 % | Não (achado nosso) | — | Variabilidade normal e reflexo: fora do escopo, declarar como limitação | Não |

**Conclusão:** o artigo **fornece, sim, material substancial**. L1, L2 e L3 são declaradas pelos
próprios autores, ainda estão abertas e se reforçam entre si. O que **não** vale a pena é tomar uma
delas isoladamente na forma ingênua: tiling ou coarse-to-fine simples já foram publicados, e
"testar data augmentation" é raso para uma tese.

---

## 2. Por que seguir pela 3.2.A, mas reformulada

### 2.1 O que o HiFRA-AD faz (leitura completa do PDF, `tema\symmetry-18-01922.pdf`)

*Symmetry* (MDPI) 18(11):1922, 17/11/2026. Autor único (Yangu Chen, Shanghai University of
Engineering Science), sem financiamento e com código só sob pedido. Um único modelo é treinado por
dataset, para todas as categorias (*one-for-all*), por 40 mil iterações.

- DINOv2 ViT-S/14 congelado, decodificador no estilo Dinomaly2. Entrada redimensionada para 448 com
  **center-crop de 392**.
- "Resíduo de alta frequência": F + 0,2·(F − média 3×3 de F), aplicado **sobre os tokens e só no
  treino**. Não é um rastreador de alta frequência na imagem.
- Seleção: **K = 4 caixas** de lado 0,25 × 392 = 98 px, escolhidas pelos **picos do mapa global em
  392 px**. Cada caixa é recortada da imagem original e **redimensionada de novo para 392**. Numa
  imagem de 2448 px, a caixa corresponde a ~535 px nativos, ou seja, ainda é reduzida ~1,4×. **Não
  é resolução nativa.**
- Fusão "não supressiva": o mapa final ≥ mapa global.
- No MVTec AD 2: **só TEST_priv**, só **AU-PRO₀.₃₀** e métricas sem limiar. **Não reporta
  TEST_priv,mix, AU-PRO₀.₀₅, SegF1 nem resultados por categoria.** HiFRA-AD-S tem 59,8 de AU-PRO₀.₃₀,
  contra 57,1 do Dinomaly2-B. Os números de baseline diferem dos do artigo original (PatchCore 46,5
  contra 53,8), sem explicação do protocolo.
- Custo (RTX 4090): latência de 10,0 → 20,8 ms e memória de inferência de 2,1 → 5,5 GB (ViT-S).
- Hiperparâmetros ajustados com as anotações de teste do MVTec AD. O próprio autor admite o
  "otimismo de seleção".
- **Orçamento espacial:** com 4 caixas de lado 0,25, a área processada em alta resolução é no máximo
  ~19,1 % da imagem original.
- **A falha que nos interessa** (Seção 4.6, Tabela 17, **medida só no MVTec AD original**): defeitos
  pequenos (<0,25 % da área) têm 45,8 % de cobertura média; os fracos no mapa global, 42,1 %; os
  pequenos **e** fracos, **28,5 %** (recall@50 % de 33,3 %). Os defeitos fortes no mapa global têm
  90,2 %. O autor conclui que "o refinamento esparso é mais eficaz quando a evidência do defeito
  sobrevive ao redimensionamento global". Nas conclusões, ele chama isso de "dependência de cobertura
  da seleção por picos".
- **Defeitos de borda:** o center-crop 448→392 descarta ~23 % da área da imagem, e os defeitos que
  caem fora dele têm **cobertura zero**, o que o próprio artigo admite. O MVTec AD 2 tem muitos
  defeitos de borda.
- Trabalho futuro declarado: só "wafers de silício com padrão e têxteis complexos". Iluminação e
  alta resolução nativa não aparecem.

### 2.2 Onde está a tese

O HiFRA-AD é a prova empírica do "paradoxo do estágio coarse": **quem escolhe as regiões olhando a
imagem reduzida não acha o que a redução apagou.** A contribuição é inverter isso. O sinal de
seleção vem da **imagem nativa** e é barato o bastante para não anular a economia. Além disso, é
robusto à luz, porque os spots e gradientes do TEST_priv,mix geram alta frequência espúria que
consumiria o orçamento.

A proposta também dá continuidade à minha trajetória:
- o domínio da frequência vem do TCC (filtros de correlação);
- a robustez à iluminação e o critério de "otimizar pela métrica da tarefa" vêm do mestrado;
- o chão de fábrica com orçamento de hardware vem da experiência em NPI na indústria.

**Linhagem da ideia.** A arquitetura segue o princípio da **cascata atencional** (Viola–Jones,
2001): um estágio barato e de recall alto decide onde gastar o estágio caro. A seleção é avaliada
como na literatura de **propostas de região** (Hosang et al., 2015: recall × número de propostas).
Wavelets e Gabor para detectar defeitos em texturas existem **desde os anos 1990**; a novidade não é
a transformada, e sim o seu papel de **seletor sob orçamento** para um detector profundo em
resolução nativa. O análogo mais próximo em outro domínio é o zoom hierárquico em lâminas de
histopatologia (gigapixel).

**Por que wavelets.** A sub-banda LL da DWT é praticamente a imagem reduzida que o modelo global vê,
e as sub-bandas de detalhe são **exatamente o que a redução descarta**. O seletor examina o
complemento do que o modelo global examina, com custo O(N). A escolha será confrontada numa
ablação com pirâmide laplaciana, banco de Gabor, gradiente/LoG, congruência de fase e features
rasas aprendidas, sob o mesmo orçamento.

---

## 3. Problema, perguntas e hipóteses

**Problema.** Dado um orçamento de computação (latência ou memória) e só imagens normais para
treinar e calibrar, como localizar e decidir sobre defeitos minúsculos em imagens industriais de
2,6 a 5 MP, mantendo o desempenho quando a iluminação muda?

**Perguntas de pesquisa**
- **Q1.** Um descritor barato no domínio da frequência, calculado em resolução nativa e normalizado
  contra iluminação, cobre os defeitos pequenos e fracos melhor do que os picos do mapa em baixa
  resolução, com a mesma área processada?
- **Q2.** É possível escolher o orçamento (quantas regiões e quais) por imagem, com controle
  estatístico da área desperdiçada em peças normais e uma estimativa da taxa de defeitos perdidos?
- **Q3.** Como manter a validade do limiar de decisão, calibrado com a luz do treino, quando a
  iluminação de teste muda (TEST_priv,mix)?

**Hipóteses (quantificáveis; os números são metas a discutir)**
- **H1.** Com a mesma fração de área processada em alta resolução (ex.: 10 %), o rastreador nativo
  cobre ≥ 2× mais defeitos pequenos e fracos do que a seleção por picos do mapa global. Referência:
  28,5 % no HiFRA-AD, medido no MVTec AD original. No MVTec AD 2 a cobertura ainda não foi medida;
  o piloto mede.
- **H2.** O pipeline atinge ≥ 95 % do SegF1 da inferência densa em resolução nativa (tiling
  completo) com ≤ 25 % dos FLOPs e cabe em uma GPU de 6 GB.
- **H3.** A normalização contra iluminação, no rastreador e na calibração, reduz o \|rel\| entre
  TEST_priv e TEST_priv,mix para menos da metade do \|rel\| do mesmo pipeline sem ela.

---

## 4. Método proposto (esboço)

```
imagem nativa (2,6–5 MP)
   │
   ├─(E0) rastreador barato, nativo, invariante à luz ──► mapa de "surpresa" em frequência
   │        ex.: energia de sub-bandas wavelet / alta frequência dividida pela
   │        energia local de baixa frequência (normalização de contraste à la Retinex),
   │        comparada a um banco de estatísticas de imagens normais (kNN rápido)
   │
   ├─(E1) seleção sob orçamento ──► K regiões (K variável por imagem)
   │        quantis calibrados em imagens normais (área desperdiçada ≤ B);
   │        recall estimado com defeitos sintéticos minúsculos
   │
   ├─(E2) detector forte só nas regiões, em resolução nativa
   │        DINOv2/v3 sem treino (estilo AnomalyDINO/SuperAD) ou um modelo já treinado,
   │        mais uma passada global barata para o contexto
   │
   └─(E3) decisão calibrada ──► máscara binária + aceito/rejeitado
            limiar conformal com imagens normais; recalibração em tempo de teste
            com estatísticas não rotuladas quando a iluminação muda
```

**Contribuições esperadas (formato de 3 artigos)**
1. **C1 (E0 + E1):** seleção de regiões em resolução nativa no domínio da frequência sob orçamento,
   com análise de cobertura × orçamento. É o núcleo; mira CVPR/ICCV/ECCV, ou WACV e o workshop VAND
   como primeiro passo.
2. **C2 (invariância):** normalização de iluminação no rastreador e nas features, avaliada em
   TEST_priv,mix. Mira periódico (ex.: Pattern Recognition, IEEE TII).
3. **C3 (E3):** limiar com garantia que se mantém sob mudança de iluminação, mais o pipeline inteiro
   medido em hardware restrito. Mira periódico ou conferência de aplicação.

**O que é inédito (pelas buscas até 10/12/2026)**
- A seleção de regiões a partir de **evidência nativa no domínio da frequência**. Os trabalhos
  existentes selecionam pelo mapa reduzido (HiFRA-AD), processam tudo (HiAD, Tiled Ensemble, ISVL)
  ou usam wavelets **dentro** das features (WE-PaDiM, Wave-MambaAD), não para decidir onde olhar.
- Um **orçamento adaptativo com controle estatístico**. O HiFRA-AD usa K = 4 fixo.
- Uma **calibração conformal sob mudança de iluminação**. O trabalho conformal industrial de 2025
  assume dados trocáveis e não trata luz nova.
- A avaliação conjunta de **SegF1 + TEST_priv,mix + latência e memória**, que ninguém no VAND 3.0
  reportou.

---

## 5. Protocolo experimental

- **Dados.**
  - Principal: MVTec AD 2 (TEST_priv e TEST_priv,mix no servidor oficial; o servidor limita o
    número de submissões).
  - Desenvolvimento: TEST_pub. **Não ajustar nada com as imagens de iluminação alterada do
    TEST_pub**, para não invalidar a alegação de robustez.
  - Generalização: MVTec-HD, VisA-HD e RealIAD-HD (do HiAD), ou o dataset do VAND 4.0.
  - **Não usar o Real-IAD original**: segundo o próprio MVTec AD 2, ele já está resolvido a 1/20 da
    resolução.
- **Métricas.**
  - Principal: **SegF1**, com limiar tirado só de imagens normais.
  - Secundárias: AU-PRO₀.₀₅ e F1 por imagem, comparado ao baseline trivial de rejeitar tudo.
  - Robustez: \|rel\| entre TEST_priv e TEST_priv,mix.
  - Seleção: **cobertura de componentes de defeito × fração de área**, estratificada por tamanho e
    contraste, como na Tabela 17 do HiFRA-AD.
  - Custo: latência (ms), pico de VRAM e FLOPs, sempre com a resolução de entrada informada.
- **Baselines.**
  - Densos: PatchCore, EfficientAD, Dinomaly/INP-Former e AnomalyDINO, em 256/448 e em tiling
    nativo.
  - Eficientes: Tiled Ensemble, HiAD e HiFRA-AD (reimplementado, já que o código é só sob pedido).
  - Referência de acurácia: os vencedores do VAND 3.0 (ISVL 53,8 / 51,4 de SegF1) e o SuperADD
    (57,4 / 54,4).
- **Rigor.** 3 a 5 sementes, intervalos de confiança e ablações de cada estágio.

---

## 6. Viabilidade no meu laptop (Dell G15 5530)

Configuração: i7-13650HX, 32 GB de RAM, **RTX 3050 Laptop com 6 GB de VRAM** e **49 GB livres** no
disco C:.

| Item | Situação | Ação |
|---|---|---|
| Disco | O MVTec AD 2 tem ~30,4 GB compactado; com a extração e os mapas de anomalia (TIFF) não cabe em 49 GB | **SSD externo de 1 TB** (custo baixo) ou baixar por categoria |
| VRAM 6 GB | Inferência com DINOv2 ViT-S/B em fp16 em crops de 448–518 px: **ok**. Treinar o Dinomaly como no HiFRA-AD (12,5 GB, batch 16): **não cabe** | Dar preferência a métodos **sem treino** (bancos de memória com DINOv2) e a E0/E1 leves; se precisar treinar, usar batch pequeno + gradient checkpointing |
| RAM 32 GB | Banco de memória de patches de 137 a 432 imagens nativas: grande | Coreset + FAISS em CPU; o E0 reduz o número de patches |
| Tempo de GPU | Tiling denso nativo como baseline: lento, mas só precisa rodar uma vez por categoria | Pedir horas de GPU ao laboratório só para os baselines pesados (HiAD com ViT-B) |
| **Vantagem** | A GPU de 6 GB **é o "hardware restrito"** da tese. Fica perto da Jetson Orin (8 GB) e responde à L4 sem comprar nada | Reportar tudo medido nela |

Ferramentas: o **anomalib** já tem um *datamodule* `MVTecAD2`, o que economiza semanas de infra.

---

## 7. Piloto de 6 a 8 semanas ("vale ou não vale")

Objetivo: testar **H1** antes de comprometer a tese.

1. Baixar o MVTec AD 2 para o SSD externo. Rodar AnomalyDINO ou PatchCore em 448 px e extrair o
   mapa global.
2. Implementar a seleção estilo HiFRA-AD (picos do mapa global, K = 4, ρ = 0,25) como referência.
3. Implementar E0 v0: energia de alta frequência por wavelet (PyWavelets), normalizada pela energia
   local de baixa frequência, com desvio medido contra estatísticas das imagens normais de treino.
4. No **TEST_pub**, onde há gabarito, medir a **cobertura dos componentes de defeito × área
   processada**, por tamanho e contraste e separando luz regular de luz alterada.
5. **Critério de parada:** se o E0 não cobrir claramente mais defeitos pequenos e fracos do que a
   referência, com a mesma área, a hipótese central cai. Nesse caso, ir para o plano B (seção 8).

O resultado é publicável como estudo de diagnóstico (workshop) mesmo se for negativo. Seria a
**primeira medição de cobertura da seleção esparsa no MVTec AD 2**, com o mesmo protocolo da Seção
4.6 do HiFRA-AD (cobertura por componente, recall@50 %, estratos de tamanho e de resposta inicial),
mais a separação por iluminação, que ele não fez.

---

## 8. Riscos e plano B

| Risco | Mitigação |
|---|---|
| O E0 em frequência confunde textura normal (Fabric, Sheet Metal) com defeito | Banco de estatísticas normais por posição ou por kNN; descritor aprendido raso como alternativa (primeiras camadas de uma CNN) |
| Corrida: alguém publica o mesmo | Alertas no Scholar para quem cita MVTec AD 2, HiAD e HiFRA-AD; publicar o piloto cedo (VAND @ CVPR 2027) |
| Can e itens a granel continuam ruins | Declarar como limitação (L7): não é problema de resolução |
| A garantia conformal sob mudança de luz é difícil | Entregar a calibração empírica com recalibração em tempo de teste e deixar a garantia formal como objetivo forte |
| Validação pequena (19 a 48 imagens por categoria): o α mínimo do conformal fica em ~1/(n+1), ou seja, 2–5 % | Calibrar por regiões ou com jackknife+/validação cruzada; declarar a granularidade da garantia |
| A recalibração não supervisionada supõe maioria normal, mas o teste do MVTec AD 2 tem 55–75 % de imagens defeituosas | Tratar como diferença entre benchmark e linha real; simular lotes com proporção realista a partir do TEST_pub |
| Reflexos especulares são alta frequência e não são cancelados pela normalização | Medir separadamente por tipo de luz no TEST_pub; usar orientação e forma dos coeficientes; o estágio profundo filtra |
| A garantia vale para o custo, não para o recall (não há defeitos na calibração) | Explicitar: o custo é garantido com normais; o recall é estimado com defeitos sintéticos e validado no TEST_pub |
| **Plano B (se H1 falhar)** | Tema 1 do `temas-doutorado.md`: detecção few-shot robusta à iluminação (MVTec AD 2 TEST_priv,mix + invariância estilo YOLA/FRBNet). Reaproveita todo o protocolo, os dados e a infra |

---

## 9. Cronograma (ajustar ao prazo regimental restante)

| Fase | Duração | Entrega |
|---|---|---|
| Piloto (H1) + revisão sistemática | 2 meses | Relatório de diagnóstico; decisão com o orientador |
| C1: rastreador + orçamento | 6–8 meses | Artigo 1 (workshop → conferência) |
| C2: invariância à iluminação | 5–6 meses | Artigo 2 (periódico) |
| Qualificação | conforme regimento | Texto com C1 e o plano de C2/C3 |
| C3: decisão calibrada + medição de hardware | 5–6 meses | Artigo 3 |
| Escrita e defesa | 4–6 meses | Tese |

---

## 10. Perguntas para levar ao orientador

1. Quanto tempo resta pelo regimento do PPGEE e quando deve ser a qualificação?
2. O laboratório tem GPU (≥ 24 GB) para os baselines pesados?
3. Formato da tese: coletânea de artigos ou monografia?
4. Há interesse em parceria com empresa do PIM para um dataset privado de alta resolução? Isso
   pediria NDA, e a licença do MVTec AD 2 é não comercial.
5. Qual ênfase lhe interessa mais: a parte teórica (garantia conformal) ou a de sistemas (orçamento
   e hardware)?
6. Algum coorientador com experiência em processamento de sinais ou wavelets?

---

## Referências principais

- Heckler-Kram et al., **The MVTec AD 2 Dataset**, *IJCV* 134(4), 2026. arXiv: https://arxiv.org/abs/2503.21622
- Chen, **HiFRA-AD**, *Symmetry* 18(11):1922, 2026. https://www.mdpi.com/2073-8994/18/11/1922
- Zhang, Xu, Zhou, **Towards High-Resolution Industrial Image Anomaly Detection (HiAD)**, arXiv 2508.12931 (v2, nov/2026). https://arxiv.org/html/2508.12931
- Rolih et al., **Divide and Conquer: Tiled Ensemble**, CVPRW (VAND) 2024. https://openaccess.thecvf.com/content/CVPR2024W/VAND/html/Rolih_Divide_and_Conquer_High-Resolution_Industrial_Anomaly_Detection_via_Memory_Efficient_CVPRW_2024_paper.html
- **VAND 3.0 Challenge report**, arXiv 2509.17615. https://arxiv.org/pdf/2509.17615
- **VAND 4.0 benchmark**, arXiv 2610.04392. https://arxiv.org/abs/2610.04392 · **SuperADD**, arXiv 2605.14808 · **SuperAD**, arXiv 2505.19750
- **Conformal Segmentation in Industrial Surface Defect Detection**, *Mathematics* 13(15):2430, 2025. https://arxiv.org/html/2504.17721v1
- Damm et al., **AnomalyDINO**, WACV 2025.
- **WE-PaDiM** (wavelets em features), arXiv 2508.16034.
- Li et al., **Target before shooting (CPR)**, *IEEE TIP* 33, 2024.
- **YOLA** (NeurIPS 2024) e **FRBNet** (arXiv 2510.23444): invariância à iluminação.
- Viola & Jones, **Rapid object detection using a boosted cascade of simple features**, CVPR 2001.
- Hosang et al., **What makes for effective detection proposals?**, IEEE TPAMI 2016.
- Mallat, **A theory for multiresolution signal decomposition: the wavelet representation**, IEEE TPAMI 1989.
- Kumar, **Computer-vision-based fabric defect detection: a survey**, IEEE TIE 2008 (Gabor/wavelets em inspeção clássica).
- Bates et al., **Testing for outliers with conformal p-values**, *Annals of Statistics* 2023; Angelopoulos & Bates, **A gentle introduction to conformal prediction**, arXiv 2107.07511.
- Kovesi, **Image features from phase congruency**, 1999 (alternativa invariante a contraste).
