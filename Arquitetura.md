Nesta página será descrito detalhes das arquiteturas planejadas para o projeto, expondo seus detalhes.

## Arquitetura complexa demais?

A arquitetura proposta envolve microserviços e uma bateria grande de testes dos mais variados tipos, justificados pelos seguintes fatores:
* Este é um projeto de portfólio, tendo recursos que não são necessários devido a demanda, mas necessários para o aprendizado.
* Não há uma definição final do projeto, pois o mesmo será responsável por englobar uma série de dados pessoais que podem ser mensurados via arduino ou via outras integrações, sendo possível até mesmo tomas decisões via machine learning em implementações futuras.
* Futuramente é possível que parte deste projeto seja desenvolvido por algum aluno ou grupo que queira ter um material para estudo, com uma arquitetura em microserviço fica mais fácil desenvolver somente parte do projeto sem ter acesso a dados sensíveis ou causar bugs em partes já estáveis.

## Arquitetura Macro

Levando em conta os requisitos presentes na [F01](https://github.com/Metrics-By-Casseb/mbc.plan/wiki/F01-Dormindo-ou-Acordado) foi idealizado a seguinte estrutura de microserviços.

