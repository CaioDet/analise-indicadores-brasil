# 📊 Análise de Desenvolvimento e Eficiência Social dos Municípios Brasileiros (2022-2030)

## 📋 Sobre o Projeto
Este projeto analisa o cenário socioeconômico dos municípios brasileiros utilizando dados de 2022 e modelos de projeção para 2030. O estudo foca na interseção entre riqueza econômica (PIB) e indicadores de bem-estar social (IDHM e Educação), buscando identificar onde a gestão pública consegue ser mais eficiente.

Como um profissional com **15 anos de experiência no ensino de História**, busco neste trabalho aplicar a Ciência de Dados para compreender fenômenos de longa duração da desigualdade brasileira através de evidências estatísticas.

## 🛠️ Tecnologias Utilizadas
- **Linguagem:** Python
- **Ambiente:** Google Colab
- **Bibliotecas:** Pandas (Manipulação de dados), Seaborn & Matplotlib (Visualização), NumPy & Scikit-Learn (Modelagem e Estatística).

## 🧮 Metodologia e Etapas
1. **Configuração e Ingestão:** Tratamento de tipos de dados, correção de decimais e limpeza de valores nulos.
2. **Análise de Eficiência Social:** Criação de uma métrica inédita: `IDHM_Educacao / log10(GDP_CAPITA)`, premiando cidades que entregam alta educação com baixo recurso financeiro.
3. **Exploração Visual:** Comparativo regional entre Sul e Nordeste para identificar "Ilhas de Excelência" educacional.
4. **Projeção 2030:** Modelo de regressão baseado na Teoria da Convergência, estimando o crescimento do IDHM para a próxima década.

## 🚀 Principais Insights
- **Desmistificando o PIB:** Cidades pequenas (até 20k hab.) no Nordeste apresentam níveis de eficiência social superiores a muitos centros ricos do Sul, provando que políticas públicas podem romper o determinismo econômico.
- **Convergência Social:** A projeção para 2030 indica um deslocamento da média nacional para a zona de "Alto Desenvolvimento", com a redução de municípios na faixa de baixo IDHM.

## ⚠️ Disclaimer (Aviso Importante)
Este levantamento é um **estudo acadêmico de portfólio**. 
- Os dados podem conter inconsistências de origem ou defasagens em relação a registros oficiais em tempo real.
- A projeção para 2030 é uma estimativa matemática baseada em tendências históricas e não considera eventos imprevisíveis (crises, pandemias ou mudanças radicais de gestão).
- O conteúdo aqui apresentado não deve ser utilizado para fins de decisão governamental ou investimentos sem a devida validação em fontes oficiais (IBGE/PNUD).
    
## 👤 Autor
**Caio Vinicius Detoni**
- Professor de História com transição de carreira para Ciência de Dados.
- www.linkedin.com/in/caioviniciusdetoni
-https://github.com/CaioDet

---
*Dados baseados no dataset "Brazilian Cities" de Cris Parada (Kaggle).*
