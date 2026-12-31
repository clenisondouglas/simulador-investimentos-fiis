# simulador-investimentos-fiis

Simulador de investimentos FIIs, com ajuste de inflação.

Ferramenta Controle de Investimentos ROTA X

A ferramenta desenvolvida, auxilia o usuário no controle de investimentos, pontuando questões como valor a ser investido, prazo de investimento, taxas de rendimento, acumulo de patrimônio e dividendos a receber.

Demonstra projeções pré-programadas para período de investimentos e resultados entre 2 a 30 anos.
Além disso, permite ao usuário selecionar o perfil mais adequado à suas características de investimento, escolhendo entre conservador, moderado e agressivo, o que proporciona visibilidade do percentual sugerido a ser investido, assim como o tipo de fundo a se investir.

Cálculos Específicos

A ferramenta utiliza formulas VF e PRCV+CHAVE COMPOSTA.
A formula VF é responsável por dimensionar quanto o investidor vai acumular ao longo do período escolhido e taxa estabelecida, realizando os aportes mensais.

Já o formula PROCV+CHAVE COMPOSTA, permite indicar a informação de “percentual sugerido” associada ao Perfil de Investidor + Tipo de fundo em um mesmo campo.

Modificações à Ferramenta do Expert

As modificações com relação à ferramenta do Expert foram:

•	Dados de referência de percentual da tabela de apoio

•	Novo banner com nome da ferramenta e cores predominantes da nova marca

•	Associação da célula “Rendimento_Carteira” com a célula “Taxa_Mensal”, para que sejam alterados/atualizados os valores automaticamente, pois quando se alterava o rendimento da carteira, a taxa mensal não alterava, o que consequentemente não alterava o dividendo mensal

•	Nomeclatura de células: “Inflação_Anual”, “Patrimonio_Real”, “Dividendo”, “Dividendo_Real”

•	Criado área de Correção Inflacionária, calculando os devidos descontos de acordo com a inflação anual.

•	Criado na área de “Investimento Mensal” os campos de Inflação Anual Estimada (%), Patrimônio Final Real e Dividendo Final Real

•	Criado a área de “Correções” com os campos de Inflação Mensal Equivalente e Taxa Real Mensal

•	Equação de Fischer

•	Renda sustentável

<img width="1365" height="767" alt="Simulation_One_1" src="https://github.com/user-attachments/assets/207f0d18-ea98-49b6-93ad-201987c5162f" />

<img width="1365" height="767" alt="Simulation_One_2" src="https://github.com/user-attachments/assets/831aa098-0e95-4ee1-8c13-b67a03d6ef12" />

<img width="1365" height="767" alt="Simulation_One_3" src="https://github.com/user-attachments/assets/32b82541-52a7-460c-8ef3-4a2164a541a4" />



