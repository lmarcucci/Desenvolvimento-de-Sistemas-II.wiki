TG5 - Modularização - Diagrama de componentes
![Captura de tela 2023-05-28 155913](https://github.com/lmarcucci/Desenvolvimento-de-Sistemas-II/assets/100793341/c8d838b5-0a70-4d50-ad0e-14ee04e5ba74)
* O Funcionário depende do Projeto para informar o andamento das tarefas.
* O Gestor depende do Projeto para criar, adicionar funcionários, gerenciar e finalizar projetos.
* O Projeto depende do Sistema de Gerenciamento de Projetos para armazenar informações e fornecer funcionalidades relacionadas ao projeto.
* O Sistema de Gerenciamento de Projetos depende do Projeto para armazenar informações específicas do projeto e do Funcionário para armazenar informações relacionadas aos funcionários.
* O Sistema de Gerenciamento faz uso do banco de dados para gravar os dados dos projetos e obter as informações necessárias.