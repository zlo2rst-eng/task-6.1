# Hardhat NFT IPFS

ERC-721 NFT (GameItem) с хранением метаданных в IPFS. Деплой через Hardhat Ignition,
фронтенд на React + Vite + ethers, кошелёк MetaMask.

## Структура

```
/contracts          GameItem.sol — смарт-контракт ERC-721
/test               GameItem.js  — тесты (chai + hardhat ethers)
/ignition/modules   TokenDeploy.js — модуль деплоя
/app                React + Vite фронтенд
/ipfs               thor_hammer.txt — метаданные NFT для IPFS
hardhat.config.js   конфиг (solidity 0.8.28, артефакты в app/src/artifacts)
```

## Запуск по шагам

### 1. Контракт (корень проекта)

```bash
npm install
npx hardhat compile      # → Compiled ... successfully (evm target: paris)
npx hardhat test         # → 2 passing
```

### 2. Локальная сеть (отдельный терминал)

```bash
npx hardhat node
```

Запоминаем приватные ключи Account #0 и #1 для импорта в MetaMask.

### 3. Деплой

```bash
npx hardhat ignition deploy ignition/modules/TokenDeploy.js --network localhost
```

Адрес контракта из вывода понадобится в UI.

### 4. Фронтенд

```bash
cd app
npm install
npm run dev
```

### 5. MetaMask

Добавить сеть вручную:
- Network name: `hardhat`
- RPC URL: `http://127.0.0.1:8545/`
- Chain ID: `31337`
- Currency symbol: `HETH`

Импортировать аккаунты по приватным ключам из консоли `hardhat node`.
При ошибке `Nonce too high` — Settings → Advanced → Clear activity tab data.

### 6. IPFS

Через IPFS Desktop импортировать картинку и `ipfs/thor_hammer.txt`,
ссылку на txt подставить в `nftUri` в `app/src/App.jsx`.

## Заметка про версию OpenZeppelin

Зафиксирован `@openzeppelin/contracts@5.0.2`. Свежие версии (5.4+) используют
инструкцию `mcopy`, которая требует EVM-таргет `cancun`, а проект компилируется
под `paris`. На новых версиях OZ `npx hardhat compile` упадёт с ошибкой HH600.
Если нужен свежий OZ — добавить в `hardhat.config.js`: `solidity: { version: "0.8.28", settings: { evmVersion: "cancun" } }`.
