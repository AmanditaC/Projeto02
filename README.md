INTRODUC¸ E CONTEXTO ˜

Doenças cardiovasculares sao a principal causa de morte no mundo, responsáveis por cerca de 18 milhões de 
obitos por ano segundo a OMS. O diagnóstico precoce é determinante para o sucesso do tratamento. Existe, ´
portanto, uma necessidade real de ferramentas capazes de estimar o risco de um paciente com base em dados
clínicos simples, coletados em consulta de rotina. E nesse contexto que o aprendizado de máquina pode 
contribuir. Um modelo de classificacão treinado com dados históricos de pacientes diagnosticados e capaz de ´
aprender quais combinacões de variáveis clínicas estao associadas a presença de doença cardíaca e aplicar esse
aprendizado a novos pacientes.

Neste projeto, você é convidado a construir um modelo utilizando regressão logística para prever a presença
de doença cardíaca com base em um conjunto de dados clínicos.

CONJUNTO DE DADOS

O projeto utiliza o dataset Heart Disease Cleveland (UCI Machine Learning Repository – disponível em https:
//archive.ics.uci.edu/dataset/45/heart+disease), com registros de 303 pacientes e 13 variáveis
clínicas. Os diagnosticos foram confirmados por cateterismo cardíaco, o que garante rotulos confíveis. As ´
variaveis incluem: 

• age — idade do paciente em anos;

• sex — sexo biologico (1 = masculino, 0 = feminino); 

• cp — tipo de dor no peito: angina típica (1), atípica (2), não anginosa (3) ou assintomático (4); 

• trestbps — pressao arterial em repouso em mmHg; 

• chol — colesterol serico total em mg/dl; 

• fbs — glicemia em jejum acima de 120 mg/dl (1 = sim, 0 = nao); 

• restecg — resultado do ECG em repouso: normal (0), alterac¸ao na onda ST-T (1) ou hipertrofia 
ventricular (2);

• thalach — frequencia cardíaca maxima atingida no teste de esforço; 

• exang — angina induzida por exercício (1 = sim, 0 = nao); 

• oldpeak — depressao do segmento ST durante o esforc¸o, indicador de isquemia; 

• slope — inclinac¸ao do segmento ST no pico do esforc¸o: ascendente (1), plano (2) ou descendente (3); 

• ca — número de artérias coronárias com obstrução visível na fluoroscopia (0 a 3);

• thal — cintilografia de talio: normal (3), defeito fixo / infarto prévio (6) ou defeito reversível / isquemia
ativa (7);

A saída e a variável target, que indica o diagnostico original de 0 a 4, binarizado para 0 (sem doença) e 1 
(com doença) antes do treinamento.

ATIVIDADES

Realize as seguintes tarefas utilizando o dataset fornecido:

1 No pre-processamento: 
  
  (a) Realize o tratamento de valores nulos (verificar especialmente as colunas ca e thal). Caso existam,
escolha o metodo de imputação através da mediana. 
 
  (b) Obtenha a binarizac¸ao da variável target, transformando os valores originais (0 a 4) em uma variável
binaria (0 = sem doença, 1 = com doença). 

(c) Realize a divisao treino/teste com proporção de 80/20, usando stratify=y para preservar o balanceamento entre as classes.

(d) Faça o escalonamento das features numéricas contínuas (age, trestbps, chol, thalach, oldpeak)
com StandardScaler.

2 Treinar um modelo de LogisticRegression do scikit-learn utilizando os dados de treino, com os
seguintes parâmetros: solver=’liblinear’, random state=42 e max iter=1000. Indique quantas
iterações foram necessárias para a convergência do modelo. 

3 Avaliar o modelo utilizando os dados de teste e calcular as seguintes metricas: 

(a) Acurácia.

(b) Precisão.

(c) Recall.

(d) F1-score.

(e) Curva ROC com valor de AUC.
