# Controle de Estadia de Vagões

Sistema web para cadastro e visualização de vagões e controle de estadia em tempo real. Versão atual sem Firebase: usa Netlify Functions + Netlify Blobs para sincronizar entre dispositivos.

## Funcionalidades
- Cadastro de vagões com número da prancha, operação (carregamento/descarga), hora de entrada, tipo de vagão, área (TR2, Pepa, L3, PTL, Sul, Centro, Norte, N1, N2) e tipo de descarga (Gusa, Sucata ou Tarugo).
- Painel mostrando área alocada, permanência (verde até 8h, amarelo após 8h, piscando em vermelho após 16h).
- Transferência de área por drag & drop ou pelo seletor de transferência em cada linha.
- Interface responsiva e simples de usar.
- Dados persistidos via Netlify Blobs (JSON) acessados pela Function `/api/fila`.

## Como publicar no Netlify
- `netlify.toml` ja define `publish = "."` e `functions = "netlify/functions"`.
- Redirect `/api/*` → `/.netlify/functions/:splat` ja configurado.
- Suba a pasta inteira (Git/CLI ou drag-and-drop). Nao ha comando de build.
- Instale as dependencias (gera package-lock.json) com `npm install` antes de subir, pois a Function usa `@netlify/blobs`.

## Estrutura
```
cadastro vagoes/
├─ index.html                 # Menu inicial
├─ Cadastro.html              # Formulario de cadastro e gestão
├─ Painel.html                # Painel em tempo real com drag & drop
├─ README.md
├─ package.json               # dependencias da function (inclui @netlify/blobs)
├─ netlify.toml               # config de publish + redirects
└─ netlify/functions/fila.js  # API GET/POST/PUT/DELETE usando Netlify Blobs
```

## Backend (Netlify Functions + Blobs)
- API em `/.netlify/functions/fila` (também via `/api/fila`).
- `GET /api/fila` retorna o JSON completo.
- `POST /api/fila` com `{ prancha, operacao, entrada, tipoVagao, area, tipoDescarga }` salva e retorna `{ ok: true, id }`.
- `PUT /api/fila/:id` atualiza campos (ex.: `area` para transferências).
- `DELETE /api/fila/:id` remove o registro.
- Os dados ficam persistidos em Netlify Blobs (JSON), sem depender de Firebase.
