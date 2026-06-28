# Microservice Clean Architecture

Este projeto demonstra a aplicação de **Clean Architecture** em um microserviço Node.js, garantindo independência de frameworks e testabilidade.

## Arquitetura
- **Domain**: Entidades de negócio.
- **Use Cases**: Regras de negócio da aplicação.
- **Infrastructure**: Implementações técnicas (DB, External APIs).
- **Interfaces**: Adaptadores para entrada de dados (Express, CLI).

## Como rodar com Docker
```bash
docker build -t microservice-clean-arch .
docker run -p 3000:3000 microservice-clean-arch
```

## Destaques
- Separação clara de responsabilidades.
- Pronto para containerização com Docker.
- Fácil de testar e manter.
