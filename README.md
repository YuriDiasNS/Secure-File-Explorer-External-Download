Sistema backend em Spring Boot para exploração segura de arquivos locais com suporte a downloads externos.

Este projeto é uma extensão do Secure File Explorer original, adicionando um sistema de gerenciamento de downloads com:

Download direto via HTTP/HTTPS
Controle de concorrência
Limite de tamanho de arquivos
Timeout de conexão e leitura
Cancelamento manual de downloads
Tratamento de arquivos parciais
Arquitetura baseada em estratégias (Strategy Pattern)

A aplicação foi projetada para execução em ambientes temporários (como containers Docker), onde o usuário pode iniciar o serviço, realizar downloads externos e manipular arquivos localmente antes de descartar completamente o ambiente.

🎯 Objetivo

Servir como base para um gerenciador de downloads seguro e controlado, com potencial integração futura com ferramentas como aria2 para suporte a torrents e magnet links.

⚠️ Observação

Este repositório representa uma linha de desenvolvimento experimental com foco em downloads externos. A versão simplificada do projeto está disponível separadamente.
