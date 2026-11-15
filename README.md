# POD_RMSP

## Título: Análise longitudinal dos padrões de viagem fora de pico na RMSP (2007-2023)

### Objetivo geral: Investigar a evolução temporal dos padrões de deslocamento na Região
Metropolitana de São Paulo, com ênfase na utilização do transporte público em horários de
entre-pico.

#### Objetivos específicos
i) Verificar a divisão modal em viagens discricionárias e fora do
horário de pico, segregando por gênero e faixa de renda, identificando tendências de
dependência ou migração modal;
(ii) Verificar como a tendência observada (2007 a 2017)
foi alterada pela influência da pandemia (2023).

### Justificativa
O planejamento tradicional de transportes tende a sobrevalorizar os
deslocamentos casa-trabalho no horário de pico, obscurecendo a necessidade de atender
a demanda difusa fora do pico. Este estudo auxilia no redesenho da oferta de transporte e
na visibilidade da demanda reprimida de grupos vulneráveis.

### Questões de Pesquisa

Q1: Qual é a divisão modal das viagens fora do horário de pico na RMSP em cada edição da
Pesquisa de Origem Destino (OD) - 2007, 2017 e 2023 - e como ela difere da divisão modal
no pico, quando segmentada por gênero e faixa de renda?
Justificativa: A literatura documenta amplamente que mulheres tendem a percorrer
distâncias menores, encadear viagens, realizar mais deslocamentos não relacionados ao
trabalho, viajar em horários fora do pico e escolher modos mais flexíveis. A proposta precisa
quantificar essa diferenciação no contexto específico da RMSP, ao longo do tempo.

Q2: Como a divisão modal em viagens discricionárias (compras, saúde, lazer, assuntos
pessoais) evoluiu entre 2007 e 2017, e quais diferenças podem ser observadas entre os
grupos de gênero e faixa de renda quanto à dependência ou migração modal?
Justificativa: Estudos com dados da Pesquisa OD de São Paulo mostram distintos padrões
de mobilidade entre mulheres e homens, explicados em grande parte pela divisão sexual do
trabalho. Essa distinção é observada não só entre os gêneros, mas também entre faixas de
renda.

Q3: A pandemia de COVID-19 provocou uma ruptura na tendência observada entre 2007 e
2017 na divisão modal das viagens fora do horário de pico, e essa mudança ocorreu de forma
distinta entre os grupos de gênero e faixa de renda?
Justificativa: Os deslocamentos diários na Região Metropolitana diminuíram de 42 milhões
em 2017 para 36 milhões em 2023, e as viagens diárias em transporte público coletivo
caíram mais de 3 milhões no mesmo período.

Q4: As viagens discricionárias foram proporcionalmente mais reduzidas entre 2017 e 2023
do que as viagens obrigatórias, e essa redução foi mais intensa entre mulheres de baixa
renda?

Q5: Em comparação às Pesquisas OD anteriores à pandemia de COVID-19, o teletrabalho
em 2023 aumentou a participação relativa das viagens fora do horário de pico na RMSP,
especialmente entre trabalhadores de renda média e alta?
Justificativa: A OD 2023 inclui variáveis específicas sobre adoção de teletrabalho e modos
abandonados durante a pandemia, permitindo testar se a curva de demanda ao longo do dia
se achatou de forma estrutural.

### Hipóteses

H1: Na RMSP, a participação do transporte coletivo nas viagens fora de pico é
significativamente menor do que no pico em todas as edições da Pesquisa OD (2007, 2017,
2023). Espera-se maior dependência do transporte coletivo entre os grupos de menor renda
e diferenças nos padrões de deslocamento entre homens e mulheres.

H2: Entre 2007 e 2017, a participação do transporte individual motorizado nas viagens
discricionárias fora do pico cresceu, principalmente entre faixas de maior renda. Mulheres
de alta renda apresentam participação do transporte individual superior à de mulheres de
baixa renda, que permanecem mais dependentes do transporte coletivo e ativo.

H3: A OD 2023 revela uma ruptura da tendência 2007→2017, com migração modal do
transporte coletivo para o individual motorizado e para modos ativos. Essa migração é
desigual entre gêneros e faixas de renda: pessoas de renda mais alta apresentam maior
probabilidade de migrar para modos privados, e mulheres são proporcionalmente mais
propensas a abandonar o transporte público do que homens da mesma faixa de renda.

H4: As viagens discricionárias (compras, saúde, lazer) na RMSP foram proporcionalmente
mais suprimidas entre 2017 e 2023 do que as viagens obrigatórias (trabalho, educação), e
essa supressão foi mais intensa entre mulheres de baixa renda.

H5: O aumento do teletrabalho pós-pandemia (2023) redistribuiu a demanda temporal de
viagens na RMSP, reduzindo a concentração no pico da manhã e aumentando a participação
relativa de viagens fora do pico. Esse efeito é observável sobretudo entre trabalhadores derenda média e alta com ocupações compatíveis com trabalho remoto em comparação com
2017.

### Datasets
#### Pesquisa Origem e Destino 2007 (Metrô-SP)
Disponível no Portal da Transparência do Metrô
(transparencia.metrosp.com.br/dataset/pesquisa-origem-e-destino). A pesquisa mapeia as
formas e motivos das viagens das pessoas na Região Metropolitana de São Paulo. A edição
de 2007 possui zoneamento em 460 zonas OD nos 39 municípios da RMSP.
#### Pesquisa Origem e Destino 2017 (Metrô-SP)
Também disponível no Portal da Transparência. A pesquisa OD leva ao entendimento dos
fluxos diários daqueles que estudam, trabalham e vivem na Região Metropolitana de São
Paulo. O relatório oficial já apresenta dados comparativos 2007–2017, incluindo divisão
modal por faixa de renda familiar, tempos médios das viagens por modo e renda familiar
mensal, e índices de mobilidade por modo e gênero. Contém 517 zonas.
#### Pesquisa Origem e Destino 2023 (Metrô-SP)
A pesquisa foi antecipada em 4 anos para entender a mudança de comportamento na
mobilidade urbana após a pandemia. Disponível em transparencia.metrosp.com.br. Inclui
seções específicas sobre os efeitos da pandemia na mobilidade urbana, modos que
deixaram de ser usados na pandemia, e hábitos de trabalho e estudo pós-pandemia.
#### OpenStreetMap (OSM)
Base geográfica colaborativa e aberta, disponível em openstreetmap.org, contendo a
representação da rede viária e atributos associados às vias. Os dados permitem estruturar
uma rede de transportes e calcular distâncias pela malha viária, caminhos mínimos e
tempos estimados de deslocamento, considerando características como tipo de via,
sentidos de circulação, limites de velocidade quando disponíveis e restrições de acesso.

Para este trabalho, a base poderá ser utilizada de forma complementar às Pesquisas
Origem-Destino de 2007, 2017 e 2023, possibilitando estimar distâncias e métricas de
acessibilidade entre origens e destinos, além de apoiar a caracterização da infraestrutura
viária disponível. Ferramentas de roteamento baseadas no OSM, como OSRM e
openrouteservice, permitem calcular rotas, matrizes de distância e tempo de viagem.
Informações de trânsito real ou histórico, entretanto, não são nativas do OpenStreetMap e,
caso necessárias, deverão ser obtidas por meio de bases complementares de tráfego.

### Considerações
* Necessário harmonizar os zoneamentos entre as edições, pois a comparabilidade exige
que as zonas se mantenham as mesmas, e houve ajustes entre edições.
* As viagens "fora de pico" devem ser operacionalizadas a partir da variável de horário de
partida, definindo o entre-pico como o intervalo entre os picos da manhã (tipicamente
6h–9h) e da tarde (17h–20h).• As viagens "discricionárias" são identificadas pelo motivo da viagem (compras, saúde,
lazer, assuntos pessoais), excluindo trabalho e educação.
* Os fatores de expansão amostral de cada edição devem ser aplicados para obter
estimativas populacionais comparáveis.

### Experimentos Semelhantes

Ng e Acker (2018) analisam diferenças no comportamento de viagem entre homens e
mulheres em oito cidades, considerando escolha modal, motivo, distância e horário dos
deslocamentos. Os autores identificam o gênero como um fator relevante na escolha do
modo de transporte, além de evidenciarem que mulheres tendem a realizar viagens mais
curtas, maior proporção de viagens não relacionadas ao trabalho e mais deslocamentos fora
dos horários de pico. O estudo reforça, portanto, a necessidade de superar um
planejamento de transportes predominantemente orientado aos deslocamentos
pendulares e aos períodos de pico. Para a proposta deste trabalho, constitui uma referência
direta para investigar se essas diferenças de gênero também são observadas na RMSP e,
principalmente, como se modificaram ao longo do tempo. Uma lacuna importante é
justamente seu caráter transversal e a ausência de uma análise das transformações
temporais desses padrões.

Lachapelle e Boisjoly (2023) abordam a mobilidade sob a perspectiva da renda e da equidade
no transporte público, utilizando a Pesquisa Origem-Destino de Montreal. Os resultados
mostram que usuários de menor renda utilizam proporcionalmente mais o transporte
coletivo e realizam menos viagens nos horários de pico. Além disso, os autores constatam
que redes estruturadas principalmente para atender viagens de trabalho e períodos de pico
podem gerar desvantagens para grupos que realizam mais viagens por outros motivos ou
horários, destacando explicitamente populações de baixa renda e mulheres. O artigo
aproxima-se fortemente da proposta ao relacionar renda, horário da viagem e escolha
modal, oferecendo respaldo para investigar se a oferta tradicionalmente concentrada no
pico atende adequadamente às características da demanda fora dele. Entretanto, analisa
apenas um período, o que abre espaço para investigar a evolução dessas desigualdades ao
longo do tempo.

Araujo et al. (2025) avançam nessa discussão ao analisar conjuntamente gênero e renda em
Curitiba, demonstrando a importância da interseccionalidade na mobilidade urbana. Os
resultados indicam que a desigualdade de acessibilidade entre homens e mulheres
aumenta à medida que a renda diminui, sendo as mulheres de menor renda particularmente
dependentes do transporte público e da caminhada. O estudo também demonstra que a
escolha ou restrição do modo de transporte possui papel expressivo nessas diferenças. Para
a proposta deste trabalho, o artigo sustenta especialmente a análise combinada entre
gênero, renda e divisão modal. Como lacunas, os próprios autores apontam a necessidade
de investigar outras cidades, considerar de forma mais detalhada a frequência e
disponibilidade do transporte público e incorporar trajetórias mais complexas, aspectos
particularmente relevantes para viagens não relacionadas ao trabalho.

Em conjunto, os três estudos fundamentam diretamente a proposta, mas sob perspectivas
complementares: Ng e Acker destacam gênero, motivo e horário das viagens; Lachapelle e
Boisjoly aprofundam renda, transporte coletivo e desigualdades associadas aos períodos
fora de pico; e Araujo et al. demonstram a importância da interação entre gênero e renda na
escolha modal e na acessibilidade. A principal contribuição potencial do trabalho proposto
é integrar essas dimensões em uma análise longitudinal da RMSP, utilizando as Pesquisas
OD de 2007, 2017 e 2023, permitindo investigar não apenas se gênero e renda estão
associados a diferentes padrões de mobilidade fora do pico, mas como essas relações
evoluíram ao longo do tempo e se foram alteradas no período pós-pandemia e pela maior
presença do teletrabalho. Assim, a proposta pode contribuir para preencher uma lacuna
comum aos três estudos: a compreensão da dinâmica temporal das desigualdades de
mobilidade, especialmente nas viagens fora do pico e não associadas ao deslocamento
tradicional casa-trabalho.

### Referências Bibliográficas
* Lachapelle, U., & Boisjoly, G. (2023). Breaking down public transit travel time for more
accurate transport equity policies: A trip component approach. Transportation Research
Part A: Policy and Practice. https://doi.org/10.1016/j.tra.2023.103756
* Ng, W.-S. and Acker, A. (2018). Understanding Urban Travel Behaviour by Gender for
Efficient and Equitable Transport Policies. doi: 10.1787/eaf64f94-en.
* De Araujo, A. S., Massucheto, J., Bugs, G., Saraiva, M. and Duarte, F. (2025). Unveiling
inequalities: The intersection of gender and income in accessibility in Curitiba, Brazil.
Journal of Transport Geography. doi: 10.1016/j.jtrangeo.2025.104136.
* COMPANHIA DO METROPOLITANO DE SÃO PAULO. Pesquisa Origem e Destino 2017: Relatório
Síntese. São Paulo: Metrô, 2019.
* COMPANHIA DO METROPOLITANO DE SÃO PAULO. Pesquisa Origem e Destino 2023: Relatório
Síntese. São Paulo: Metrô, 2025.
