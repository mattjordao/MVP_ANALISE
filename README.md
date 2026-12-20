**Projeto Desenvolvido por**: Mattheus Jordão Monteiro  
**Matrícula**: 4052025000505  
**Contato**: mattjordao@hotmail.com  
**Data**: 20/12/2026


# Análise de Dados e Boas Práticas na classificação de Parkinson através da Voz

## 📋 Descrição do Projeto
Este projeto apresenta a análise exploratória e a preparação para classificação supervisionada da doença de Parkinson a partir de medidas biomédicas de voz. O trabalho investiga se características extraídas de gravações vocais permitem distinguir indivíduos saudáveis de pacientes com Parkinson, documentando o pipeline de pré-processamento e as decisões metodológicas que fundamentam uma futura modelagem preditiva.

## 🎯 Objetivo
Investigar a viabilidade de classificação binária da doença de Parkinson com base em 22 atributos biomédicos de voz, por meio de análise exploratória, formulação de hipóteses (H1 e H2) e preparação completa do pipeline (limpeza, decisões de pré-processamento, divisão treino/teste com prevenção de vazamento) para avaliação preditiva futura.

## 📊 Dataset
Fonte: UCI Machine Learning Repository — Oxford Parkinson's Disease Detection (DOI: 10.24432/C59C74)

Características Gerais:

Registros: 195 gravações de voz de 31 indivíduos

Atributos: 22 medidas biomédicas + variável alvo (
status
)

Classes:

0: Saudável (48 registros — 24,6%)

1: Parkinson (147 registros — 75,4%)

Característica Principal: Dados tabulares com medidas de voz como jitter, shimmer, HNR, RPDE, DFA, PPE e frequências fundamentais.

Licença: CC BY 4.0 — uso livre com atribuição.

## ⚙️ Metodologia
# 1. Análise Exploratória
Inspeção inicial: Dimensões (195 × 24), tipos de dados, primeiras linhas

Verificações: Ausências (0), duplicidades (0), inconsistências

Estatísticas descritivas: Mínimo, máximo, mediana, moda, média, desvio-padrão e ausências para variáveis numéricas

Distribuição de classes: 75,4% Parkinson vs. 24,6% Saudável

Visualizações: Histogramas por classe, boxplots comparativos, matriz de correlação

Interpretações: Cada figura acompanhada de análise com evidência específica

# 2. Hipóteses Investigadas
H1: As medidas de voz apresentam diferenças detectáveis entre os grupos saudável e com Parkinson

H2: Um modelo de classificação binária pode superar a linha de base trivial (acurácia > 75%) na detecção da DP

# 3. Decisões de Pré-processamento
Código	Decisão	Justificativa
D1	Manter outliers	Plausibilidade fisiológica; remoção reduziria a amostra sem ganho claro
D2	Aplicar StandardScaler	Variáveis com escalas muito distintas (Hz vs. proporções adimensionais)
D3	Divisão treino/teste estratificada (80/20) antes de qualquer transformação	Prevenção de vazamento de dados
4. Preparação para Modelagem
Divisão treino/teste: 80% treino (156 registros) · 20% teste (39 registros), estratificada

Semente aleatória fixada: random_state=42 para reprodutibilidade

Dependências: pandas, numpy, matplotlib, seaborn, scikit-learn (todas pré-instaladas no Google Colab)

## 📈 Resultados da Análise Exploratória
Distribuição das Variáveis por Classe
Variável	Grupo Saudável	Grupo Parkinson	Tendência Observada
MDVP:Fo(Hz)	Mediana mais alta	Mediana mais baixa	↓ no Parkinson
HNR	Mediana mais alta	Mediana mais baixa	↓ no Parkinson
spread1	Mediana mais baixa	Mediana mais alta	↑ no Parkinson
PPE	Mediana mais baixa	Mediana mais alta	↑ no Parkinson
Padrões Identificados
Diferenças visíveis entre grupos: variáveis como MDVP:Fo(Hz), HNR, spread1 e PPE mostram deslocamentos claros entre as classes

Sobreposição considerável: nenhuma variável isolada é perfeitamente discriminatória

Redundância informacional: forte correlação entre medidas de jitter e entre medidas de shimmer

Outliers: menos de 5% de outliers univariados na maioria das variáveis; mantidos por plausibilidade fisiológica

## 💡 Principais Insights
### ✅ Pontos Fortes
Indícios consistentes para H1: diferenças visuais claras entre grupos em múltiplas variáveis

Pipeline reprodutível: semente fixada, dependências listadas, execução testada no Colab

Prevenção de vazamento: divisão treino/teste antes de qualquer transformação

Documentação transparente: decisões D1–D3 justificadas com comparação de alternativas

### ⚠️ Limitações
Dataset pequeno (195 amostras de 31 indivíduos)

Desbalanceamento de classes (75,4% Parkinson vs. 24,6% Saudável)

Origem única (um estudo, possível viés de população e equipamento)

Análise sem testes estatísticos formais (sem teste t ou Mann-Whitney)

Modelagem preditiva não executada neste MVP — foco em análise e preparação

## 🎯 Aplicações Práticas (Potenciais)
Triagem inicial para suspeita de Parkinson (após validação do modelo)

Ferramenta auxiliar para profissionais de saúde em contextos de telemedicina

Monitoramento longitudinal de pacientes com base em gravações de voz

## 🔮 Próximos Passos
Treinar e validar modelos de classificação (Regressão Logística, Random Forest, SVM) com validação cruzada estratificada

Avaliar no conjunto de teste com métricas adequadas ao desbalanceamento (AUC-ROC, F1-score, recall, matriz de confusão)

Selecionar features para mitigar a redundância entre medidas de jitter e shimmer

Interpretar a importância das variáveis para identificar quais características de voz mais contribuem

Aplicar testes estatísticos (ex.: Mann-Whitney) para consolidar H1

Coleta de mais dados para melhorar generalização e validar em dataset independente

## 👥 Contribuição
Contribuições são bem-vindas! Sinta-se à vontade para:

Reportar issues

Sugerir melhorias

Adicionar novos modelos

Expandir a análise

## 📄 Licença
Este projeto está sob a licença MIT. Veja o arquivo LICENSE para detalhes.

Os dados utilizados pertencem ao UCI Machine Learning Repository e estão licenciados sob CC BY 4.0.

## 📚 Referências
Little, M. (2007). Parkinsons [Dataset]. UCI Machine Learning Repository. DOI: 10.24432/C59C74

Little, M. A., McSharry, P. E., Hunter, E. J., & Ramig, L. O. (2008). Suitability of dysphonia measurements for telemonitoring of Parkinson's disease. IEEE Transactions on Biomedical Engineering.

Little, M. A., McSharry, P. E., Roberts, S. J., Costello, D. A. E., & Moroz, I. M. (2007). Exploiting nonlinear recurrence and fractal scaling properties for voice disorder detection. BioMedical Engineering OnLine, 6:23.
