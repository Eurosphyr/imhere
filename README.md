# imhere

App **Expo / React Native** de tela única — ponto de partida de uma ideia de
check-in ("estou aqui"): uma tela escura centralizada com o nome do evento e a data.

## O que ele faz

Hoje renderiza só a tela inicial: título "Nome do evento", a data do evento e fundo
escuro (`#131016`). Sem navegação, sem API — é o esqueleto do app.

## Como rodar

App Expo (React Native 0.73, Expo SDK 50) — roda em Android, iOS ou navegador.

```bash
npm install
npm start          # Expo Go / dev server
# ou:
npm run android
npm run ios
npm run web
```

## Stack

- Expo SDK 50, React Native 0.73, React 18, TypeScript