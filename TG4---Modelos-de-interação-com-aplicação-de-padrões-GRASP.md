TG4 - Modelos de interação com aplicação de padrões GRASP
![tg4](https://github.com/lmarcucci/Desenvolvimento-de-Sistemas-II/assets/100793341/f61b2655-c7eb-42f6-a71c-f5b010524d8c)


Primeiro padrão usado: criador. Foi usado por conta da relação de composição entre as classes Projeto - Tarefa e Equipe - Funcionario.

Segundo Padrão: baixo acoplamento. Em vez dos parâmetros do método da classe cronograma passarem pela classe Projeto, eles viajam diretamente da classse de origem da informação.

Terceiro padrão: especialista da informação: o método 'verDisponibilidade()' é implementado na própria classe Funcionario, afinal, é ela que tem as informações necessárias para determinar se o funcionário está disponível ou não.