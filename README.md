# Multi-room Chat (React + Socket.IO)

Projeto de exemplo com múltiplas salas de chat, cada sala rodando em um servidor Socket.IO diferente (portas distintas). Interface em React lista as salas e permite entrar e conversar em tempo real.

## Estrutura

- server/ — API (porta 4000) e servidores Socket.IO das salas (4001..)
- client/ — App React com Vite

## Rodando (Windows PowerShell)

1. Instale dependências do servidor:

```powershell
cd server; npm i
```

2. Inicie o servidor (API + salas):

```powershell
npm run dev
```

Deve aparecer:
- API rodando na porta 4000
- Sala 'Geral' em http://localhost:4001
- Sala 'Tecnologia' em http://localhost:4002
- ...

3. Em outra janela, instale o cliente e rode:

```powershell
cd ..\client; npm i; npm run dev
```

Abra o link do Vite (ex.: http://localhost:5173). Escolha uma sala e comece a conversar.

## Personalizando salas

Edite `server/index.js` no array `rooms`. Para adicionar uma sala, inclua um objeto com `key`, `name`, `port` e `description` e reinicie.

## Observações

- O histórico é mantido em memória por sala (reinicia a cada reboot). Para persistir, use um banco (Redis/Mongo) e substitua o array `history`.
- CORS liberado para desenvolvimento. Em produção, restrinja a origem.
- Cada sala usa uma porta própria, como você pediu. Alternativa: uma única porta e salas lógicas com `io.of`/`rooms`.
