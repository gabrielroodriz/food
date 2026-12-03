# 🍔 Food: app de delivery (UI)

Interface de um app de delivery de comida feita com **Expo Router** e **NativeWind** (Tailwind CSS no React Native).

## O que tem no app

- Header e banner promocional em carrossel
- Campo de busca
- Seção **"Comidas em alta"** com lista horizontal de pratos (preço, tempo de entrega, taxa e avaliação)
- Seção **"Famosos no fim de semana"** com restaurantes em destaque
- Lista vertical de restaurantes

## Tecnologias

- React Native + **Expo** (Expo Router, roteamento por arquivos)
- **NativeWind / Tailwind CSS** para estilização
- TypeScript
- **json-server** servindo dados mockados (`rawData.json`)
- Jest + `jest-expo` configurados

## Estrutura

```
src/
├── app/            # Rotas (Expo Router)
├── components/     # header, banner, input, section, treading, restaurants
├── models/         # Tipos Food e Restaurant
└── style/          # CSS global do Tailwind
```

## Como rodar

```bash
npm install

# API mockada
npx json-server rawData.json

# App
npm start
```
