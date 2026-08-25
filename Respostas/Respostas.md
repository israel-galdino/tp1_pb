## Tarefa 1:
1. O agente foi desenvolvido para auxiliar o usuário a se programar para viagens, fornecendo variadas informações sobre o clima,
fuso-horário, e eventos em determinado local. Usando de requisições web para obter essas informações.

2. - Tradução de linguagem natural e conversão para um schema json estruturado
- Requisições Web

3. Input Esperados:
- "Quero viajar para Oslo na Noruega no final do ano, o que tem para fazer lá?"
- "Qual o clima em Londres no próximo mês?"
- "Quais são as datas confirmadas para o GP de Fórmula 1 em São Paulo?"

4. Outputs:
- ![Resultado do primeiro input esperado](Imagens/output_1.png)
- ![Resultado do segundo input esperado](Imagens/output_2.png)
- ![Resultado do terceiro input esperado](Imagens/output_3.png)

## O agente não estava imprimindo a tool escolhida
 - Solução: O modelo gpt4 nem sempre chamava a captura de tool, por isso o código foi alterado pra forçar ele a descrever a tool escolhida 
 - ![Resultado esperado do input](Imagens/output_4.png)
