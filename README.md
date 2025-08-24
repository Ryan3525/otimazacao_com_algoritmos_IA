# Rota Inteligente: Otimização de Entregas com Algoritmos de IA

## Descrição do Projeto
Este projeto foi desenvolvido para a empresa fictícia **Sabor Express**, uma companhia de delivery local que enfrenta desafios para gerenciar suas entregas em horários de pico.  
A proposta é aplicar **algoritmos de Inteligência Artificial** para otimizar as rotas de entrega, reduzindo custos e aumentando a satisfação dos clientes.  

## Objetivos
- Representar a cidade como um **grafo** (pontos = locais de entrega, arestas = ruas com pesos de distância/tempo).  
- Implementar algoritmos de **busca com heurísticas** (A*).  
- Aplicar **clustering (K-Means)** para agrupar entregas próximas e otimizar o trabalho dos entregadores.  
- Comparar as soluções propostas com métricas de eficiência.  

## Tecnologias Utilizadas
- Python 3  
- [NetworkX](https://networkx.org/) → modelagem de grafos  
- [Scikit-learn](https://scikit-learn.org/stable/modules/clustering.html#k-means) → algoritmo K-Means  
- [Matplotlib](https://matplotlib.org/) → visualização de rotas  

## Estrutura do Projeto
```
📁 rota-inteligente
├── rota_inteligente_colab.ipynb   
├── README.md                      
└── prints/                        
```

## Resultados
- Agrupamento de pedidos em zonas otimizadas com **K-Means**.  
- Definição de **menores caminhos** entre pontos de entrega com o algoritmo **A***.  
- Comparação de métricas (distância total percorrida e balanceamento entre entregadores).  

## Fontes de Pesquisa
- UPS ORION – Sistema real de otimização de rotas  
- Medium – *Optimizing Logistics: Clustering e MILP*  
- ResearchGate – *AI‑Powered Route Optimization*  
- Kardinal.ai – *Fresh Product Delivery Case Study*  

---


