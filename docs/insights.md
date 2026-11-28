# Insights — Análise de dados Olist (Giovanni)

## Achados (Macro 1)

### 1. Atraso derruba a satisfação
Pedidos atrasados têm nota média 2,6, contra 4,3 dos entregues no prazo (8,1% dos pedidos atrasam).

### 2. O Nordeste lidera os atrasos
AL 23,9%, MA 19,7%, PI 16,0%: até 3x a média nacional.

### 3. A promessa de prazo não acompanha a dificuldade da rota
O Norte recebe cerca de 20 dias de margem; o Nordeste (AL, MA, SE), só 9 a 11, mesmo com entregas longas.

### 4. Calibrar a promessa ajuda, mas não resolve o Nordeste
Prometendo pelo P95 do histórico de cada estado, o atraso cai de 8,1% para 4,9%, mas a promessa média sobe de 23,4 para 26,5 dias.
No Norte a promessa encurtaria; em AL ela iria para 46 dias. Conclusão: no Nordeste, além de prometer melhor, é preciso entregar mais rápido.
Limitação: regra criada e testada com os mesmos dados (resultado otimista).

## Ideias de agentes (para as Macros 2 e 3)

- Agente de Logística / Previsão de Entrega: aprende com o histórico (origem, destino, categoria, época do ano), promete datas realistas e avisa o cliente quando detecta risco de atraso.