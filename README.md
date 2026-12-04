# Procedimento de avaliação da área de cobertura de radiodifusão FM (87,5–108 MHz)

Determinação dos contornos **protegido** e de **interferência** combinando predição, *drive-test* e medições estáticas.

> **Nota sobre as fontes.** As referências [R1](#R1)–[R23](#R23) (links ao final) são documentos do ITU-R, CEPT/ECC, EBU e Ofcom, além de artigos técnicos e material de fornecedores (R21–R23). A **sequência de etapas** e a **forma de combinar** os métodos são uma síntese de trabalho, não um procedimento único publicado por essas fontes. Nenhuma norma única cobre "contorno protegido + contorno de interferência para FM por medição".

---

## 1. Visão geral da sequência

```mermaid
flowchart TD
    A[0. Dados de projeto e critérios] --> B[1. Predição dos contornos]
    B --> C[2. Planejamento do drive-test]
    C --> D[3. Execução do drive-test]
    D --> E[4. Comparação medido x predito]
    E --> F[5. Seleção de pontos estáticos relevantes]
    F --> G[6. Medições estáticas com varredura de altura]
    G --> H[7. Investigação de divergências projeto x instalado]
    H -.-> H2[7A. Opcional: verificação do transmissor com drone]
    H2 -.-> I
    H --> I[8. Contornos finais e relatório]
```

A medição estática só ocorre **depois** do *drive-test* e da comparação com a predição. Assim os pontos estáticos são escolhidos onde a comparação medido/predito é significativa e onde há divergências a investigar.

---

## 2. Etapas

### Etapa 0 — Dados de projeto, critérios e equipamento

- Levantar os dados autorizados do transmissor: coordenadas, ERP, diagrama de irradiação horizontal e vertical, polarização, altura do centro de fase, número de baias, inclinação (*tilt*) e frequência.
- Definir os critérios de comparação:
  - campo mínimo utilizável e razões de proteção em RF (99% do tempo, desvio de ±75 kHz, interferência contínua e troposférica, mono e estéreo) conforme [R1](#R1);
  - razões de proteção medidas segundo [R2](#R2), se for necessário verificar valores com os receptores reais; atenção ao efeito de processamento de áudio e potência MPX excedida [R3](#R3);
  - limites práticos de cobertura FM, se aplicável, como referência adicional [R14](#R14), [R15](#R15).
- Verificar a calibração de antenas, cabos e analisadores. O erro do fator de antena deve ficar dentro de 1 dB e o conjunto deve ser recalibrado periodicamente [R8](#R8).
- Validar o rig móvel contra o conjunto estático de melhor qualidade, no espírito de [R9](#R9), que compara o sistema sob teste com um sistema de referência calibrado.

### Etapa 1 — Predição dos contornos

- Calcular o campo previsto com [R4](#R4) (P.1546) e, para comparação, [R5](#R5) (P.1812). Registrar o modelo e os parâmetros (percentuais de tempo e localização, altura de recepção, dados de terreno).
- Gerar:
  - **contorno protegido**: lugar geométrico em que o campo mediano previsto iguala o campo mínimo utilizável [R1](#R1);
  - **contorno de interferência**: lugar geométrico em que o campo do interferente iguala o campo desejado menos a razão de proteção [R1](#R1), para o afastamento de portadoras aplicável.

### Etapa 2 — Planejamento do *drive-test*

- Definir rotas que cruzem os contornos previstos (radiais e arcos), com extensão suficiente além deles.
- Usar polarização vertical, antena omnidirecional, GPS para posicionamento e faixa dinâmica do receptor de 60 dB, conforme [R6](#R6).
- Dimensionar o número de amostras e o intervalo de média pelo método de Lee descrito em [R7](#R7). Os resultados devem ser tratados estatisticamente, e não como valores pontuais [R6](#R6), [R7](#R7).
- Considerar o acoplamento da antena com o teto do veículo, pois a preferência normativa é por antenas a 10 m do solo [R8](#R8). Registrar a altura efetiva e aplicar correção de altura quando necessário.

### Etapa 3 — Execução do *drive-test*

- Registrar valores brutos com coordenadas. Processar por média em janelas conforme [R6](#R6) e [R7](#R7), preservando também os dados brutos.
- Aplicar o fator de antena e as perdas do percurso do sinal: `E (dBµV/m) = V₀ (dBµV) + k (dB/m) + a_c (dB)` [R6](#R6), [R7](#R7).
- Registrar também o espectro dos canais adjacentes e co-canal quando o interferente puder ser identificado.

### Etapa 4 — Comparação medido × predito

- Comparar, ao longo de cada rota, o campo medido com o previsto e produzir estatísticas de diferença (média, desvio, distribuição) por trecho.
- Classificar os trechos em:
  1. **concordância adequada**, onde sinal predito e medido têm nível e relação sinal/ruído que permitem comparação;
  2. **divergência sistemática**, por exemplo um desvio de nível em todas as rotas ou em uma direção;
  3. **trechos não comparáveis**, por exemplo sombra severa, nível próximo ao piso de ruído ou predição pouco confiável.

### Etapa 5 — Seleção de pontos estáticos

Escolher os pontos para a etapa seguinte com base na Etapa 4:

- pontos em trechos de **concordância adequada**, para ancorar a calibração;
- pontos em trechos de **divergência sistemática**, para investigar a causa;
- pontos próximos aos **contornos previstos**, onde o resultado afeta a decisão de cobertura;
- locais com acesso, vista desobstruída e entorno adequado (ver [R10](#R10), [R8](#R8)).

### Etapa 6 — Medições estáticas

- Usar a antena de melhor qualidade em mastro telescópico, variando a altura de 3 m a 10 m e registrando o máximo e a variação com a altura [R10](#R10). O comportamento com a altura reflete a interferência entre onda direta e refletida no solo [R11](#R11).
- Fazer várias medições vizinhas (agrupamento) e combinar o resultado [R8](#R8), [R10](#R10).
- Usar os resultados para:
  - verificar o viés do rig móvel (Etapa 0 e [R9](#R9));
  - refinar a comparação com a predição na altura de referência.

### Etapa 7 — Investigação de divergências entre projeto e instalação

- Se as divergências persistirem após a validação do equipamento, investigar o que foi efetivamente instalado: ERP, diagrama, *tilt*, polarização, altura, número de baias e orientação.
- Para estimar a ERP a partir do campo medido, usar **varredura de altura** e/ou **varredura em rota** conforme [R11](#R11) (edição vigente). A recomendação anterior específica para FM, [R12](#R12), foi retirada e incorporada à [R11](#R11), mas mantém o fluxo de decisão por tipo de antena, número de baias e disponibilidade do diagrama, útil para julgar se o método se aplica à instalação.
- **Limitações em FM**:
  - frequências baixas e alta diretividade vertical das antenas FM impõem restrições à determinação da ERP por campo [R12](#R12);
  - a altura de 10 m pode não captar máximo e mínimo da distribuição de campo em VHF [R12](#R12);
  - em medições lituanas, o método funcionou bem dentro do feixe principal da antena transmissora [R13](#R13).
  
  Registrar essas limitações no cálculo da incerteza.
- Atualizar o modelo de predição com os parâmetros instalados e repetir a comparação da Etapa 4.

### Etapa 7A (opcional) — Verificação das características do transmissor com drone

Aplicável quando, após a Etapa 7, persistirem dúvidas sobre o diagrama, o *tilt* ou a ERP efetivamente instalados, ou quando a varredura de altura em solo não for aplicável (por exemplo, antena com muitas baias ou medições fora do feixe principal, ver limitações da Etapa 7). Baseia-se em plataforma aérea não tripulada com receptor a bordo.

**Preparação**

- Verificar a autorização de voo e a operação em linha de visada visual, conforme as regras nacionais de aviação civil e de operação de drones. O relatório [R19](#R19) assume operação em linha de visada visual e dentro do país da autoridade operadora. Ver Seção 4.
- Montar o sistema: drone com posicionamento de precisão (preferencialmente RTK), analisador de espectro portátil, antena receptora calibrada para a faixa FM e computador de controle [R21](#R21).
- Medir e verificar o **diagrama da antena receptora montada no drone**, pois pernas de pouso, hélices e suportes alteram o diagrama [R19](#R19). Verificar o piso de ruído com o drone ligado, já que motores, fontes e links de controle podem elevar o ruído [R19](#R19).
- Registrar a velocidade do vento a cada voo ou medição [R19](#R19).
- Definir a distância de voo a partir da região de campo distante da antena transmissora. Para a forma relativa do diagrama, voos de azimute podem ser mais próximos; para ERP absoluta, voar o mais perto possível da distância de campo distante [R21](#R21). A distância suficiente para antenas FM de diferentes tamanhos é discutida em [R22](#R22).

**Voos de medição** (procedimento de [R20](#R20), conforme resumido em [R21](#R21))

1. **Voos de elevação**, em azimutes selecionados, para obter o diagrama vertical e o *tilt* do feixe principal.
2. **Voos de azimute**, em altura/ângulo de elevação escolhido, para obter o diagrama horizontal.
3. Se disponível, usar portadora não modulada ou outro método de amostragem que reduza a incerteza da potência de canal [R21](#R21).

**Análise**

- Comparar o diagrama medido e a ERP máxima com o diagrama teórico de projeto (ver Etapa 0). Divergências podem indicar defeito de instalação ou de fabricação, ou efeito de estruturas na abertura da antena [R21](#R21).
- Quando houver estruturas na abertura (torre, outras antenas, linhas de transmissão), comparar também com simulação eletromagnética que inclua essas estruturas [R21](#R21).
- Calcular a incerteza combinada, incluindo posição do drone, espalhamento, nível do analisador, perda do cabo de recepção, alinhamento e variação de ganho da antena. O exemplo de [R21](#R21) chega a ±1,8 dB (95%) para padrões FM; esse valor não é transferível sem avaliação do seu sistema. Seguir o guia ISO GUM, como em [R21](#R21).
- Se o sistema aéreo for novo para a FM, validar contra um transmissor de diagrama conhecido ou contra as medições estáticas da Etapa 6. A comparação publicada entre drone e mastro foi feita em DTV a 9 m de altura, com diferenças de 1 a 2 dB [R19](#R19); não há comparação equivalente em FM nas fontes consultadas.

**Saída para o procedimento**

- Se confirmadas diferenças entre projeto e instalação, usar o diagrama e a ERP medidos para atualizar a predição (Etapa 1) e repetir a comparação da Etapa 4, antes de gerar os contornos finais da Etapa 8.
- Registrar no relatório que a verificação aérea é complementar. Ela não substitui o *drive-test*, que representa a recepção na altura de referência.

### Etapa 8 — Contornos finais e relatório

- Redesenhar o contorno protegido com a predição ajustada e o ancoramento medido.
- Redesenhar o contorno de interferência usando o campo do interferente (medido quando isolável, previsto nos demais casos) e a razão de proteção de [R1](#R1).
- Reportar incertezas, parâmetros do equipamento, calibrações, o modelo de predição, as divergências encontradas e as limitações.

---

## 3. Metodologia transferível (não específica de FM)

Úteis como modelo de estrutura e tratamento estatístico, mas com parâmetros de TV digital ou DAB:

- [R16](#R16) ITU-R SM.1875-4 e ITU-R BT.2143-2: cobertura de DVB-T, medição fixa e móvel, uso de analisador de espectro.
- [R17](#R17) ITU-R BS.2502 e EBU TR 051: medição de cobertura DAB e casos de uso (verificação do planejamento, da implantação e da estabilidade).

---

## 4. Lacunas conhecidas

- Não foi localizada nota de aplicação de fabricante específica para cobertura FM com analisadores portáteis. Consultar os manuais do equipamento para detector, RBW e correção por fator de antena.
- Normas IEEE/IEC sobre medição de campo e calibração de antenas (por exemplo IEEE Std 291 e CISPR 16-1-4) **não foram verificadas** nesta pesquisa. Confirmar edições vigentes antes de citá-las.
- As regras de operação de drones (autorização, voo próximo a torres, linha de visada) **não foram pesquisadas** e dependem da autoridade de aviação civil aplicável. As menções a restrições de espaço aéreo no artigo [R21](#R21) referem-se aos EUA.
- Não foi localizada Recomendação ITU-R, norma CEPT/ECC ou documento EBU específico para medição de FM por drone. As referências R19 e R20 são Relatórios do ITU-R; R21 a R23 são artigos técnicos. R21 é de autoria de fabricante de antenas e de empresa prestadora de serviço, e R23 é material de fornecedor.
- O Relatório SM.2056-1 [R20](#R20) pode ter reorganizado os anexos por serviço em relação à edição de 2005, que trazia anexo para FM em VHF. Conferir o texto da edição vigente.
- O Handbook on Spectrum Monitoring tem edição 2026. Os capítulos citados em documentos antigos referem-se à edição 2011 e devem ser conferidos [R18](#R18).

---

## 5. Referências

Mantida a edição mais atual de cada documento. Documentos anteriores permanecem apenas quando trazem conteúdo útil ao tema (indicado na coluna de uso).

| Ref. | Documento | Uso neste procedimento |
|---|---|---|
| <a id="R1"></a>R1 | [ITU-R BS.412-9 — Planning standards for terrestrial FM sound broadcasting at VHF](https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.412-9-199812-I!!PDF-E.pdf) | Campo mínimo utilizável, razões de proteção |
| <a id="R2"></a>R2 | [ITU-R BS series (inclui BS.641 e BS.704)](https://www.itu.int/rec/R-REC-BS/en) | Determinação de razões de proteção; receptor de referência |
| <a id="R3"></a>R3 | [ITU-R BS.2213-2 — Impacto do processamento de áudio nas emissões FM](https://www.itu.int/dms_pub/itu-r/opb/rep/R-REP-BS.2213-2-2015-PDF-E.pdf) | Efeito da potência MPX nas razões de proteção |
| <a id="R4"></a>R4 | [ITU-R P.1546](https://www.itu.int/rec/R-REC-P.1546/en) | Predição ponto-área 30 MHz–3 GHz |
| <a id="R5"></a>R5 | [ITU-R P.1812](https://www.itu.int/rec/R-REC-P.1812/en) | Predição ponto-a-área com dados de terreno |
| <a id="R6"></a>R6 | [ITU-R SM.1708-1 — Medições de campo ao longo de rota com coordenadas](https://www.itu.int/dms_pubrec/itu-r/rec/sm/R-REC-SM.1708-1-201109-I!!PDF-E.pdf) | Drive-test |
| <a id="R7"></a>R7 | [ERC Report 77 — Field strength measurements along a route](https://docdb.cept.org/download/2159) | Número de amostras e média (Lee); anterior à SM.1708, mantido por esse detalhamento |
| <a id="R8"></a>R8 | [ITU-R SM.378-7 — Field-strength measurements at monitoring stations](https://www.itu.int/rec/R-REC-SM.378-7-200702-I/en) | Antenas, fator de antena, calibração |
| <a id="R9"></a>R9 | [ITU-R SM.2138-0 — Teste de exatidão de medição de campo VHF/UHF](https://www.itu.int/dms_pubrec/itu-r/rec/sm/R-REC-SM.2138-0-202102-I!!MSW-E.docx) | Validação do rig móvel |
| <a id="R10"></a>R10 | [CEPT/ERC/REC 74-02 — Field strength at fixed points, 29,7–960 MHz](https://docdb.cept.org/download/2467) | Medição estática com variação de altura |
| <a id="R11"></a>R11 | [ECC/REC (12)03 (edição de 2019, 30–6000 MHz) — Radiated power through field strength measurements](https://docdb.cept.org/download/1792) | Reflexão no solo, varredura de altura e de rota, ERP |
| <a id="R12"></a>R12 | [ECC/REC (16)04 — FM 87,5–108 MHz (retirada em 2019, incorporada à R11)](https://docdb.cept.org/download/1763) | Fluxo de decisão e restrições específicas de FM |
| <a id="R13"></a>R13 | [CEPT FM22(15)09/FM22 — Resultados de ERP em estações FM na Lituânia](https://www.rrt.lt/wp-content/uploads/2019/01/FM221555_ERP-measurements-of-BC-stations-in-Lithuania.docx) | Validação do método dentro do feixe principal |
| <a id="R14"></a>R14 | [Ofcom/Ægis (2010) — Prediction of the "useable" coverage of FM radio services](https://www.ofcom.org.uk/__data/assets/pdf_file/0013/54310/annex-f.pdf) | Limites práticos de cobertura FM |
| <a id="R15"></a>R15 | [EBU Tech 3236 — VHF/FM Planning and Procedures](https://tech-qual.ebu.ch/publications/tech3236) | Campo e cobertura FM, planejamento (documento legado) |
| <a id="R16"></a>R16 | [ITU-R SM.1875-4 (DVB-T)](https://www.itu.int/dms_pubrec/itu-r/rec/sm/R-REC-SM.1875-4-202209-I!!PDF-E.pdf); [ITU-R BT.2143-2](https://itu.int/dms_pub/itu-r/opb/rep/R-REP-BT.2143-2-2010-PDF-E.pdf) | Metodologia transferível |
| <a id="R17"></a>R17 | [ITU-R BS.2502 (DAB)](https://itu.int/dms_pub/itu-r/opb/rep/R-REP-BS.2502-2022-PDF-E.pdf); [EBU TR 051](https://www.worlddab.org/news/blogs/56/ebu-publishes-technical-report-tr-051-on-measuring-techniques-for-dab-coverage-performance) | Estrutura de planos de medição |
| <a id="R18"></a>R18 | [ITU Handbook on Spectrum Monitoring, edição 2026 (índice)](https://www.itu.int/dms_pub/itu-r/opb/hdb/R-HDB-23-2026-TOC-HTM-E.htm) | Medição de campo (cap. 4.4 na edição 2011) |
| <a id="R19"></a>R19 | [ITU-R Report SM.2486-1 (2024) — Use of commercial drones for ITU-R spectrum monitoring tasks](https://www.itu.int/dms_pub/itu-r/opb/rep/R-REP-SM.2486-1-2024-PDF-E.pdf) | Requisitos, incertezas e limitações de drones; comparação drone × mastro em DTV |
| <a id="R20"></a>R20 | [ITU-R Report SM.2056-1 (2014) — Airborne verification of antenna patterns of broadcasting stations](https://www.itu.int/dms_pub/itu-r/opb/rep/R-REP-SM.2056-1-2014-PDF-E.pdf) | Procedimento de voos de elevação e azimute; independente da plataforma |
| <a id="R21"></a>R21 | [Schadler e Schreiber (NAB BEIT 2024) — Drone Measurements Validate the Accuracy of Simulation for FM Pattern Verification](https://www.dielectric.com/wp-content/uploads/2024/05/2024-NAB-paper_Drone-Measurements-for-FM-Pattern-Verification-1.pdf) | Aplicação a FM: equipamento, voos, distância, incerteza ±1,8 dB, comparação com simulação |
| <a id="R22"></a>R22 | [Štibraný et al. — Investigating the sufficient measurement distance for a UAV-performed VHF/UHF radiation pattern measurements (Acta IMEKO)](https://acta.imeko.org/index.php/acta-imeko/article/download/2066/3101) | Distância de medição para sistemas FM de diferentes tamanhos (texto completo não verificado) |
| <a id="R23"></a>R23 | [Schreiber (2016) — Antenna testing from the air](https://www.criticalcomms.com.au/content/industry/article/antenna-testing-from-the-air-860797661); [sessão IEEE BTS PULSE (2021)](https://resourcecenter.bts.ieee.org/conferences/pulse/btsconpul20210011) | Material de fornecedor/sociedade técnica sobre verificação de diagrama e ERP por UAV |
