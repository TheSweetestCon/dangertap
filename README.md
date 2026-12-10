# DangerTap 🚨

Aplicativo mobile de botão de pânico desenvolvido com **React Native e TypeScript**. A proposta é permitir que uma pessoa acione um alerta de emergência e compartilhe sua localização com contatos previamente definidos.

> **Nota sobre este README:** este documento foi reconstruído a partir do histórico de desenvolvimento. Não tenho acesso ao `package.json` original, então não consigo confirmar as versões nem garantir que a lista abaixo contenha absolutamente todas as dependências instaladas no projeto.

## Objetivo

O DangerTap busca facilitar o pedido de ajuda em situações de emergência. Ao acionar o botão de pânico, o aplicativo pode obter a localização do usuário e encaminhar alertas aos contatos de emergência cadastrados.

## Funcionalidades e componentes identificados

- **Botão de pânico:** inicia o fluxo de alerta de emergência.
- **Localização:** captura a posição do dispositivo usando os recursos de localização do Expo.
- **Atualização da localização:** acompanhamento de mudanças de posição em tempo real com `Location.watchPositionAsync`.
- **Mapa:** exibição da localização usando `react-native-maps`.
- **Contatos de emergência:** envio de alertas para pessoas previamente definidas.
- **Autenticação:** gerenciamento de sessão com token JWT armazenado localmente.
- **Notificações:** integração explorada com notificações do Expo e envio pelo backend.

## Tecnologias

| Área | Tecnologia | Utilização identificada |
|---|---|---|
| Aplicativo mobile | React Native | Interface e funcionalidades do aplicativo |
| Linguagem | TypeScript | Desenvolvimento tipado do mobile |
| Ambiente mobile | Expo | Recursos e execução do aplicativo |
| Mapas | `react-native-maps` | Exibição de mapas e localização |
| Geolocalização | `expo-location` | Permissões, obtenção e acompanhamento da localização |
| Armazenamento local | AsyncStorage | Persistência do token de autenticação |
| Backend | Node.js | Execução da API |
| API | Express | Rotas e serviços do backend |
| Banco de dados | MySQL | Persistência dos dados da aplicação |
| Acesso ao banco | `mysql2` (`mysql2/promise`) | Comunicação com o MySQL usando Promises |
| Notificações | `expo-notifications` | Integração com notificações no aplicativo |
| Notificações no servidor | `firebase-admin` | Integração do backend com serviços Firebase |

## Dependências identificadas

A tabela abaixo reúne os pacotes que aparecem no histórico ou correspondem diretamente às bibliotecas mencionadas. Os nomes marcados como **confirmar** devem ser comparados com o `package.json` original.

### Mobile

| Pacote | Situação | Finalidade |
|---|---|---|
| `expo` | Identificado | Ferramentas e ambiente Expo |
| `react-native` | Identificado | Framework mobile |
| `typescript` | Identificado | Tipagem estática |
| `react-native-maps` | Identificado | Mapas |
| `expo-location` | Identificado | Geolocalização |
| `expo-notifications` | Identificado no trabalho com notificações | Notificações no aplicativo |
| `@react-native-async-storage/async-storage` | **Confirmar no package.json** | Armazenamento local usado para manter o JWT |

### Backend

| Pacote | Situação | Finalidade |
|---|---|---|
| `express` | Identificado | Construção da API HTTP |
| `mysql2` | Identificado | Conexão com MySQL; foi usado o formato `mysql2/promise` |
| `firebase-admin` | Identificado | Integração Firebase no servidor |

### Biblioteca testada, mas que não deve ser considerada dependência ativa sem conferir

- `@react-native-firebase/messaging`: foi testada durante a implementação de notificações, mas houve erro relacionado ao módulo `RNFBAppModule`. Por isso, não a incluo como dependência confirmada do projeto final.

> Para descobrir a lista exata instalada, consulte `package.json` e, se existir, o arquivo de lock (`package-lock.json`, `yarn.lock` ou `pnpm-lock.yaml`). Não recomendo instalar novamente todos os pacotes desta lista sem antes comparar com esses arquivos.

## Arquitetura geral

```text
┌──────────────────────────────┐
│       Aplicativo Mobile      │
│     React Native + Expo      │
│                              │
│  - Autenticação / JWT        │
│  - Botão de pânico           │
│  - Localização               │
│  - Mapa                      │
│  - Notificações              │
└──────────────┬───────────────┘
               │ Requisições HTTP
               ▼
┌──────────────────────────────┐
│           Backend            │
│       Node.js + Express      │
│                              │
│  - Rotas e regras de negócio  │
│  - Autenticação               │
│  - Processamento de alertas   │
│  - Integração Firebase        │
└──────────────┬───────────────┘
               │
        ┌──────┴──────┐
        ▼             ▼
┌────────────┐  ┌──────────────┐
│   MySQL    │  │ Firebase /   │
│            │  │ notificações │
└────────────┘  └──────────────┘
```

O diagrama representa a arquitetura em alto nível descrita durante o desenvolvimento. Os detalhes exatos dos endpoints e do fluxo final de notificações precisam ser conferidos no código-fonte.

## Localização em tempo real

O aplicativo utilizou `expo-location` para acessar a localização do dispositivo. O acompanhamento de mudanças de posição foi implementado/explorado com `Location.watchPositionAsync`.

O fluxo geral é:

1. Solicitar a permissão de localização ao usuário.
2. Obter a posição atual do dispositivo.
3. Iniciar o acompanhamento de atualizações de localização quando necessário.
4. Atualizar a posição apresentada no mapa e/ou compartilhada com o backend.

É importante tratar a negativa de permissão, a ausência de sinal e a indisponibilidade do GPS.

## Autenticação e armazenamento local

O projeto utilizou um contexto de autenticação (`AuthContext` / `AuthGlobal`) e armazenava o token JWT no armazenamento local (`AsyncStorage`). Assim, a sessão podia ser recuperada entre aberturas do aplicativo, conforme a implementação existente.

## Banco de dados

O backend utiliza **MySQL**, com acesso pelo pacote `mysql2` no formato `mysql2/promise`. As tabelas e os relacionamentos não foram recuperados do histórico disponível; consulte os scripts SQL ou a configuração do banco para documentá-los corretamente.

## Como executar

Os comandos abaixo são um ponto de partida. Os scripts exatos dependem dos arquivos `package.json` de cada parte do projeto.

### Aplicativo mobile

```bash
# Entre na pasta do aplicativo
cd caminho/para/mobile

# Instale as dependências declaradas no package.json
npm install

# Inicie o Expo
npx expo start
```

### Backend

```bash
# Entre na pasta do backend
cd caminho/para/backend

# Instale as dependências declaradas no package.json
npm install

# Execute o script de desenvolvimento definido no package.json
npm run dev
```

Se o backend não possuir o script `dev`, use o script que estiver definido em `scripts` no respectivo `package.json`.

## Configuração

O backend precisa estar configurado para acessar o banco MySQL e os serviços externos utilizados pelo projeto. Os nomes das variáveis de ambiente abaixo são **exemplos**, não nomes confirmados da implementação original:

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=seu_usuario
DB_PASSWORD=sua_senha
DB_NAME=dangertap
JWT_SECRET=uma_chave_secreta
```

Não envie credenciais, tokens ou chaves privadas para o repositório. Use um arquivo `.env` local e mantenha-o fora do controle de versão.

No aplicativo, também será necessário conferir a URL da API para que o dispositivo consiga acessar o backend. Em um celular físico, `localhost` normalmente aponta para o próprio celular, não para o computador que está executando a API.

## Pontos para conferir antes de publicar

- [ ] Recuperar os `package.json` do mobile e do backend e substituir esta lista pela relação exata de dependências e versões.
- [ ] Confirmar se o armazenamento local usa `@react-native-async-storage/async-storage` ou outra implementação.
- [ ] Confirmar a configuração final de notificações: Expo, Firebase ou uma combinação dos dois.
- [ ] Conferir permissões de localização em Android e iOS.
- [ ] Confirmar se o rastreamento de localização continua ativo em segundo plano ou apenas enquanto o aplicativo está em uso.
- [ ] Documentar os endpoints reais da API e o esquema do banco de dados.
- [ ] Remover chaves e credenciais do código-fonte e configurar variáveis de ambiente.

## Observação de segurança

O DangerTap lida com localização e alertas de emergência, portanto esses dados devem ser tratados com cuidado. Solicite permissões de forma clara, compartilhe a localização apenas conforme a finalidade informada ao usuário e proteja os endpoints e as credenciais do sistema.

---

**Projeto:** DangerTap  
**Plataforma:** Mobile  
**Stack principal:** React Native, TypeScript, Expo, Node.js, Express e MySQL
