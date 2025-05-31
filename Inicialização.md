# Inicialização

Siga estes passos para executar o projeto localmente.

## Pré-requisitos

- Java 21
- Maven

## Configurações

1. **Clone o repositório:**
```bash
git clone https://github.com/joaodemari/feedback-back.git
cd feedback-back
```

2. **Compile o projeto:**
```bash
mvn clean install
```

3. **Execute o aplicativo:**
```bash
mvn spring-boot:run
```

O backend agora deve estar executando localmente.

## Banco de Dados

O projeto usa o H2 como banco de dados padrão (na memória). Você pode configurar outros bancos de dados no arquivo `application.properties`.