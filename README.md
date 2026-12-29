# Dashboard de Moedas

Compara a cotação de várias moedas (e do Bitcoin) com o real e simula como os valores mudariam nos próximos meses. Tem login e cadastro em PHP com MySQL.

**[Ver demo](https://enzocoutinh0.github.io/Dashboard/)** (dá para entrar como visitante)

![Dashboard](docs/img/dashboard.png)

O GitHub Pages não roda PHP nem MySQL, então na demo o login é simulado no navegador. A versão completa está na pasta `Dashboard/`.

A projeção é só uma simulação com a taxa que você escolhe. Não é previsão nem recomendação de investimento.

## Como rodar

1. Copie a pasta `Dashboard/` de dentro deste repositório para `C:\xampp\htdocs\`.
2. Inicie o Apache e o MySQL no XAMPP.
3. Importe o `database.sql` pelo phpMyAdmin.
4. Abra `http://localhost/Dashboard/`.

O padrão é o usuário `root` sem senha. Para mudar, defina `DB_HOST`, `DB_NAME`, `DB_USER` e `DB_PASS` ou altere o `config.php`.

## Estrutura

```text
├── Dashboard/            # aplicação completa (PHP + MySQL)
│   ├── index.php         # login
│   ├── cadastro.php
│   ├── registrar.php
│   ├── autenticar.php
│   ├── dashboard.php
│   ├── logout.php
│   ├── config.php
│   ├── database.sql
│   └── assets/
│       ├── auth.css
│       ├── auth.js
│       ├── dashboard.css
│       └── dashboard.js
│
└── docs/                 # demo estática publicada no GitHub Pages
    ├── index.html
    ├── cadastro.html
    ├── dashboard.html
    └── assets/demo.js    # login simulado no navegador
```
