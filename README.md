# 🍔 FOOD Delphi

![Delphi](https://img.shields.io/badge/Delphi-IDE-red)
![REST API](https://img.shields.io/badge/REST-API-blue)
![OAuth 2.0](https://img.shields.io/badge/OAuth-2.0-yellow)

**FOOD Delphi** é uma aplicação Desktop desenvolvida em Delphi VCL que permite aos usuários pesquisarem alimentos e obterem rapidamente suas informações nutricionais (calorias, gorduras, carboidratos e proteínas). O sistema integra-se de forma nativa com a [FatSecret REST API](https://platform.fatsecret.com/api/).

## ✨ Funcionalidades

- **Pesquisa de Alimentos**: Busca rápida pelo nome do alimento.
- **Informações Nutricionais**: Exibe um resumo detalhado contendo calorias, proteínas, carboidratos e gorduras do primeiro resultado encontrado.
- **Tradução Automática de Resumo**: Como a API em sua versão gratuita retorna dados em inglês, a aplicação processa o texto e traduz automaticamente as propriedades nutricionais para o português na interface.
- **Autenticação Eficiente**: Utiliza o fluxo OAuth 2.0 (*Client Credentials*), realizando o cache em memória do token de acesso e renovando-o apenas após a sua expiração (evitando requisições desnecessárias aos servidores da API).

## 🛠️ Tecnologias e Arquitetura

O projeto foi construído utilizando boas práticas de separação de camadas do Delphi:
- **Delphi VCL (Visual Component Library)**: Para a Interface Gráfica de Usuário (GUI).
- **Componentes REST nativos**: `TRESTClient`, `TRESTRequest` e `TRESTResponse` para o consumo da API externa.
- **Autenticação OAuth 2.0**: Componente `TOAuth2Authenticator` integrado diretamente nas requisições.
- **Processamento de JSON**: Utilização de `System.JSON` (`TJSONObject`, `TJSONArray`) para deserializar a resposta da API de forma ágil e segura.

### Estrutura do Projeto
- `uPrincipal.pas` / `.dfm`: Formulário principal (`TForm1`) contendo a interface visual e a lógica de apresentação e formatação dos dados para o usuário.
- `uDMNutri.pas` / `.dfm`: Data Module (`TdmNutri`) que isola toda a comunicação HTTP, rotinas de autenticação e comunicação direta com a plataforma FatSecret.

## 🚀 Como Executar o Projeto

### Pré-requisitos
- Embarcadero RAD Studio / Delphi (Versões recentes com suporte nativo a REST e JSON).
- Conta de desenvolvedor na [FatSecret](https://platform.fatsecret.com/api/) (caso deseje utilizar suas próprias chaves).

### Passos
1. Clone o repositório ou extraia os arquivos do projeto em um diretório local.
2. Abra o arquivo do projeto `food.dproj` na sua IDE Delphi.
3. Abra a unit do Data Module `uDMNutri.pas`.
4. (Recomendado) Atualize as credenciais constantes pelas suas próprias chaves obtidas no painel da FatSecret:
   ```pascal
   const
     CLIENT_ID = 'SEU_CLIENT_ID_AQUI';
     CLIENT_SECRET = 'SEU_CLIENT_SECRET_AQUI';
   ```
5. Compile e execute a aplicação pressionando `F9` (Run).

## ⚠️ Boas Práticas e Observações

- **Credenciais Hardcoded**: Neste projeto de demonstração, as chaves de API (`CLIENT_ID` e `CLIENT_SECRET`) estão incluídas diretamente no código-fonte. Para um ambiente de produção real, é imprescindível carregar essas credenciais externamente (através de variáveis de ambiente, arquivos `.ini` ou cofres de senhas) por questões de segurança.
- **Idiomas da API**: Filtros nativos de linguagem (`language='pt'`) são restritos a contas Premium da API FatSecret. Para contornar isso de forma criativa na versão grátis, o projeto captura o texto padrão em inglês e aplica substituições em tempo de execução para manter a interface amigável para o usuário brasileiro.
