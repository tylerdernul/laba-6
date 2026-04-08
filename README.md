## 1. Настройка окружения

Для работы понадобятся:

- **Node.js 20**
- **Git**
- **Visual Studio Code**

Рекомендуется использовать **Linux** или **macOS**.  
Работа в **WSL Windows** возможна, но стабильность не гарантируется.

Склонируйте репозиторий и установите зависимости для **Hardhat**:

```sh
git clone https://github.com/labintsev/hardhat-tutorial
cd hardhat-tutorial
npm i

Создайте новое приложение с помощью Vite:

npm create vite@latest app --template react

Установите зависимости, запустите приложение и проверьте, что оно работает:

cd app
npm i
npm run dev

После проверки приложение можно остановить сочетанием клавиш CTRL + C.

2. Создание и настройка Hardhat-проекта

Откройте новый терминал и в корневой папке проекта выполните инициализацию Hardhat:

npx hardhat init

С помощью стрелок выберите пункт:

Create an empty hardhat.config.js

После этого в файле hardhat.config.js укажите следующую конфигурацию:

require("@nomicfoundation/hardhat-toolbox");

/** @type import('hardhat/config').HardhatUserConfig */
module.exports = {
  solidity: "0.8.19",
  paths: {
    artifacts: "./app/src/artifacts",
  },
};
Что означает эта конфигурация
solidity: "0.8.19" — задаёт версию компилятора Solidity
paths.artifacts — определяет путь, куда будут сохраняться результаты компиляции

Артефакты размещаются в папке фронтенда, потому что интерфейс приложения будет использовать их для деплоя и вызова методов смарт-контракта.

Важно: Hardhat использует встроенную реализацию solcjs, независимо от установленного в системе solc.

3. Написание и компиляция смарт-контракта

Создадим простой смарт-контракт, который раздаёт токены всем желающим.

Под токеном здесь понимается условная единица, например виртуальная шоколадка в вендинговом автомате.
Сам токен не имеет реальной стоимости, но за деплой контракта и вызов его методов в сети Ethereum обычно требуется платить комиссию.

В локальной или тестовой сети такая комиссия ничего не стоит, а в настоящей сети Ethereum Mainnet за транзакции нужно платить в криптовалюте ETH.

Создайте в корне проекта папку contracts, а внутри неё файл Token.sol со следующим содержимым:

//SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.0;

contract Token {
    string public name = "My Hardhat Token";
    string public symbol = "MHT";

    uint256 public totalSupply = 1000000;

    address public owner;

    mapping(address => uint256) balances;

    event Transfer(address indexed _from, address indexed _to, uint256 _value);

    constructor() {
        balances[msg.sender] = totalSupply;
        owner = msg.sender;
    }

    function transfer(address to, uint256 amount) external {
        require(balances[msg.sender] >= amount, "Not enough tokens");

        balances[msg.sender] -= amount;
        balances[to] += amount;

        emit Transfer(msg.sender, to, amount);
    }

    function balanceOf(address account) external view returns (uint256) {
        return balances[account];
    }
}

Рекомендуется внимательно ознакомиться с содержимым контракта.
Для удобной подсветки синтаксиса и работы с Solidity можно установить расширение Hardhat для VS Code.

Скомпилируйте контракт командой:

npx hardhat compile

При успешной компиляции в консоли должно появиться сообщение:

Compiled 1 Solidity file successfully (evm target: paris).

После этого:

в корне проекта появится папка cache
в папке app/src/artifacts будут сохранены артефакты компиляции
4. Тестирование смарт-контракта с Hardhat

Перед деплоем смарт-контракт желательно протестировать.

Hardhat позволяет тестировать контракт с помощью собственной реализации ethers, которая эмулирует работу блокчейн-сети и предоставляет тестовые аккаунты.

Создайте в корне проекта папку test, а в ней файл Token.js:

const { expect } = require("chai");
const { ethers } = require("hardhat");

describe("Token contract", function () {
  it("Deployment should assign the total supply of tokens to the owner", async function () {
    const [owner] = await ethers.getSigners();

    const hardhatToken = await ethers.deployContract("Token");

    const ownerBalance = await hardhatToken.balanceOf(owner.address);
    expect(await hardhatToken.totalSupply()).to.equal(ownerBalance);
  });
});
Что здесь происходит
ethers.getSigners() возвращает тестовые аккаунты
ethers.deployContract("Token") разворачивает контракт в тестовой среде
далее проверяется, что весь первоначальный объём токенов принадлежит владельцу

Запустите тест:

npx hardhat test

Ожидаемый результат:

Token contract
  ✔ Deployment should assign the total supply of tokens to the owner

Теперь добавьте второй тест — на перевод токенов между аккаунтами:

describe("Token contract", function () {
  it("Deployment should assign the total supply of tokens to the owner", async function () {
    const [owner] = await ethers.getSigners();

    const hardhatToken = await ethers.deployContract("Token");

    const ownerBalance = await hardhatToken.balanceOf(owner.address);
    expect(await hardhatToken.totalSupply()).to.equal(ownerBalance);
  });

  it("Should transfer tokens between accounts", async function () {
    const [owner, addr1, addr2] = await ethers.getSigners();

    const hardhatToken = await ethers.deployContract("Token");

    await hardhatToken.transfer(addr1.address, 50);
    expect(await hardhatToken.balanceOf(addr1.address)).to.equal(50);

    await hardhatToken.connect(addr1).transfer(addr2.address, 50);
    expect(await hardhatToken.balanceOf(addr2.address)).to.equal(50);
  });
});
5. Настройка кошелька и Hardhat Network

Помимо тестовой среды, Hardhat предоставляет Hardhat Network — локальный эмулятор узла сети Ethereum.

Запустите его в отдельном терминале:

npx hardhat node

После запуска в консоли появится сообщение о старте JSON-RPC сервера и список доступных аккаунтов, например:

Started HTTP and WebSocket JSON-RPC server at http://127.0.0.1:8545/

Accounts
========

WARNING: These accounts, and their private keys, are publicly known.
Any funds sent to them on Mainnet or any other live network WILL BE LOST.

Account #0: 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266 (10000 ETH)
Private Key: 0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80

Account #1: 0x70997970C51812dc3A010C7d01b50e0d17dc79C8 (10000 ETH)
Private Key: 0x59c6995e998f97a5a0044966f0945389dc9e86dae88c7a8412f4603b6b78690d

Для проверки работы JSON-RPC можно отправить запрос через curl:

curl --data '{"jsonrpc":"2.0","method":"eth_getBalance", "params": ["0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266", "latest"], "id":2}' -H "Content-Type: application/json" localhost:8545

Для Windows можно использовать такой вариант:

$body = '{"jsonrpc":"2.0","method":"eth_getBalance", "params": ["0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266", "latest"], "id":2}' | ConvertTo-Json
curl.exe -d $body localhost:8545
Подключение MetaMask

Для удобного взаимодействия с локальной сетью рекомендуется использовать MetaMask.

Создайте в MetaMask новую сеть вручную с параметрами:

Network name: hardhat
New RPC URL: http://127.0.0.1:8545/
Chain ID: 31337
Currency symbol: HETH

После этого импортируйте аккаунт по приватному ключу из консоли Hardhat Network.

Например, можно использовать первый аккаунт, затем перевести 10 HETH на второй аккаунт и импортировать второй аккаунт в MetaMask через:

Add account → Import account

После импорта проверьте, что баланс второго аккаунта увеличился.

Возможная ошибка nonce

Иногда транзакции не проходят с ошибкой:

Nonce too high. Expected nonce to be 0 but got 2. Note that transactions can't be queued when automining.

Причина в том, что MetaMask хранит локальный кэш активности, а Hardhat Network при каждом запуске создаёт новый блокчейн.
Из-за этого значения nonce в кошельке и в сети могут не совпадать.

Исправить это можно так:

Settings → Advanced → Clear activity tab data
6. Деплой смарт-контракта в тестовую сеть

Для деплоя будем использовать Hardhat Ignition — инструмент для декларативного развёртывания контрактов.

Установите пакет:

npm install --save-dev @nomicfoundation/hardhat-ignition-ethers

Добавьте в hardhat.config.js строку:

require("@nomicfoundation/hardhat-ignition-ethers");

Создайте директории:

mkdir ignition
mkdir ignition/modules

В папке ignition/modules создайте файл TokenDeploy.js:

const { buildModule } = require("@nomicfoundation/hardhat-ignition/modules");

module.exports = buildModule("TokenDeploy", (mbuilder) => {
  const account0 = mbuilder.getAccount(0);
  const erc20_smart_contract = mbuilder.contract("Token", [], { from: account0 });
  return { erc20_smart_contract };
});

Выполните деплой:

npx hardhat ignition deploy ignition/modules/TokenDeploy.js --network localhost

В случае успеха в консоли появится адрес задеплоенного смарт-контракта:

[ TokenDeploy ] successfully deployed 🚀
Deployed Addresses
TokenDeploy#Token - 0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512

Этот адрес понадобится далее для взаимодействия с контрактом через интерфейс приложения.

По умолчанию владельцем контракта станет первый аккаунт сети Hardhat.
При необходимости можно выбрать другой аккаунт через getAccount() или указать адрес вручную.

7. Разработка пользовательского интерфейса

Откройте файл src/App.js и замените его содержимое на следующий код:

import { useState } from 'react'
import './App.css'

function App() {
  const [account, setAccount] = useState('')
  const [tokens, setTokens] = useState('no')

  return (
    <>
      <h1>Token vending machine</h1>
      <h3>Current account {account} has {tokens} Tokens</h3>
    </>
  )
}

export default App

Теперь добавьте в app/package.json зависимость ethers версии 5.7.2:

"dependencies": {
  "ethers": "^5.7.2"
}

После этого обновите зависимости и снова запустите приложение.

Кнопка обновления баланса

Добавьте кнопку:

<button
  onClick={(e) => {
    e.preventDefault();
    updateAccount();
  }}
>
  Update Balance
</button>
Подключение к контракту и получение баланса

Добавьте код для работы с MetaMask и контрактом:

import { ethers } from 'ethers';

const provider = new ethers.providers.Web3Provider(window.ethereum);

const ABI = [
  "function balanceOf(address owner) view returns (uint256)",
  "function decimals() view returns (uint8)",
  "function symbol() view returns (string)",
  "function transfer(address to, uint amount) returns (bool)",
  "event Transfer(address indexed from, address indexed to, uint amount)"
];

const CONTRACT_ADDRESS = "0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512";

async function updateAccount() {
  const accounts = await provider.send('eth_requestAccounts', []);
  console.log("Available accounts: ", accounts);
  const account = accounts[0];
  setAccount(account);

  const signer = provider.getSigner();
  setSigner(signer);
  console.log("Signer: ", signer);

  const contract = new ethers.Contract(CONTRACT_ADDRESS, ABI, signer);
  console.log("Contract: ", contract);
  setContract(contract);

  if (contract) {
    const tokens = await contract.balanceOf(account);
    console.log("Tokens: ", tokens);
    setTokens(tokens.toString());
  }
}

Теперь можно переключать аккаунты в MetaMask и проверять баланс токенов для каждого адреса.

8. Отправка токенов через интерфейс

Добавьте в интерфейс форму:

<div>
  <label>
    Send to:
    <input type="text" id="address" />
  </label>

  <label>
    Amount:
    <input type="text" id="amount" />
  </label>

  <button
    onClick={(e) => {
      e.preventDefault();
      transferToken();
    }}
  >
    Transfer
  </button>
</div>

Добавьте стили в App.css:

label {
  display: flex;
  flex-direction: column;
  text-transform: uppercase;
  color: #aaa;
  margin: 20px;
}

input[type="text"] {
  padding: 6px;
  font-size: 18px;
}

Добавьте функцию обработки транзакции:

async function transferToken() {
  const address = document.getElementById("address").value;
  const amount = document.getElementById("amount").value;
  console.log("Signer: ", signer);
  console.log("Contract: ", contract);

  const trx = await contract.connect(signer).transfer(address, amount);
  console.log("Transaction: ", trx);
  await trx.wait();
  updateAccount();
}

После этого приложение сможет отправлять токены на указанный адрес и обновлять баланс текущего аккаунта.

Итог

В ходе работы над проектом выполняются следующие этапы:

настройка окружения
создание проекта на React и Hardhat
написание смарт-контракта на Solidity
компиляция контракта
тестирование в Hardhat
запуск локальной сети Hardhat Network
подключение MetaMask
деплой контракта через Hardhat Ignition
разработка пользовательского интерфейса
взаимодействие с контрактом через ethers.js

В результате получается простое децентрализованное приложение, позволяющее подключать кошелёк, просматривать баланс токенов и переводить их между аккаунтами.
