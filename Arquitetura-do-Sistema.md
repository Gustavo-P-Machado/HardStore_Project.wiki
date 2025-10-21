# Arquitetura do Sistema

O projeto é construído usando React Native com o framework Expo, facilitando o desenvolvimento e a implantação para múltiplas plataformas.

## Tecnologias Principais

* **React Native:** Framework para construção de aplicativos nativos usando React.
* **Expo:** Plataforma e conjunto de ferramentas sobre React Native para desenvolvimento rápido.
* **React Navigation:** Biblioteca para gerenciamento de navegação entre telas (`@react-navigation/native`, `@react-navigation/stack`).
* **Axios:** Cliente HTTP baseado em Promises para realizar requisições à API (usado na tela de Login).
* **Fetch API:** Utilizada nativamente para buscar dados de produtos (usado nas telas Home e ProductDetail).
* **Expo Linear Gradient:** Para criar efeitos de gradiente nos botões.

## Estrutura de Pastas

A estrutura básica do projeto segue a organização padrão de projetos Expo/React Native:  

```
├── assets/       # Imagens e outros recursos estáticos
├── components/   # Componentes React reutilizáveis 
├── constants/    # Constantes globais (ex: cores) 
├── screens/      # Componentes que representam telas inteiras 
├── utils/        # Funções utilitárias (ex: formatação) 
├── App.js        # Ponto de entrada principal e configuração de navegação 
├── index.js      # Ponto de entrada do registro do app 
├── package.json  # Dependências e scripts do projeto 
└── ...           # Outros arquivos de configuração (babel, app.json, etc.)
```  
## Fluxo de Navegação

A navegação é gerenciada pelo `react-navigation`. O fluxo principal é:

1.  **LoginScreen:** Tela inicial para autenticação do usuário.
2.  **HomeScreen:** Após o login, exibe a lista de produtos. Possui botões para Logout e para a tela de Desenvolvedores.
3.  **ProductDetailScreen:** Exibe os detalhes de um produto selecionado na HomeScreen.
4.  **Developers:** Tela informativa sobre os desenvolvedores do projeto.

A navegação é configurada no arquivo `App.js` usando `createStackNavigator`.

[Voltar para a Página Inicial](Home.md)