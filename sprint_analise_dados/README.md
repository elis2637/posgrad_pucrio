# MVP — Análise de Dados e Boas Práticas

Este repositório contém o desenvolvimento completo do MVP focado em modelagem analítica e engenharia de dados para a gestão de ciclo de vida (LTV) de alunos de uma instituição de Ensino Superior.

## 📌 Informações do Projeto
- **Título do Projeto:** A gestão do ciclo de vida (LTV) de alunos dentro de uma instituição de Ensino Superior e a previsibilidade na conversão de egressos para pós-graduação
- **Autora:** Elisandra André Maranhe
- **Dataset original:** `dataset_egressos_posgrad_erp.csv` ([Fonte original no GitHub](https://raw.githubusercontent.com/elis2637/posgrad_pucrio/refs/heads/main/sprint_analise_dados/dataset/dataset_egressos_posgrad_erp.csv))
- **Escopo Temporal:** Janeiro de 2025 a Novembro de 2026
- **Volume de Dados:** 11.660 registros e 17 variáveis estruturadas

---

## 🎯 1. O Problema de Negócio
O foco estratégico da instituição de ensino é a conversão de egressos de graduação para novos cursos de pós-graduação (*Up-sell*). Atualmente, as campanhas sofrem com baixo ROI e falta de previsibilidade, muitas vezes baseando-se em intuição. 
Este projeto visa realizar uma **Análise Exploratória de Dados (EDA)** consistente e estruturar um pipeline de pré-processamento robusto e livre de vazamento de dados (*data leakage*), pavimentando o caminho para o desenvolvimento futuro de um modelo de classificação preditiva.

### 💡 Hipóteses Investigadas
* **H1 (Renda e Segmentação por Área):** Identificar se existem áreas específicas de conhecimento com alta remuneração média e cargos consolidados (Sênior/Gestão) que apresentam baixa taxa de conversão na pós-graduação.
* **H2 (Vínculo por Modalidade de Ensino):** Avaliar se egressos da modalidade Presencial possuem maior engajamento e satisfação (NPS) comparados aos de EAD e Híbrido.
* **H3 (Perfil de Propensão para Pós-Graduação):** Verificar se a intenção de matrícula é influenciada por alta satisfação (NPS), alto engajamento relacional e o histórico de ter sido bolsista.

---

## 📊 2. Principais Achados da Análise Exploratória (EDA)
1. **Validação da H1 (Confirmada):** Egressos seniores e gestores de **Tecnologia** e **Ciências Exatas** possuem as remunerações mais altas (R$ 8.500 a R$ 10.600), mas registram as **menores taxas de conversão (5,2% a 7,4%)**. Isso aponta para um desalinhamento de portfólio acadêmico para profissionais de alta senioridade.
2. **Validação da H2 (Rejeitada):** A modalidade de ensino (Presencial, Híbrido, EAD) **não exerce influência relevante** na satisfação ou no engajamento. A mediana do NPS foi rigorosamente **8,0** para todas as modalidades e as curvas de engajamento se sobrepõem perfeitamente.
3. **Validação da H3 (Confirmada):** A propensão de matrícula está confinada a uma **zona de conversão exclusiva**: 100% dos egressos propensos à pós-graduação possuem **engajamento relacional > 75** e **NPS >= 8.0**, com forte presença de ex-bolsistas.

---

## ⚙️ 3. Pipeline de Pré-processamento e Engenharia de Dados
Para blindar o pipeline contra o vazamento de dados (*data leakage*), a base foi dividida estritamente em **Treino (80%)** e **Teste (20%)** antes de qualquer aprendizado estatístico. As transformações foram ajustadas (`.fit()`) exclusivamente no Treino e aplicadas (`.transform()`) no Teste.

### 🛠️ Decisões Arquiteturais Tomadas
* **D1 (Saneamento Temporal):** Remoção de 7 registros inconsistentes em que a idade estimada de ingresso na graduação seria menor que 16 anos.
* **D2 (Seleção de Atributos):** Remoção da variável `modalidade_graduacao` devido à completa ausência de poder preditivo demonstrado na EDA, reduzindo a complexidade dimensional do modelo.
* **D3 (Codificação / Encoding):** Abordagem híbrida utilizando mapeamento ordinal para a senioridade de cargo (`nivel_cargo`) e One-Hot Encoding para as demais variáveis nominais (`area_curso`, `area_atuacao`, `tipo_empresa`).
* **D4 (Escalonamento / Scaling):** Escolha definitiva pelo **StandardScaler** frente ao MinMaxScaler, garantindo a padronização das amplitudes e mitigando o viés de ordens de grandeza distintas (ex: Renda Estimada vs. NPS) para modelos baseados em distância.

---

## 🚀 4. Estrutura do Repositório
- `sprint_analise_dados/`: Contém os códigos e o notebook fonte do MVP desenvolvido no Google Colab.
- `dataset/`: Link ou diretório de referências para a base original unificada de egressos.

## 🛠️ Tecnologias Utilizadas
- Python 3.13
- Pandas (v2.2)
- NumPy (v2.4)
- Scikit-Learn (v1.6)
- Matplotlib e Seaborn
