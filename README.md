# Controle de Placa Térmica - Identificação de Sistemas

## 📋 Descrição do Projeto

Projeto de identificação e controle de sistemas para uma placa térmica com duas malhas de realimentação. O trabalho abrange a análise experimental de dados coletados, identificação de parâmetros de um modelo FOPTD (First-Order Plus Time Delay) e simulação do sistema no Simulink.

**Autor:** Edilberto Elias Xavier Junior  
**Matrícula:** 120210134  
**Turma:** 02

---

## 🎯 Objetivos

1. Extrair e analisar dados experimentais coletados do sistema de placa térmica
2. Identificar a função de transferência de cada malha (11, 12, 21, 22) usando metodologia FOPTD
3. Validar os modelos identificados comparando respostas simuladas com dados reais
4. Implementar controle da placa térmica no Simulink

---

## 📁 Estrutura do Projeto

```
Controle_de_Placa_Termica/
├── Projeto_01_Identificacao_de_Sistemas.m    # Script principal de identificação
├── parametrosFOPTD.m                          # Função para calcular parâmetros FOPTD
├── Projeto_Final_Simulink.slx                 # Modelo Simulink do controle
├── dados_20250313T091841.mat                  # Dados experimentais 1
├── dados_20250403T092605.mat                  # Dados experimentais 2
├── pdf/
│   └── Projeto_Final.pdf                      # Relatório do projeto
└── README.md                                  # Este arquivo
```

---

## 🔧 Funcionalidades

### Projeto_01_Identificacao_de_Sistemas.m

Script que realiza:
- **Extração de dados**: Carrega arquivos .mat com dados coletados dos atuadores (MV1, MV2) e sensores (PV1, PV2)
- **Visualização**: Plotagem de gráficos do comportamento geral e em diferentes fases (aquecimento/resfriamento)
- **Identificação de funções de transferência**: Para cada malha (11, 12, 21, 22), considerando:
  - Aquecimento (entrada de +10°C)
  - Resfriamento (entrada de -10°C)
- **Validação**: Simulação do sistema com os parâmetros identificados e comparação com dados reais

### parametrosFOPTD.m

Função que implementa o algoritmo de identificação FOPTD através de regressão linear, retornando:
- **G0**: Ganho do sistema
- **T1**: Constante de tempo
- **L**: Atraso de transporte (time delay)

### Projeto_Final_Simulink.slx

Modelo Simulink contendo:
- Controladoras (possivelmente PID)
- Modelos das malhas identificadas
- Simulação em malha fechada

---

## 🚀 Como Usar

### Pré-requisitos
- MATLAB R2020a ou superior
- Simulink
- Control System Toolbox

### Executar a Identificação

1. Abra MATLAB na pasta do projeto
2. Execute o script principal:
```matlab
Projeto_01_Identificacao_de_Sistemas
```

3. O script irá:
   - Gerar gráficos de análise preliminar
   - Identificar as funções de transferência
   - Comparar respostas simuladas vs. reais

### Abrir o Modelo Simulink

```matlab
open('Projeto_Final_Simulink.slx')
```

---

## 📊 Resultados Esperados

O script gera várias figuras (1-N) mostrando:

1. **Figura 1-2**: Comportamento geral dos atuadores e sensores
2. **Figura 3-4**: Detalhamento de aquecimento/resfriamento da malha 1
3. **Figura 5+**: Validação dos modelos FOPTD para cada malha

Exemplo de saída:
```
G11subida = 
           0.035
  --------------------
  Ts + 1
  Delay: 0 s
```

---

## 📈 Metodologia FOPTD

O modelo FOPTD (First-Order Plus Time Delay) é identificado pela equação:

$$G(s) = \frac{K}{Ts + 1}e^{-Ls}$$

Onde:
- **K (G0)**: Ganho estático
- **T**: Constante de tempo
- **L**: Atraso de transporte

A identificação utiliza regressão linear baseada na resposta ao degrau dos dados experimentais.

---

## 📝 Dados Experimentais

### Arquivos de Dados
- `dados_20250313T091841.mat`: Primeira coleta de dados (274 pontos de amostragem)
- `dados_20250403T092605.mat`: Segunda coleta de dados (tempo de amostragem: 2 segundos)

Cada arquivo contém:
- **mv1, mv2**: Sinais de comando dos atuadores
- **pv1, pv2**: Respostas dos sensores de temperatura

---

## 🔗 Malhas do Sistema

A placa térmica possui uma matriz 2×2 de funções de transferência:

| Entrada | Saída PV1 | Saída PV2 |
|---------|-----------|-----------|
| MV1     | G11       | G12       |
| MV2     | G21       | G22       |

Onde:
- **G11, G22**: Efeito direto do atuador no seu respectivo sensor (malhas principais)
- **G12, G21**: Efeito cruzado (acoplamento entre canais)

---

## 📚 Referências

- Ogata, K. "Modern Control Engineering"
- Sistema FOPTD: Modelos de primeira ordem com atraso de transporte
- Identificação paramétrica de sistemas dinâmicos

---

## 📄 Documentação Adicional

Consulte [Projeto_Final.pdf](pdf/Projeto_Final.pdf) para detalhes completos do projeto, análise experimental e resultados.

---

## 🤝 Contribuições

Este é um projeto acadêmico. Sugestões e melhorias são bem-vindas!

---

**Última atualização:** 2025
